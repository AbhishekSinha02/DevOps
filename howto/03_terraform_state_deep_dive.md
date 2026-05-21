# Terraform State — Deep Dive How-To
> Level: Advanced | The #1 area where candidates fail senior interviews. ⚠️ = classic trap

---

## State Internals

---

### ⚠️ How the state file is structured

```json
// terraform.tfstate (simplified)
{
  "version": 4,
  "terraform_version": "1.6.0",
  "serial": 42,           // increments every apply — used for conflict detection
  "lineage": "abc-123",   // unique ID for this state — NEVER changes
  "outputs": {
    "vnet_id": { "value": "/subscriptions/.../vnet-main", "type": "string" }
  },
  "resources": [
    {
      "module": "module.networking",
      "mode": "managed",        // or "data"
      "type": "azurerm_virtual_network",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/azurerm\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "id": "/subscriptions/.../vnet-main",
            "name": "vnet-main",
            "address_space": ["10.0.0.0/16"]
            // ALL resource attributes stored here — INCLUDING SECRETS
          },
          "dependencies": ["azurerm_resource_group.main"]
        }
      ]
    }
  ]
}
```

**Key insight:** `serial` increments on each write. If two `applies` run simultaneously and both read serial=42, the second one to write will fail with a conflict error (this is how optimistic locking works before blob leases).

---

### ⚠️ How state locking works in Azure Blob backend

```
Timeline:
  Pipeline A: init → plan → apply starts
                               │
                               ├── Acquires blob LEASE (exclusive write lock)
                               │   lease ID: abc-123-xyz
                               │
  Pipeline B: apply starts ────┤
                               │   Tries to acquire lease → FAILS
                               │   Error: "Error acquiring the state lock"
                               │
  Pipeline A: apply finishes──►├── Releases lease
                               │
  Pipeline B: retries ─────────┤── Acquires lease → proceeds
```

**Locking is NOT magic:** It only works when using a backend that supports locking. Local state has NO locking.

```bash
# Manually check if state is locked:
az storage blob show \
  --account-name stterraformstate \
  --container-name tfstate \
  --name prod/main.tfstate \
  --query "properties.lease" -o table
# "leaseState": "leased" → locked
# "leaseState": "available" → unlocked

# Break stale lock (use only when CERTAIN no apply is running):
az storage blob lease break \
  --account-name stterraformstate \
  --container-name tfstate \
  --blob-name prod/main.tfstate
```

---

### How `terraform show` and `terraform state list` work

```bash
# List all resources in state
terraform state list
# module.networking.azurerm_virtual_network.main
# module.networking.azurerm_subnet.main["web"]
# azurerm_resource_group.main

# Show details of one resource
terraform state show module.networking.azurerm_virtual_network.main
# Prints all attributes as they're stored in state

# Show full state as JSON
terraform show -json | jq '.values.root_module.resources[].address'

# Show planned changes
terraform show tfplan.bin         # binary plan
terraform show -json tfplan.bin   # JSON (scriptable)
```

---

## State Manipulation

---

### ⚠️ How `terraform state mv` works — and when it's risky

```bash
# Move within same state (rename/restructure):
terraform state mv \
  azurerm_subnet.web \
  azurerm_subnet.app

# Move into a module:
terraform state mv \
  azurerm_virtual_network.main \
  module.networking.azurerm_virtual_network.main

# Move between state files (different backends):
terraform state mv \
  -state=old.tfstate \
  -state-out=new.tfstate \
  azurerm_resource_group.main \
  azurerm_resource_group.main

# ⚠️ ALWAYS run terraform plan after state mv to verify "No changes"
# If plan shows destroy + create, the mv wasn't correct

# ⚠️ ALWAYS back up state before mv:
terraform state pull > backup-$(date +%Y%m%d-%H%M%S).tfstate
```

---

### How `terraform state rm` removes resources from state without deleting them

```bash
# Remove from state — resource still exists in Azure
terraform state rm azurerm_resource_group.legacy

# Use cases:
# 1. Handing a resource to another team's state
# 2. Resource was imported but you want to stop managing it
# 3. State is corrupted for one resource — remove and re-import

# Remove a module (all resources in it):
terraform state rm module.old_networking

# Remove a for_each resource with a specific key:
terraform state rm 'azurerm_subnet.main["data"]'
# Note: quotes needed for keys with special chars
```

