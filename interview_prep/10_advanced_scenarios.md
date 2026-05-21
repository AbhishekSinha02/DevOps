# Advanced Scenarios — Senior-Level Architecture & End-to-End Thinking
### Your Mentor Says: *"Senior engineers aren't just asked 'how' — they're asked 'why' and 'what could go wrong'. Show your thinking, not just your syntax."*

---

## Scenario 1: Design a Complete CI/CD Platform for a 50-Engineer Team

**Interview Question:** *"You're joining a company with 50 engineers, 20 microservices, and no CI/CD. Design their Azure DevOps platform from scratch."*

**Answer (structured as an architect would present it):**

### Phase 1: Foundation (Week 1)

```
Azure DevOps Organization
├── Projects
│   ├── Platform-Engineering     ← your team's home
│   │   ├── Repos: devops-templates, scripts, terraform-modules
│   │   ├── Pipelines: infra-apply, platform-tools
│   │   └── Boards: Platform team's backlog
│   │
│   └── Product                  ← all product teams
│       ├── Repos: 20 microservice repos
│       ├── Pipelines: per microservice
│       └── Boards: product teams' sprints
│
├── Agent Pools
│   ├── Microsoft-Hosted-Ubuntu  ← dev/PR builds (public code)
│   ├── Private-Linux-VMSS       ← VNet-connected builds (private resources)
│   └── Production-Deploy        ← locked down, prod deployments only
│
└── Artifact Feeds
    └── company-packages         ← shared NuGet/npm packages
```

### Phase 2: Golden Path Pipeline Template

```yaml
# templates/golden-path.yml
# All microservices extend this template.
# Enforces: SAST scan, unit tests, image scan, semantic versioning.

parameters:
  - name: serviceName
    type: string
  - name: dockerfilePath
    type: string
    default: Dockerfile
  - name: runIntegrationTests
    type: boolean
    default: false

stages:
  - stage: Build
    jobs:
      - template: jobs/build-and-scan.yml
        parameters:
          serviceName: ${{ parameters.serviceName }}
          dockerfilePath: ${{ parameters.dockerfilePath }}

  - stage: Test
    dependsOn: Build
    jobs:
      - template: jobs/unit-tests.yml
      - ${{ if parameters.runIntegrationTests }}:
        - template: jobs/integration-tests.yml

  - stage: Deploy_Dev
    dependsOn: Test
    jobs:
      - template: jobs/deploy-aks.yml
        parameters:
          environment: dev
          cluster: aks-dev

  - stage: Deploy_Prod
    dependsOn: Deploy_Dev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - template: jobs/deploy-aks.yml
        parameters:
          environment: production
          cluster: aks-prod
```

