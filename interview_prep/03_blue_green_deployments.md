# Deployment Strategies — Blue-Green, Canary, Rolling & More
### Your Mentor Says: *"How you deploy is as important as what you deploy. Zero downtime isn't a luxury — it's a requirement."*

---

## Deployment Strategy Comparison

```
┌───────────────────────────────────────────────────────────────────┐
│             DEPLOYMENT STRATEGIES AT A GLANCE                     │
├──────────────┬──────────────┬──────────────┬──────────────────────┤
│  Strategy    │  Downtime    │  Rollback    │  Resource Cost       │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│ Recreate     │ YES          │ Redeploy     │ Low (1x)             │
│ Rolling      │ No (gradual) │ Rolling back │ Low (1x)             │
│ Blue-Green   │ No (instant) │ Route swap   │ High (2x)            │
│ Canary       │ No (gradual) │ Route 0% new │ Medium (1x + small)  │
│ A/B Testing  │ No           │ Route 0% B   │ Medium               │
│ Shadow       │ No           │ Discard      │ High (2x)            │
└──────────────┴──────────────┴──────────────┴──────────────────────┘
```

---

## 1. Blue-Green Deployment

### Concept

```
                    ┌──────────────────────────────────┐
                    │         LOAD BALANCER             │
                    │         (Traffic Router)          │
                    └────────────┬─────────────────────┘
                                 │
              ┌──────────────────┼───────────────────────┐
              │                  │                        │
     100% traffic          0% traffic               After swap:
     (before)             (before)                  100% traffic
              │                  │                        │
              ▼                  ▼                        │
     ┌────────────────┐  ┌────────────────┐              │
     │  BLUE (v1.0)   │  │  GREEN (v2.0)  │◄─────────────┘
     │  (live prod)   │  │ (new version)  │
     │  App Service   │  │  App Service   │
     │  "prod slot"   │  │ "staging slot" │
     └────────────────┘  └────────────────┘
```

**Steps:**
1. Blue = current production (100% traffic)
2. Deploy v2 to Green slot
3. Run smoke/integration tests against Green
4. **Swap** Blue ↔ Green (instant, < 1 second)
5. Green is now production; Blue becomes the warm standby

**Rollback:** Swap back (takes < 1 second)

### Azure App Service Slot Swap (Pipeline YAML)

```yaml
- stage: Deploy_Prod_BlueGreen
  jobs:
  - deployment: DeployToStaging
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          # Deploy to staging slot (Green)
          - task: AzureWebApp@1
            displayName: 'Deploy to staging slot'
            inputs:
              azureSubscription: 'Azure-SC'
              appType: webApp
              appName: 'my-prod-app'
              deployToSlotOrASE: true
              resourceGroupName: 'rg-prod'
              slotName: 'staging'          # ← deploy to staging slot

          # Smoke test the staging slot before swap
          - task: AzureCLI@2
            displayName: 'Smoke test staging slot'
            inputs:
              azureSubscription: 'Azure-SC'
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                STAGING_URL="https://my-prod-app-staging.azurewebsites.net/health"
                response=$(curl -s -o /dev/null -w "%{http_code}" $STAGING_URL)
                if [ "$response" != "200" ]; then
                  echo "Smoke test failed! HTTP $response"
                  exit 1
                fi
                echo "Smoke test passed."

          # Swap staging → production
          - task: AzureAppServiceManage@0
            displayName: 'Swap staging ↔ production'
            inputs:
              azureSubscription: 'Azure-SC'
              Action: 'Swap Slots'
              WebAppName: 'my-prod-app'
              ResourceGroupName: 'rg-prod'
              SourceSlot: 'staging'
              SwapWithProduction: true

          # Post-swap production smoke test
          - task: AzureCLI@2
            displayName: 'Verify production after swap'
            inputs:
              azureSubscription: 'Azure-SC'
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                PROD_URL="https://my-prod-app.azurewebsites.net/health"
                sleep 5
                response=$(curl -s -o /dev/null -w "%{http_code}" $PROD_URL)
                if [ "$response" != "200" ]; then
                  echo "Production verification FAILED. Initiating rollback..."
                  az webapp deployment slot swap \
                    --name my-prod-app \
                    --resource-group rg-prod \
                    --slot staging \
                    --target-slot production
                  exit 1
                fi
                echo "Production is healthy."
```

---

## 2. Canary Deployment

### Concept

Route a small percentage of traffic to the new version, gradually increase if healthy.

