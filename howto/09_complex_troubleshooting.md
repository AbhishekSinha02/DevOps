# Complex Troubleshooting — Multi-System Failure Chains
> Level: Advanced | Think out loud in interviews — show your process

---

## Troubleshooting Methodology

```
For every scenario, work through:
  1. What are ALL possible causes? (brainstorm, don't anchor)
  2. What's the cheapest check to rule each out?
  3. What changed recently? (git log, activity log, deployments)
  4. What's the blast radius if I'm wrong?
  5. Fix, verify, post-mortem
```

---

## Scenario 1: App intermittently returns 502 from Application Gateway

```
SYMPTOMS:
  - App works fine most of the time
  - 502 Bad Gateway every 2-3 minutes, for about 5 seconds
  - Happens only in peak hours (9am-5pm)
  - Health probe page shows all backends healthy

ROOT CAUSE INVESTIGATION:

Step 1: Narrow timing
  → "Every 2-3 minutes" suggests a resource exhaustion or timeout cycle
  → "Peak hours" suggests load correlation

Step 2: Check AGW metrics
  az monitor metrics list \
    --resource /subscriptions/.../applicationGateways/agw-prod \
    --metric "HealthyHostCount,UnhealthyHostCount,FailedRequests,ResponseStatus" \
    --start-time 2024-01-15T09:00Z \
    --end-time 2024-01-15T10:00Z \
    --interval PT1M

  → Saw: HealthyHostCount drops from 4 → 3 every ~2-3 min for 5 seconds

Step 3: Correlate with backend
  → Check App Service metrics: Requests, HTTP 5xx, Response Time
  → Found: one App Service instance has CPU spike to 100% every 2-3 min
  → GC (Garbage Collection) pause — app running on .NET with large heap, frequent GC

Step 4: During GC pause:
  → App stops responding to health probe (probe timeout = 20s)
  → AGW marks backend unhealthy after 3 timeouts (60s) ← NO, probe every 30s
  → Re-check: GC pause is 8 seconds, probe timeout is 20s
  → Probe succeeds after GC pause ends → backend back to healthy
  → But during 8 seconds: some requests routed to paused instance → 502

FIXES:
  Option A: GC tuning — reduce GC pause time
    Environment var: DOTNET_GCHeapHardLimitPercent=60
  
  Option B: Add startup/readiness probe to NOT route during GC
    → Health endpoint checks if thread pool has capacity
    → Returns 503 during GC → AGW stops routing to it
  
  Option C: More instances — 1 in GC out of 6 has smaller impact than 1 out of 4
  
  Option D: Increase AGW probe timeout + unhealthy threshold
    timeout=30s, unhealthy_threshold=1 → removes from pool faster, recovers faster
```

---

## Scenario 2: AKS deployment succeeds but pods never get traffic

```
SYMPTOMS:
  - kubectl get deployments → myapp READY 3/3
  - kubectl get pods → all Running
  - curl from within cluster: connection refused
  - Ingress shows no errors

INVESTIGATION:

Step 1: Check service endpoints
  kubectl get endpoints myapp-service -n myapp
  # NAME           ENDPOINTS   AGE
  # myapp-service  <none>      5m   ← NO endpoints! Pods not matched to service

Step 2: Check why no endpoints
  kubectl describe service myapp-service -n myapp
  # Selector: app=myapp,version=v2

  kubectl get pods -n myapp --show-labels
  # NAME           LABELS
  # myapp-pod-1    app=myapp,version=v1  ← version mismatch!

ROOT CAUSE:
  Service selector requires version=v2
  Deployment labels pods with version=v1
  Labels and selectors MUST match exactly

FIX:
  kubectl patch deployment myapp \
    -n myapp \
    -p '{"spec":{"template":{"metadata":{"labels":{"version":"v2"}}}}}'

  # Or in the deployment yaml:
  template:
    metadata:
      labels:
        app: myapp
        version: v2   # must match service selector

PREVENTION:
  Use a standard label schema enforced by admission controller
  or OPA Gatekeeper policy
```

---

## Scenario 3: Terraform apply hangs indefinitely, no error