---

### ⚠️ How to force resource replacement without destroying manually

```bash
# Terraform 0.15.2+ (deprecates terraform taint)
terraform apply -replace="azurerm_linux_virtual_machine.app"
terraform apply -replace="module.aks.azurerm_kubernetes_cluster.main"

# Multiple replacements:
terraform apply \
  -replace="azurerm_linux_virtual_machine.app[0]" \
  -replace="azurerm_linux_virtual_machine.app[1]"

# Use cases:
# - VM in bad state but Terraform thinks it's healthy
# - Certificate needs renewal
# - AKS node pool OS disk corrupted
```

---

### How to pull and push state manually

```bash
# Pull current remote state to stdout (or file)
terraform state pull > current-state.json
terraform state pull | jq '.resources[].type' | sort | uniq  # list resource types

# Push modified state back (DANGEROUS — bypasses validation)
terraform state push modified-state.json
# ⚠️ Only use push when absolutely necessary (e.g., manual state repair)
# Always increment "serial" field by 1 when pushing manually
```

---

## Drift Detection & Refresh

---

### ⚠️ How `terraform refresh` works — and why it's deprecated

```bash
# OLD way (deprecated in Terraform 1.x):
terraform refresh   # updates state to match real-world, then exits

# NEW way:
terraform apply -refresh-only   # shows what changed in real-world, asks to update state
terraform plan -refresh=false   # skip refresh (faster plans, but may miss drift)

# WORKFLOW for drift detection:
terraform apply -refresh-only
# If shows changes: someone changed infra manually (drift detected)
# Options:
#   1. Accept drift: apply the refresh-only (state matches reality)
#   2. Fix drift: run normal apply (Terraform will revert manual changes)
```

---

### How to detect drift in CI without applying

```bash
# In a scheduled pipeline (nightly drift detection):
terraform init
terraform plan -detailed-exitcode -refresh=true

# Exit codes:
# 0 = No changes
# 1 = Error
# 2 = Changes detected (drift or pending changes)

# In Azure Pipelines:
- script: |
    terraform plan -detailed-exitcode -out=drift.plan
    EXIT_CODE=$?
    if [ $EXIT_CODE -eq 2 ]; then
      echo "##vso[task.logissue type=warning]DRIFT DETECTED in production infrastructure"
      echo "##vso[task.complete result=SucceededWithIssues]"
    elif [ $EXIT_CODE -ne 0 ]; then
      exit 1
    fi
  displayName: Drift Detection
```

---

## State Recovery

---

### ⚠️ How to recover from a corrupted state file

```bash
# STEP 1: Don't panic. First, take a backup:
terraform state pull > emergency-backup-$(date +%s).tfstate

# STEP 2: Enable versioning on state blob (should already be on):
az storage blob list-versions \
  --account-name stterraformstate \
  --container-name tfstate \
  --name prod/main.tfstate \
  --output table

# STEP 3: Restore a previous version:
PREVIOUS_VERSION_ID="..."   # from list above
az storage blob copy start \
  --source-uri "https://stterraformstate.blob.core.windows.net/tfstate/prod/main.tfstate?versionid=$PREVIOUS_VERSION_ID" \
  --destination-container tfstate \
  --destination-blob prod/main.tfstate \
  --account-name stterraformstate

# STEP 4: Verify restored state:
terraform state list  # should show expected resources
terraform plan        # should show "No changes" or minimal drift
```

---

### How to reconstruct state from scratch (nuclear option)

```bash
# When state is completely unrecoverable:

# STEP 1: Create empty state by reinitializing
rm -f terraform.tfstate terraform.tfstate.backup
terraform init

# STEP 2: Import every resource back into state
# Find all Azure resources in the resource group:
az resource list --resource-group rg-prod --query "[].{Type:type,Name:name,Id:id}" -o table

# STEP 3: Import each one (tedious but recoverable):
terraform import azurerm_resource_group.main /subscriptions/.../resourceGroups/rg-prod
terraform import azurerm_virtual_network.main /subscriptions/.../virtualNetworks/vnet-main
# ... repeat for each resource

# STEP 4: terraform plan should show "No changes" when done
# Any "changes to be applied" means config doesn't match reality → fix config
```

---

## State Architecture Patterns