```
                    ┌──────────────────────────────────┐
                    │         TRAFFIC ROUTER            │
                    │    (Azure Front Door / APIM)      │
                    └────────────┬─────────────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │  95% traffic                         │  5% traffic
              ▼                                      ▼
     ┌────────────────┐                    ┌──────────────────┐
     │   STABLE       │                    │   CANARY         │
     │   (v1.0)       │                    │   (v2.0)         │
     │   3 replicas   │                    │   1 replica      │
     └────────────────┘                    └──────────────────┘
              │                                      │
              │  Monitor errors, latency, metrics    │
              │                                      │
              └──────────► Canary healthy? ◄──────────┘
                                 │
                    ┌────────────┴────────────┐
                    │ YES                     │ NO
                    ▼                         ▼
              Increase to 50%          Rollback: 0% canary
              Then 100%                Delete canary pods
```

### Canary in Azure Pipelines YAML (Kubernetes)

```yaml
- stage: Deploy_Canary
  jobs:
  - deployment: CanaryDeploy
    environment: 'production.namespace-prod'
    strategy:
      canary:
        increments: [10, 50]       # deploy to 10%, then 50%, then 100%
        preDeploy:
          steps:
          - script: echo "Pre-deploy checks"
        deploy:
          steps:
          - task: KubernetesManifest@0
            inputs:
              action: deploy
              manifests: manifests/deployment.yml
              containers: myacr.azurecr.io/myapp:$(imageTag)
        postRouteTraffic:
          steps:
          - script: |
              # Check error rate in App Insights or Prometheus
              ERROR_RATE=$(curl -s "http://prometheus/api/v1/query?query=rate(http_errors[5m])")
              echo "Error rate: $ERROR_RATE"
        on:
          failure:
            steps:
            - script: echo "Canary failed — rolling back"
          success:
            steps:
            - script: echo "Canary healthy — proceeding to next increment"
```

---

## 3. Rolling Deployment

### Concept

Replace old instances one at a time (or in batches). No extra infrastructure needed.

```
Initial state: [v1] [v1] [v1] [v1]  (4 pods)

Batch 1:       [v2] [v1] [v1] [v1]  (1 replaced)
Batch 2:       [v2] [v2] [v1] [v1]  (2 replaced)
Batch 3:       [v2] [v2] [v2] [v1]  (3 replaced)
Final:         [v2] [v2] [v2] [v2]  (all replaced)
```

**AKS Rolling Update (Kubernetes-native):**

```yaml
# deployment.yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1      # at most 1 pod down at a time
      maxSurge: 1            # at most 1 extra pod during update
```

**Pipeline YAML (Rolling with Azure Pipelines):**

```yaml
- stage: Rolling_Deploy
  jobs:
  - deployment: RollingDeploy
    environment: 'production'
    strategy:
      rolling:
        maxParallel: 2       # update 2 targets at a time
        preDeploy:
          steps:
            - script: echo "Running pre-deploy health check"
        deploy:
          steps:
            - task: AzureWebApp@1
              inputs:
                azureSubscription: 'Azure-SC'
                appName: '$(appName)'
        routeTraffic:
          steps:
            - script: echo "Routing traffic"
        postRouteTraffic:
          steps:
            - task: AzureMonitor@1
              inputs:
                connectedServiceName: 'AzureMonitor-SC'
                ResourceGroupName: 'rg-prod'
        on:
          failure:
            steps:
              - script: echo "Rolling back"
          success:
            steps:
              - script: echo "Deployment complete"
```

---

## Q&A Section

---

### Q1. What is the main advantage of Blue-Green over Rolling?

**Answer:**

| Aspect | Blue-Green | Rolling |
|---|---|---|
| During deployment | All traffic on stable (Blue) | Mix of old & new versions serving traffic |
| Version consistency | 100% old or 100% new | Users may get different versions |
| Rollback speed | Instant (< 1s swap) | Minutes (re-roll all instances) |
| Database compatibility | Must support both schemas simultaneously until swap | Same issue, but longer window |
| Cost | 2x infrastructure | 1x (slightly more during rollout) |

**Blue-Green is best when:** You can't tolerate mixed-version behavior (e.g., financial transactions), you want instant rollback, and you can afford double infrastructure temporarily.

---

### Q2. How do you handle database migrations with Blue-Green deployments?

**Answer:**

This is the hardest part of Blue-Green. The database is **shared** between Blue and Green, so your migration must be backward compatible.

**The Expand-Contract pattern:**

```
PHASE 1: Expand (deploy with migration, Blue still running)
├── Add new column (nullable)
├── Both old (Blue) and new (Green) code work
└── Green reads new column, Blue ignores it

PHASE 2: Swap
└── Green becomes production

PHASE 3: Contract (cleanup, after old Blue is retired)
├── Remove old column
└── Remove backward-compat code
```

**Never do this in Blue-Green:**
```sql
-- DANGEROUS: Renames break Blue immediately
ALTER TABLE orders RENAME COLUMN customer_id TO user_id;

-- SAFE: Add new, migrate data, drop old later
ALTER TABLE orders ADD COLUMN user_id INT;
UPDATE orders SET user_id = customer_id;
-- Later, after Blue is retired:
ALTER TABLE orders DROP COLUMN customer_id;
```