```
SYMPTOMS:
  - terraform apply starts, resource creation logged
  - After 10 minutes: no progress, no error, just waiting
  - Resource partially created in Azure

INVESTIGATION:

Step 1: Identify which resource is stuck
  # In separate terminal:
  terraform state list    # see what's in state
  
  # Resource in state = created, Terraform waiting for it to reach "Succeeded" state
  # Check Azure:
  az resource show --ids $RESOURCE_ID --query "properties.provisioningState"
  # Returns: "Creating" (still provisioning)

Step 2: Check the actual Azure operation
  az monitor activity-log list \
    --resource-id $RESOURCE_ID \
    --query "[].{Time:eventTimestamp,Status:status.value,Op:operationName.localizedValue}"
  # May show: "Running" for 10+ minutes → Azure-side issue, not Terraform

Step 3: Common stuck resources:
  - AKS cluster: node pool provisioning stuck (check node pool status)
  - Azure SQL: creating geo-replica takes 30+ min
  - VNet peering: both sides must be "Connected"
  - Key Vault private endpoint: DNS propagation

RESOLUTION OPTIONS:
  A) Wait (some resources genuinely take 20-30 min)
     terraform apply --timeout 60m

  B) Cancel and investigate:
     Ctrl+C (terraform marks resource as "tainted" internally)
     Check Azure Portal for operation status
     May need: terraform state rm + re-import after manual fix

  C) If stuck due to a dependency (e.g., role assignment race condition):
     resource "time_sleep" "wait_for_rbac" {
       create_duration = "30s"
       depends_on      = [azurerm_role_assignment.main]
     }
```

---

## Scenario 4: Pipeline passes but production app returns 500

```
SYMPTOMS:
  - Build pipeline: all green
  - Deploy pipeline: all green, slot swap completed
  - Production app returns 500 for all requests
  - Smoke test in pipeline passed against staging slot

INVESTIGATION:

Step 1: Check production logs immediately
  az webapp log tail --name myapp --resource-group rg-prod
  # "System.InvalidOperationException: No connection string for 'Default'"

Step 2: Connection string missing
  az webapp config connection-string list \
    --name myapp --resource-group rg-prod
  # Empty! No connection strings

Step 3: Understand slot settings
  # STICKY settings: don't swap with slot
  # NON-STICKY settings: swap along with the slot

  # Connection strings were configured as SLOT SETTINGS (sticky)
  # They were defined on the staging slot → stayed on staging after swap
  # Production slot never had them → app fails

ROOT CAUSE: Slot-specific settings were not defined on the production slot
  Connection strings marked as "Slot setting" don't swap
  Either configure them on both slots OR make them non-sticky

FIX:
  # Configure on production slot directly:
  az webapp config connection-string set \
    --name myapp \
    --resource-group rg-prod \
    --settings "Default=Server=...;Database=proddb" \
    --connection-string-type SQLAzure

  # In Terraform:
  resource "azurerm_linux_web_app" "prod" {
    connection_string {
      name  = "Default"
      type  = "SQLAzure"
      value = "Server=${azurerm_mssql_server.main.fqdn};..."
    }
    # ⚠️ slot_setting must match between prod and staging slots
  }
```

---

## Scenario 5: kubectl exec works but app can't connect to database

```
SYMPTOMS:
  - App pods: Running, Healthy
  - Database: accessible from dev machines
  - App logs: "Connection timeout: PostgreSQL at 10.0.3.5:5432"
  - kubectl exec into pod: nc -zv 10.0.3.5 5432 → SUCCEEDS

ROOT CAUSE INVESTIGATION:

Step 1: Ruling out network
  nc -zv 10.0.3.5 5432  ← succeeds from pod
  → NOT a network/NSG issue for raw TCP

Step 2: Check the actual connection error in detail
  psql -h 10.0.3.5 -U myapp -d mydb
  # "SSL connection required. Use --ssl-mode or add sslmode=require to connection string"

  Or:
  # "FATAL: password authentication failed for user myapp"

Step 3: Connection string in the pod
  kubectl exec myapp-pod -- env | grep DATABASE_URL
  # DATABASE_URL=postgresql://myapp:password@10.0.3.5/mydb
  # ← No sslmode=require
  # ← PostgreSQL on Azure requires SSL

FIX:
  # Add SSL mode to connection string:
  DATABASE_URL=postgresql://myapp:password@10.0.3.5/mydb?sslmode=require

  # In Kubernetes secret:
  kubectl create secret generic db-credentials \
    --from-literal=url="postgresql://myapp:$DB_PASS@10.0.3.5/mydb?sslmode=require"
```

---

## Scenario 6: Terraform plan shows massive unexpected changes after upgrade