### Phase 3: Environment Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│  ENVIRONMENT STRATEGY                                           │
│                                                                 │
│  Branch: feature/*                                              │
│  └── Pipeline: PR validation only (no deploy)                  │
│      └── Build + unit tests + lint                             │
│                                                                 │
│  Branch: main (after PR merge)                                  │
│  └── Full pipeline: Build → Dev → Staging → Prod               │
│      ├── Dev: auto-deploy (no approval)                         │
│      ├── Staging: auto after smoke tests pass                   │
│      └── Production: manual approval + business hours check     │
│                                                                 │
│  Branch: hotfix/*                                               │
│  └── Expedited pipeline: Build → Staging → Prod                │
│      └── Staging approval: 1 approver (instead of 2)           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Scenario 2: Disaster Recovery for AKS Workloads

**Interview Question:** *"Your production AKS cluster in East US becomes unavailable. What's your recovery strategy?"*

```
BEFORE THE DISASTER (Day 1 decisions):

1. Active-Passive: 
   Primary: aks-prod-eastus
   Standby: aks-prod-westus (scale=0, warms up in 15min)
   RTO: ~15 minutes
   Cost: ~50% extra (standby nodes stopped)

2. Active-Active (more complex):
   Both regions active, Azure Front Door splits traffic
   RTO: ~0 (traffic shifts automatically)
   Cost: 2x infrastructure
   
3. Single region (no DR):
   RTO: Hours (restore from state + redeploy)
   Cost: 1x
   Acceptable only for non-critical workloads

DURING THE DISASTER:

Step 1: Confirm outage (not a false alarm)
  az aks show --name aks-prod-eastus --resource-group rg-prod
  # If command hangs or returns errors for > 5min → real outage

Step 2: Activate DR cluster
  # Scale up standby cluster
  az aks nodepool scale --cluster-name aks-prod-westus \
    --resource-group rg-prod-westus \
    --name agentpool --node-count 5

  # Get credentials
  az aks get-credentials --name aks-prod-westus --resource-group rg-prod-westus

Step 3: Verify workloads are healthy in DR cluster
  kubectl get pods -n myapp
  kubectl get services -n myapp

Step 4: Update DNS / Front Door to point to DR cluster
  az afd origin update --profile-name afd-prod \
    --origin-group myapp --origin myapp-eastus \
    --enabled-state Disabled

Step 5: Communicate status
```

**Terraform for multi-region setup:**

```hcl
# Use module with for_each for multi-region
locals {
  clusters = {
    eastus = {
      node_count = 3
      is_primary = true
    }
    westus2 = {
      node_count = 0    # standby: 0 at rest
      is_primary = false
    }
  }
}

module "aks" {
  for_each            = local.clusters
  source              = "../../modules/aks-cluster"
  
  location            = each.key
  node_count          = each.value.node_count
  cluster_name        = "aks-prod-${each.key}"
  resource_group_name = "rg-prod-${each.key}"
}
```

---

## Scenario 3: Compliance and Audit in Azure DevOps

**Interview Question:** *"Your company must demonstrate SOC 2 compliance for its CI/CD pipeline. What controls do you implement?"*

**Answer:**

```
SOC 2 Controls → Azure DevOps Implementation

CC6.1 (Logical Access)
├── Azure AD SSO for Azure DevOps
├── MFA enforced on all accounts
├── Service connections use Service Principals (not personal accounts)
└── Quarterly access review (export user list, remove leavers)

CC6.2 (Access Provisioning)
├── RBAC roles: Basic, Contributor, Project Admin
├── Pipeline permissions: only specific pipelines can use prod SC
└── Branch policies: PRs required, no direct push to main

CC7.2 (Change Management)
├── Every deploy tracked to a work item (Required by branch policy)
├── Deployment history in Environments tab (90-day retention)
├── Immutable artifacts: Docker image by digest, not tag
└── Pipeline YAML in git: audit trail via git history

CC8.1 (Change Management — Approval)
├── Production environment: 2 approvers required
├── Approval window: 8 hours max (prevent stale approvals)
└── Audit log: who approved, when, what build

CC9.2 (Risk Mitigation — Supply Chain)
├── Dependency scanning (Dependabot / OWASP in pipeline)
├── Container image scanning (Defender for Containers, Trivy)
├── SBOM generated and stored for each build
└── Signed images: cosign + signature verification on deploy

LOG EVERYTHING:
├── Azure Monitor: all pipeline events
├── Azure Sentinel: SIEM alerts on anomalous deployments
└── Storage Account (immutable): pipeline logs, 1 year retention
```

---

## Scenario 4: Cost Optimization for Azure DevOps Infrastructure

**Interview Question:** *"Your Azure bill has grown 40% in 3 months. How do you diagnose and fix it?"*

```bash
# STEP 1: Find the top cost drivers
az consumption usage list \
    --start-date 2024-01-01 \
    --end-date 2024-01-31 \
    --query "sort_by(@, &pretaxCost) | [-10:]" \
    -o table

# Common culprits:
# - Build agents running 24/7 when jobs run 8 hours/day
# - Dev AKS clusters not scaled down at night
# - Storage costs from artifact retention (years of old builds)
```

**Fixes:**

```hcl
# 1. VMSS agents: scale to 0 when idle
# In Azure DevOps: Pool settings → "Scale to zero when idle"
# Agents spin up in ~3 minutes when needed

# 2. Dev AKS: scale to 0 nodes at night with Azure Automation
resource "azurerm_automation_schedule" "scale_down" {
  name                    = "scale-aks-dev-down"
  resource_group_name     = var.resource_group_name
  automation_account_name = azurerm_automation_account.main.name
  frequency               = "Day"
  start_time              = "2024-01-01T20:00:00+00:00"  # 8pm UTC
  timezone                = "UTC"
}

# 3. Spot instances for non-critical build agents
resource "azurerm_linux_virtual_machine_scale_set" "agents_spot" {
  priority        = "Spot"
  eviction_policy = "Delete"
  spot_restore {
    enabled = true
    timeout = "PT1H"
  }
  # 60-80% cheaper for workloads that tolerate interruption
}

# 4. Pipeline artifact retention policies
# Organization Settings → Pipelines → Settings → Retention policies
# Set: "Days to keep artifacts" = 30 (not unlimited)

# 5. Reserved instances for stable workloads
# AKS prod nodes: 1 or 3-year reserved = 40-60% savings
```

---

## Scenario 5: Migrating from Jenkins to Azure DevOps

**Interview Question:** *"Your team has 200 Jenkins pipelines. How do you migrate to Azure DevOps?"*

**Answer:**

```
MIGRATION STRATEGY: Strangler Fig Pattern

Week 1-2: Assessment
├── Inventory all Jenkins jobs
├── Categorize: simple build, complex pipeline, scripted, declarative
├── Identify shared libraries (→ become YAML templates)
└── Map Jenkins agents to Azure DevOps pools

Week 3-4: Foundation
├── Set up Azure DevOps org, projects, pools
├── Migrate source code to Azure Repos (or connect GitHub)
├── Create YAML templates for common patterns
└── Set up service connections

Week 5-8: Migration batches (by team, not all at once)
├── Migrate 10 "simple" pipelines first (CI builds)
│   → Prove the pattern, get feedback
├── Migrate next 20 pipelines (with agents/artifacts)
├── Keep Jenkins for critical/complex pipelines during transition
└── Decommission Jenkins jobs as Azure DevOps proves stable

Week 9-12: Complex migrations
├── Scripted pipeline → Multi-stage YAML
├── Shared libraries → YAML templates in Platform repo
└── Parallel jobs, matrix builds

Validation criteria for each migration:
├── Build time within 20% of Jenkins
├── All test results visible in Azure DevOps
├── Artifact publishing works
└── Deploy to dev works
└── Rollback tested
```

**Jenkins vs Azure DevOps YAML translation:**

```groovy
// Jenkins declarative pipeline
pipeline {
  agent { label 'linux' }
  stages {
    stage('Build') {
      steps {
        sh 'mvn clean package'
        junit 'target/surefire-reports/*.xml'
      }
    }
    stage('Docker') {
      steps {
        sh 'docker build -t myapp:${BUILD_NUMBER} .'
      }
    }
  }
}
```

```yaml
# Azure DevOps equivalent
pool:
  name: Linux-Agents

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: Maven@4
      inputs:
        goals: 'clean package'
        publishJUnitResults: true
        testResultsFiles: '**/surefire-reports/*.xml'

    - task: Docker@2
      inputs:
        command: build
        repository: myapp
        tags: $(Build.BuildId)
```

---

## Scenario 6: Zero-Downtime Database Migration in a CI/CD Pipeline

**Interview Question:** *"You need to add a NOT NULL column to a 50M row table in production. How do you do it with zero downtime?"*

**Answer:**

```
PROBLEM:
  ALTER TABLE orders ADD COLUMN tenant_id INT NOT NULL;
  → PostgreSQL locks the table for HOURS on 50M rows
  → App gets connection timeouts
  → Zero downtime violated

SOLUTION: Multi-phase migration with expand-contract

Phase 1 (Deploy v1.1): Add NULLABLE column + trigger
─────────────────────────────────────────────────────
  # Migration script (runs in pipeline, fast)
  ALTER TABLE orders ADD COLUMN tenant_id INT;   -- nullable, no lock
  
  # Trigger: auto-populate new rows
  CREATE TRIGGER set_tenant_id
  BEFORE INSERT ON orders
  FOR EACH ROW EXECUTE FUNCTION fill_tenant_id();
  
  # App v1.1: reads/writes tenant_id if present, ignores if NULL
  → Deploy with zero downtime. Table never locked.

Phase 2 (background job): Backfill existing rows
─────────────────────────────────────────────────────
  # Kubernetes Job: batch update (batches of 1000 to avoid lock)
  UPDATE orders SET tenant_id = derive_tenant(customer_id)
  WHERE tenant_id IS NULL
  LIMIT 1000;
  # Run this repeatedly until complete (hours/days, no user impact)

Phase 3 (Deploy v1.2): Add NOT NULL constraint
─────────────────────────────────────────────────────
  # AFTER all rows backfilled:
  ALTER TABLE orders ALTER COLUMN tenant_id SET NOT NULL;
  # PostgreSQL 12+: checks existing data in catalog (near-instant if all filled)

Phase 4 (cleanup): Remove trigger and backfill job
─────────────────────────────────────────────────────
  DROP TRIGGER set_tenant_id ON orders;
  DROP FUNCTION fill_tenant_id();
```

**In the pipeline:**

```yaml
- stage: DB_Migration
  jobs:
  - job: RunMigration
    steps:
    - task: AzureCLI@2
      inputs:
        scriptType: bash
        inlineScript: |
          # Run migration via psql or a migration tool (Flyway/Liquibase)
          flyway \
            -url="jdbc:postgresql://$DB_HOST:5432/$DB_NAME" \
            -user=$DB_USER \
            -password=$DB_PASS \
            -locations=filesystem:./migrations \
            migrate
          
          # Verify migration applied
          psql "$CONNECTION_STRING" \
            -c "SELECT version FROM flyway_schema_history ORDER BY installed_on DESC LIMIT 1;"
```

---

## Scenario 7: End-to-End Security Review of a Pipeline

**Interview Question:** *"Walk me through a security review of a YAML pipeline."*

```
CHECKLIST:

1. SECRETS MANAGEMENT
   ✓ No secrets in YAML (grep for: password=, secret=, key=)
   ✓ Variable groups backed by Key Vault
   ✓ Service connections use SPN with minimal scope
   ✓ PATs not used for service accounts

2. CODE SECURITY
   ✓ SAST scan in every PR (Semgrep, CodeQL, Checkmarx)
   ✓ Dependency scan (npm audit, OWASP dependency check)
   ✓ Container image scan (Trivy, Defender) before push

3. SUPPLY CHAIN
   ✓ Pin action/task versions (not @latest)
   ✓ Use official Microsoft tasks, not community for sensitive ops
   ✓ Docker base images pinned by digest:
     FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:abc123...
   ✓ SBOM generated and stored

4. DEPLOYMENT SECURITY
   ✓ Production environment requires 2+ approvals
   ✓ Approval window < 8 hours (stale approvals invalid)
   ✓ Only specific service connections can deploy to prod
   ✓ Pipeline decorator enforces mandatory security stages

5. AGENT SECURITY
   ✓ Prod deployments on isolated prod-deploy pool
   ✓ Agent runs as non-root service account
   ✓ Workspace cleaned between jobs
   ✓ No inbound rules on agent NSG

6. AUDIT
   ✓ All deployments linked to a work item
   ✓ Deployment logs retained 90+ days
   ✓ Alert on off-hours production deployments
```

---

## Closing Tips from Your Mentor

```
INTERVIEW MINDSET:

1. "I don't know, but here's how I'd find out" is better than silence.
   Show your investigation process.

2. Always mention tradeoffs. "Blue-Green is great BUT it doubles infra cost."
   Interviewers look for this awareness.

3. Bring in security unprompted. If asked about a pipeline, mention
   secret management without being asked. Shows maturity.

4. Connect to business impact. "This reduces deployment risk, which means
   fewer midnight rollbacks, which means happier engineers."

5. Kubernetes questions: admit what you're less confident about.
   "I've worked more with App Service than AKS, but I understand the
   networking model..."

6. Terraform: they'll ask about state. Know state locking, remote backends,
   and terraform state mv cold.

7. If they ask "what would you improve in your current setup?" — this is
   your chance to show you think about tech debt, security, and automation.
```

---

## Quick Revision: Concepts You Must Know Cold

| Topic | Must Know |
|---|---|
| YAML Pipeline | Stages, jobs, steps, dependsOn, conditions, templates |
| Blue-Green | Slot swap, rollback, DB migration considerations |
| Canary | Traffic split, success metrics, rollback criteria |
| Terraform | Remote state, for_each, modules, lifecycle, import |
| Agents | Self-hosted setup, capabilities/demands, VMSS scaling |
| Networking | NSG, private endpoints, DNS zones, VNet peering |
| Security | Key Vault integration, SPN RBAC, branch policies, SAST |
| Troubleshooting | Logs, az cli diagnosis, kubectl describe, state locks |
| Python/PS | SDK auth, retry patterns, Azure CLI automation |
| AKS | Private cluster, RBAC, network policies, image pull |

---

*You've covered the full stack. Go get that job.*