---

### ⚠️ How to decide on state file granularity

```
TOO COARSE (one state for everything):
  ✗ 500 resources = slow plans (every plan reads/evaluates all 500)
  ✗ One failed apply blocks ALL changes
  ✗ Teams stepping on each other
  ✗ State lock contention

TOO FINE (one state per resource):
  ✗ Hundreds of init/plan/apply runs for a simple change
  ✗ Complex dependency management via remote_state
  ✗ Operational nightmare

RECOMMENDED: Per-layer, per-environment
  platform/hub/        → shared network, DNS, monitoring (changes rarely)
  platform/iam/        → RBAC, managed identities
  teams/app-a/dev/     → app-a dev environment
  teams/app-a/prod/    → app-a prod environment
  teams/app-b/dev/
  teams/app-b/prod/
```

---

### How to migrate from local to remote backend

```bash
# 1. Add backend block to main.tf:
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "stterraformstate"
    container_name       = "tfstate"
    key                  = "myapp/prod.tfstate"
  }
}

# 2. Run init — Terraform detects backend change and migrates:
terraform init
# "Do you want to copy existing state to the new backend? yes"

# 3. Verify:
terraform state list  # same resources visible from remote
rm terraform.tfstate  # delete local state (it's now in Azure)
```

---

### ⚠️ How `-target` flag works — and why it's dangerous

```bash
# Apply ONLY specific resources (and their dependencies)
terraform apply -target=azurerm_resource_group.main
terraform apply -target=module.networking
terraform apply -target='azurerm_subnet.main["app"]'

# ⚠️ DANGERS:
# 1. Creates hidden drift: Terraform state diverges from config
# 2. Downstream resources may be inconsistent
# 3. Should ONLY be used for:
#    a. Emergency targeted fix
#    b. First-time resource bootstrapping order
#    c. Breaking circular dependencies temporarily

# ⚠️ NEVER use -target as standard practice in CI/CD
# If you find yourself using -target often → rethink state structure
```

---

## Output & Dependency Management

---

### ⚠️ How `output depends_on` prevents premature reads

```hcl
output "cluster_endpoint" {
  value     = azurerm_kubernetes_cluster.main.kube_config[0].host
  depends_on = [
    azurerm_role_assignment.aks_acr_pull   # ensure role exists before exposing endpoint
  ]
  # Without depends_on: output available before role assignment exists
  # Consumer module might try to deploy to AKS before it can pull images
}
```

---

### How to use `output` for cross-module data sharing

```hcl
# modules/networking/outputs.tf
output "subnet_ids" {
  value = {
    for name, subnet in azurerm_subnet.main :
    name => subnet.id
  }
  description = "Map of subnet name to subnet ID"
}

# Root module:
module "networking" { source = "./modules/networking" }

module "aks" {
  source    = "./modules/aks"
  subnet_id = module.networking.subnet_ids["aks"]
}

# ⚠️ If modules/networking/outputs.tf doesn't export subnet_ids,
# you get: "Unsupported attribute" error at plan time
```

---

## Terraform Graph & Visualization

---

### How to visualize the resource dependency graph

```bash
# Generate DOT format graph
terraform graph | dot -Tsvg > terraform-graph.svg
terraform graph | dot -Tpng > terraform-graph.png

# Plan-specific graph (shows only what would change):
terraform plan -out=tfplan
terraform graph -plan=tfplan | dot -Tsvg > plan-graph.svg

# Install graphviz if needed:
# apt-get install graphviz   (Linux)
# brew install graphviz      (Mac)
# choco install graphviz     (Windows)

# Online viewer: paste DOT output at https://dreampuf.github.io/GraphvizOnline/
```

---

### ⚠️ How Terraform determines execution order from the graph

```
Terraform builds a DAG (Directed Acyclic Graph):
  Resource A ──► Resource B ──► Resource C
                     │
                     └──► Resource D

Execution order:
  Phase 1: Resource A (no dependencies)
  Phase 2: Resource B (depends on A)
  Phase 3: Resource C and D in PARALLEL (both depend only on B)

# ⚠️ Parallel execution means order within a phase is non-deterministic
# Don't rely on alphabetical or code-order for execution sequence
# Use explicit references or depends_on to enforce order
```

---

*Next: `04_azure_devops_pipeline_howto.md`*