```
SYMPTOMS:
  - Upgraded azurerm provider from 3.75 → 3.90
  - terraform plan shows 47 resources to replace
  - No code changes made

INVESTIGATION:

Step 1: Read provider changelog
  # https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/3.90-upgrade-guide
  # "azurerm_kubernetes_cluster: the default_node_pool.kubelet_config block
  #  is now required when upgrade_settings is specified"

Step 2: Identify which resource shows the replacement
  terraform plan 2>&1 | grep "must be replaced" | head -20
  # azurerm_kubernetes_cluster.main must be replaced
  # → reason: default_node_pool.0.upgrade_settings forces replacement when combined with kubelet_config

Step 3: Check if replacement is actually necessary
  # The resource didn't change — the PROVIDER'S understanding of it changed
  # Some provider upgrades recompute resource IDs or force plan diffs

RESOLUTION:
  Option A: Pin to previous working provider version temporarily
    version = "= 3.75.0"
    terraform init -upgrade
    
  Option B: Update code to match new provider expectations
    default_node_pool {
      upgrade_settings {
        max_surge = "33%"
      }
      kubelet_config {}   # add empty block to satisfy new requirement
    }
    lifecycle {
      ignore_changes = [default_node_pool[0].kubelet_config]
    }

  Option C: Use moved + import to avoid replacement
    # If provider changed how it reads existing resource:
    # terraform state rm azurerm_kubernetes_cluster.main
    # terraform import azurerm_kubernetes_cluster.main /subscriptions/.../cluster
    # This re-reads from Azure with new provider — may resolve diff
```

---

## Scenario 7: Pipeline works locally but fails in CI with "access denied"

```
SYMPTOMS:
  - Pipeline uses AzureCLI task to run az commands
  - Error: "AuthorizationFailed: Principal does not have access to perform operation"
  - Same commands work when run with your personal account

INVESTIGATION:

Step 1: Identify WHICH principal is failing
  # In pipeline, add:
  - script: az account show
    displayName: Who am I?
  # Shows: service principal object ID

  # Check its role assignments:
  SP_ID=$(az account show --query user.name -o tsv)
  az role assignment list --assignee $SP_ID --all -o table

Step 2: Common gaps:
  # Principal has Contributor on RG but not on specific resource types
  # Missing: Microsoft.Authorization/roleAssignments/write  ← needed to assign roles
  # Missing: Microsoft.ContainerService/managedClusters/listClusterUserCredential/action
  # Missing: Microsoft.KeyVault/vaults/secrets/read (if Key Vault uses RBAC model)

Step 3: Identify exact permission needed
  # Error message often includes the action:
  # "does not have authorization to perform action
  #  'Microsoft.ContainerService/managedClusters/listClusterUserCredential/action'"
  # → Need that specific action on the AKS resource

FIX:
  # Add specific permission to existing role or create custom role:
  az role assignment create \
    --role "Azure Kubernetes Service Cluster User Role" \
    --assignee $SP_OBJECT_ID \
    --scope "/subscriptions/$SUB/resourceGroups/rg-prod/providers/Microsoft.ContainerService/managedClusters/aks-prod"

  # In Terraform:
  resource "azurerm_role_assignment" "pipeline_aks" {
    scope                = azurerm_kubernetes_cluster.main.id
    role_definition_name = "Azure Kubernetes Service Cluster User Role"
    principal_id         = data.azuread_service_principal.pipeline.object_id
  }
```

---

## Scenario 8: HPA not scaling despite high CPU

```
SYMPTOMS:
  - CPU consistently at 85% (threshold: 70%)
  - HPA shows: TARGETS 85%/70%, MINPODS 2, MAXPODS 10, REPLICAS 2
  - kubectl get hpa → replicas not increasing

INVESTIGATION:

Step 1: Describe the HPA
  kubectl describe hpa myapp-hpa -n myapp
  # Conditions:
  #   AbleToScale: False
  #   Reason: BackoffBothDirections
  #   Message: "the time since the previous scale is too long 57m0s"
  # → HPA can't scale because pods keep failing → backoff period

Step 2: Why are new pods failing?
  kubectl get events -n myapp --field-selector reason=FailedCreate
  # "0/3 nodes are available: 3 Insufficient memory"
  
  → Node pool is out of memory — can't schedule new pods

Step 3: Cluster autoscaler check
  kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml
  # "Last Scale Up: 45 minutes ago"
  # "Scale Up Blocked: cooldown period (10 minutes)"
  # But 45 min ago was last attempt... check again:
  # "Node group: agentpool: max size reached (5/5)"
  
  → Node pool already at max (5 nodes), cluster autoscaler can't add more

ROOT CAUSE:
  Node pool max replicas (5) is too low for the workload
  All 5 nodes are full → can't schedule more pods → HPA can't scale

FIX:
  # Increase node pool max:
  az aks nodepool update \
    --cluster-name aks-prod \
    --resource-group rg-prod \
    --name agentpool \
    --max-count 10

  # In Terraform:
  resource "azurerm_kubernetes_cluster" "main" {
    default_node_pool {
      enable_auto_scaling = true
      min_count           = 3
      max_count           = 15    # was 5, increase based on workload needs
    }
  }
```