---

### Q3. How does Canary differ from A/B Testing?

**Answer:**

| | Canary | A/B Testing |
|---|---|---|
| Purpose | Reduce risk of new version | Compare which version performs better |
| Traffic split basis | Percentage (random) | User segment (geography, browser, user ID) |
| Success metric | Error rate, latency, crash rate | Conversion, engagement, revenue |
| Duration | Short (hours/days) until fully rolled out | Days to weeks for statistical significance |
| Rollback | If error rate spikes | If B doesn't beat A |
| Goal | Safety | Business optimization |

---

### Q4. What is a feature flag and how does it relate to deployment strategies?

**Answer:**

A **feature flag** (feature toggle) decouples deployment from feature release. You deploy code with a flag that's OFF, then turn it ON when ready — without a new deployment.

```
Deployment: Code shipped with flag = OFF  ← safe, no user impact
Business decision: Turn flag ON for 10%   ← instant, no deploy needed
Monitoring: Error rate OK? → 100%         ← gradual rollout
Issue found: Turn flag OFF                ← instant rollback, no redeploy
```

**Flag types:**

| Type | Use Case |
|---|---|
| Release flag | Hide incomplete feature during development |
| Experiment flag | A/B test a new UI or algorithm |
| Ops flag | Kill switch for resource-heavy feature |
| Permission flag | Enable feature for specific users/tenants |

**In Azure:** Use **Azure App Configuration** with feature management:

```csharp
// .NET: Check flag at runtime
if (await featureManager.IsEnabledAsync("NewCheckoutFlow"))
{
    // new logic
}
```

```yaml
# Terraform to create the flag
resource "azurerm_app_configuration_feature" "new_checkout" {
  configuration_store_id = azurerm_app_configuration.main.id
  description            = "New checkout flow feature"
  name                   = "NewCheckoutFlow"
  enabled                = false
}
```

---

### Q5. Walk me through a complete Blue-Green deployment scenario including a failure case.

**Answer:**

**Scenario:** E-commerce site, Friday 10am, deploying v2.1 payment service.

```
T+0:00  Blue (v2.0) serving 100% traffic. Healthy. 
        Pipeline kicks off for v2.1 deploy.

T+0:05  v2.1 deployed to Green (staging slot).
        App Service: WEBSITE_OVERRIDE_STICKY_SESSIONS=1

T+0:10  Smoke tests run against Green slot URL:
        ✓ GET /health → 200
        ✓ POST /payment/test → 200
        ✓ Response time < 500ms

T+0:15  Pipeline requests manual approval from release manager.
        Release manager: "Proceed."

T+0:16  SLOT SWAP triggered. Azure restarts Green with prod hostname.
        Swap takes 0.8 seconds. Blue becomes staging slot.
        100% traffic now on v2.1 (Green).

T+0:20  POST-SWAP MONITORING (5 min window):
        ✓ Error rate: 0.01% (baseline: 0.01%)
        ✓ P95 latency: 210ms (baseline: 195ms)
        ⚠ P99 latency: 8,500ms (baseline: 890ms) ← ALERT!

T+0:22  Alert fires in pipeline monitor step. Auto-rollback triggered:
        az webapp deployment slot swap --slot staging --target-slot production
        
T+0:23  Swap back complete. Blue (v2.0) serving 100% traffic again.
        Incident impact: ~3 minutes of degraded P99 latency.
        No errors. No data loss.

T+0:30  Post-mortem: found N+1 query bug in v2.1 payment service.
        Fix committed, new pipeline triggered.
```

---

### Q6. What is a shadow deployment?

**Answer:**

In a **shadow deployment**, the new version receives a copy of all production traffic but its responses are discarded. No user sees the new version's output.

```
User Request
     │
     ├──────────────────────────────┐
     │                              │ (mirrored)
     ▼                              ▼
 ┌──────────┐                  ┌──────────┐
 │  LIVE    │                  │  SHADOW  │
 │  (v1.0)  │                  │  (v2.0)  │
 │ Response │                  │ Response │
 │ sent to  │                  │ discarded│
 │   user   │                  │ (logged) │
 └──────────┘                  └──────────┘
```

**Use when:** You want to test performance/behavior under real production load without any risk to users. Common for ML model evaluation ("would the new model have recommended X?").

---

## Choosing the Right Strategy

```
Are you okay with brief downtime during deploy?
├── YES → Recreate (simplest, cheapest)
└── NO  → Continue below

Do you need instant rollback capability?
├── YES → Blue-Green
└── NO  → Continue below

Do you need to test with a small % of real users first?
├── YES → Canary
└── NO  → Continue below

Do you have limited infrastructure budget?
├── YES → Rolling
└── NO  → Blue-Green (if instant rollback priority) or Canary
```

---

*Next: `04_agents_configuration.md` — Self-hosted agents, pools, scaling*