---

## Scenario 9: Intermittent authentication failures for managed identity

```
SYMPTOMS:
  - App Service with System-Assigned MI reading from Key Vault
  - Works 99% of the time, fails ~1% with "ManagedIdentityCredential authentication failed"
  - Error: "IMDS endpoint returned 429"

ROOT CAUSE:
  IMDS = Instance Metadata Service (169.254.169.254)
  429 = Too Many Requests
  
  App is calling DefaultAzureCredential() on EVERY database call
  → Each call gets a new token → hammering IMDS endpoint
  → IMDS rate limits to prevent abuse

FIX:
  Token caching — DefaultAzureCredential already caches tokens,
  but you must REUSE the credential object:

  # WRONG: creates new credential per request
  def get_secret(name):
      credential = DefaultAzureCredential()   # new cred = no cache benefit
      client = SecretClient(vault_url, credential)
      return client.get_secret(name).value

  # CORRECT: one credential instance for the application lifetime
  _credential = DefaultAzureCredential()

  def get_secret(name):
      client = SecretClient(vault_url, _credential)   # reuses cached token
      return client.get_secret(name).value

  # Dependency injection (FastAPI example):
  @lru_cache(maxsize=1)
  def get_credential():
      return DefaultAzureCredential()
```

---

## Scenario 10: terraform destroy fails — resource has dependencies

```
SYMPTOMS:
  terraform destroy → error:
  "Cannot delete resource X because dependent resource Y exists"

EXAMPLES:
  Cannot delete subnet: NIC/private endpoint still attached
  Cannot delete VNet: subnet exists
  Cannot delete Key Vault: soft-delete retention active
  Cannot delete resource group: contains resources Terraform doesn't manage

INVESTIGATION:
  # Find unmanaged resources in resource group:
  az resource list --resource-group rg-prod \
    --query "[].{Name:name, Type:type}" -o table

  # Compare with terraform state:
  terraform state list
  # Resources in Azure but NOT in state = unmanaged, Terraform doesn't know about them

FIX OPTIONS:

  Option A: Import unmanaged resources into state, then destroy
    terraform import azurerm_network_interface.unknown /subscriptions/.../nic-name
    # Now Terraform knows about it → destroy works

  Option B: Delete unmanaged resources manually first
    az network nic delete --name nic-name --resource-group rg-prod
    terraform destroy   # now works

  Option C: Use -target to destroy in dependency order
    terraform destroy -target=azurerm_subnet.main    # fails if NIC exists
    # First: terraform destroy -target=azurerm_network_interface.main
    # Then:  terraform destroy -target=azurerm_subnet.main
    # Then:  terraform destroy

  Option D: Use remove_all flag in AzureRM (removes RG and all contents)
    resource "azurerm_resource_group" "main" {
      ...
    }
    # terraform destroy → Azure deletes the RG and everything in it
    # Even resources Terraform doesn't manage!
    # ⚠️ DANGEROUS for production — use only in development
```

---

## Quick Diagnostic Commands Reference

```bash
# ── AKS Cluster Health ──────────────────────────────────────────────
kubectl get nodes -o wide                    # node status and IPs
kubectl top nodes                            # CPU/memory usage
kubectl get pods -A | grep -v Running        # all non-running pods
kubectl get events -A --sort-by='.lastTimestamp' | tail -30  # recent events
kubectl describe pod <pod> | tail -30        # last events for a pod
kubectl logs <pod> --previous                # logs from crashed container

# ── Network Debugging ──────────────────────────────────────────────
kubectl run debug --rm -it --image=busybox -- sh
  # Inside: nslookup kubernetes.default.svc.cluster.local
  #          wget -O- http://myservice.myns.svc.cluster.local/health
  #          nc -zv 10.0.3.5 5432

# ── Azure Resource Health ──────────────────────────────────────────
az resource show --ids $ID --query "properties.provisioningState"
az monitor activity-log list --resource-id $ID --start-time 1h -o table
az webapp log tail --name myapp --resource-group rg-prod

# ── Terraform Debugging ────────────────────────────────────────────
TF_LOG=DEBUG terraform plan 2>&1 | tee tf-debug.log
terraform show -json tfplan.bin | jq '.resource_changes[] | select(.change.actions[] == "delete")'
terraform state list | grep "module.networking"
terraform state show 'module.networking.azurerm_subnet.main["app"]'
```

---

*Next: `10_blind_spots_rapid_fire.md`*
