# Terraform — Infrastructure as Code (Beginner to Advanced)
### Your Mentor Says: *"If it's not in code, it doesn't exist. If you can't reproduce it in 10 minutes, it's a liability."*

---

## Core Terraform Workflow

```
Write (.tf files)
       │
       ▼
terraform init         ← download providers, init backend
       │
       ▼
terraform plan         ← show what WILL change (dry run)
       │
       ▼
terraform apply        ← execute the plan
       │
       ▼
terraform destroy      ← tear down all managed resources
```

---

## Terraform State — The Most Important Concept

```
Your .tf files          Terraform State (.tfstate)         Real Azure
(desired state)         (known state)                      (actual state)
      │                        │                                 │
      │◄──────── plan ─────────┤◄─────────── refresh ───────────┤
      │                        │                                 │
      └──────── apply ─────────┘──────────── API calls ─────────►│
```

The **state file** is Terraform's record of what it has created. Without it, Terraform can't manage existing resources.

---

## Beginner Questions

---

### Q1. What are the core components of a Terraform configuration?

**Answer:**

```hcl
# provider.tf — tells Terraform which cloud API to use
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.80"          # ~> means >= 3.80, < 4.0
    }
  }
  required_version = ">= 1.6"
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

# main.tf — the resources you want to create
resource "azurerm_resource_group" "main" {
  name     = "rg-myapp-prod"
  location = "eastus"
  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}

# variables.tf — input parameters
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

# outputs.tf — values to export after apply
output "resource_group_id" {
  value = azurerm_resource_group.main.id
}
```

---

### Q2. What is the difference between `resource`, `data`, `variable`, `local`, and `output`?

**Answer:**

| Block Type | Purpose | Example |
|---|---|---|
| `resource` | Create/manage infrastructure | `resource "azurerm_vnet" "main"` |
| `data` | Read existing infrastructure (read-only) | `data "azurerm_resource_group" "existing"` |
| `variable` | Input parameters | `variable "env" { default = "dev" }` |
| `local` | Computed local values (not input) | `local.full_name = "${var.app}-${var.env}"` |
| `output` | Export values for use by other configs | `output "vnet_id" { value = azurerm_vnet.main.id }` |

```hcl
# data source: read something that already exists
data "azurerm_key_vault" "existing" {
  name                = "kv-shared-prod"
  resource_group_name = "rg-shared"
}

# Use its ID in a new resource
resource "azurerm_key_vault_secret" "app_secret" {
  key_vault_id = data.azurerm_key_vault.existing.id
  name         = "db-password"
  value        = random_password.db.result
}

# local: computed value used multiple times
locals {
  app_name     = "${var.project}-${var.environment}"
  common_tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_app_service" "main" {
  name     = local.app_name
  tags     = local.common_tags
}
```

---

### Q3. What is a remote backend and why is it critical for teams?

**Answer:**

By default, Terraform state is stored in `terraform.tfstate` on your local machine. This breaks team collaboration.

**Problems with local state:**
- Team member A runs apply → state on A's laptop
- Team member B runs apply → B has no state → Terraform thinks nothing exists → creates duplicates

**Remote backend solves this:**

```hcl
# backend.tf
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "stterraformstate001"
    container_name       = "tfstate"
    key                  = "prod/main.tfstate"
  }
}
```

**Benefits:**
1. **Shared state** — all team members read/write the same state
2. **State locking** — Azure Blob Storage uses leases; only one `apply` at a time
3. **Versioning** — enable blob versioning for state history
4. **Security** — state can contain secrets; storage account can be private + RBAC-protected

**Terraform to create the backend storage:**

```hcl
# Run this BEFORE your main infrastructure, without a remote backend
# bootstrap/main.tf

resource "azurerm_resource_group" "tfstate" {
  name     = "rg-terraform-state"
  location = "eastus"
}

resource "azurerm_storage_account" "tfstate" {
  name                     = "stterraformstate001"
  resource_group_name      = azurerm_resource_group.tfstate.name
  location                 = azurerm_resource_group.tfstate.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  
  blob_properties {
    versioning_enabled = true
  }
}

resource "azurerm_storage_container" "tfstate" {
  name                  = "tfstate"
  storage_account_name  = azurerm_storage_account.tfstate.name
  container_access_type = "private"
}
```

---

## Intermediate Questions

---

### Q4. What are Terraform Modules and how do you structure them?

**Answer:**

A **module** is a reusable, self-contained Terraform configuration. Think of it as a function in programming.

```
modules/
├── networking/
│   ├── main.tf         ← VNet, subnets, NSGs
│   ├── variables.tf
│   └── outputs.tf
├── aks-cluster/
│   ├── main.tf         ← AKS cluster, node pools
│   ├── variables.tf
│   └── outputs.tf
└── app-service/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf

environments/
├── dev/
│   └── main.tf         ← calls modules with dev values
└── prod/
    └── main.tf         ← calls modules with prod values
```

**Module definition:**

```hcl
# modules/networking/variables.tf
variable "vnet_name" { type = string }
variable "address_space" { type = list(string) }
variable "subnets" {
  type = map(object({
    address_prefix = string
    service_endpoints = list(string)
  }))
}

# modules/networking/main.tf
resource "azurerm_virtual_network" "main" {
  name          = var.vnet_name
  address_space = var.address_space
  location      = var.location
  resource_group_name = var.resource_group_name
}

resource "azurerm_subnet" "main" {
  for_each = var.subnets
  
  name                 = each.key
  virtual_network_name = azurerm_virtual_network.main.name
  resource_group_name  = var.resource_group_name
  address_prefixes     = [each.value.address_prefix]
  service_endpoints    = each.value.service_endpoints
}

# modules/networking/outputs.tf
output "vnet_id" { value = azurerm_virtual_network.main.id }
output "subnet_ids" { value = { for k, v in azurerm_subnet.main : k => v.id } }
```

**Module call:**

```hcl
# environments/prod/main.tf
module "networking" {
  source = "../../modules/networking"
  
  vnet_name      = "vnet-myapp-prod"
  address_space  = ["10.0.0.0/16"]
  location       = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  subnets = {
    "snet-app" = {
      address_prefix    = "10.0.1.0/24"
      service_endpoints = ["Microsoft.Sql", "Microsoft.KeyVault"]
    }
    "snet-data" = {
      address_prefix    = "10.0.2.0/24"
      service_endpoints = ["Microsoft.Storage"]
    }
  }
}

# Use module output
resource "azurerm_app_service" "main" {
  ...
  virtual_network_subnet_id = module.networking.subnet_ids["snet-app"]
}
```

---

### Q5. What is `for_each` vs `count` and when do you use each?

**Answer:**

| | `count` | `for_each` |
|---|---|---|
| Input type | Number | Map or Set |
| Reference | `resource[0]`, `resource[1]` | `resource["key"]` |
| Delete behavior | Deletes by index — dangerous | Deletes by key — safe |
| Use case | Conditional (0 or 1) | Named/keyed resources |

**`count` pitfall:**

```hcl
# 3 subnets: ["app", "data", "mgmt"]
resource "azurerm_subnet" "main" {
  count = length(var.subnet_names)
  name  = var.subnet_names[count.index]
}
# Resources: subnet[0]=app, subnet[1]=data, subnet[2]=mgmt

# If you REMOVE "data" from the list:
# New state: subnet[0]=app, subnet[1]=mgmt
# Terraform: DESTROY subnet[1] (data), DESTROY subnet[2] (mgmt), CREATE new subnet[1] (mgmt)
# ← Destroys and recreates mgmt unnecessarily!
```

**`for_each` is safer:**

```hcl
resource "azurerm_subnet" "main" {
  for_each = toset(var.subnet_names)  # or use a map
  name     = each.value
}
# Resources: subnet["app"], subnet["data"], subnet["mgmt"]
# Remove "data": ONLY subnet["data"] is destroyed. Others untouched. ✓
```

**`count` for conditional resources:**

```hcl
variable "enable_bastion" { type = bool; default = false }

resource "azurerm_bastion_host" "main" {
  count = var.enable_bastion ? 1 : 0    # ← either 0 or 1
  ...
}
```

---

### Q6. Explain `terraform plan -out` and how it's used in CI/CD.

**Answer:**

```bash
# Save plan to file — captures exact changes at plan time
terraform plan -out=tfplan

# Apply EXACTLY the saved plan — no new evaluation
terraform apply tfplan
```

**Why this matters in CI/CD:**

```
Without -out:
  Pipeline stage 1: terraform plan  ← evaluates at 10:00am
  [1 hour later, someone else applies manually]
  Pipeline stage 2: terraform apply ← re-evaluates at 11:00am
  ← State is different! Apply might do unexpected things.

With -out:
  Pipeline stage 1: terraform plan -out=tfplan.bin
  Pipeline stage 2: terraform apply tfplan.bin  ← applies EXACTLY what was planned
```

**In Azure Pipelines:**

```yaml
- stage: Plan
  jobs:
  - job: TerraformPlan
    steps:
    - task: TerraformTaskV4@4
      inputs:
        provider: azurerm
        command: plan
        commandOptions: '-out=$(Pipeline.Workspace)/tfplan'
        environmentServiceNameAzureRM: 'Azure-SC'
    - publish: $(Pipeline.Workspace)/tfplan
      artifact: tfplan

- stage: Apply
  dependsOn: Plan
  jobs:
  - deployment: TerraformApply
    environment: 'production'    # ← approval gate here
    steps:
    - download: current
      artifact: tfplan
    - task: TerraformTaskV4@4
      inputs:
        provider: azurerm
        command: apply
        commandOptions: '$(Pipeline.Workspace)/tfplan/tfplan'
        environmentServiceNameAzureRM: 'Azure-SC'
```

---

## Advanced Questions

---

### Q7. What are Terraform Workspaces and when should (and shouldn't) you use them?

**Answer:**

Workspaces let you have multiple state files within the same backend configuration.

```bash
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod
terraform workspace select dev

# Each workspace gets its own state file:
# tfstate/dev.tfstate
# tfstate/staging.tfstate
# tfstate/prod.tfstate
```

**Usage in configuration:**

```hcl
locals {
  env_config = {
    dev = {
      sku      = "B1"
      replicas = 1
    }
    prod = {
      sku      = "P2v3"
      replicas = 3
    }
  }
  
  config = local.env_config[terraform.workspace]
}

resource "azurerm_app_service_plan" "main" {
  sku {
    tier = "Basic"
    size = local.config.sku
  }
}
```

**When to use workspaces:**
- Small teams, simple environments that share the same structure
- Feature branch environments (temporary)

**When NOT to use workspaces (use separate folders instead):**
- Production environments with vastly different configurations
- When you need different IAM/access per environment
- Large teams where accidental workspace-switch is a risk

**Mentor Tip:** In interviews, show you know the limitations. Many companies use separate state files per environment (separate folders) rather than workspaces for prod, because a `terraform workspace select prod` accident can be catastrophic.

---

### Q8. How do you import existing Azure resources into Terraform state?

**Answer:**

When infrastructure was created manually or by another tool:

```bash
# Old way (Terraform < 1.5) — one resource at a time
terraform import azurerm_resource_group.main /subscriptions/<sub-id>/resourceGroups/rg-existing

# New way (Terraform 1.5+) — import block in config
```

```hcl
# import.tf
import {
  to = azurerm_resource_group.main
  id = "/subscriptions/abc123/resourceGroups/rg-existing"
}

import {
  to = azurerm_virtual_network.main
  id = "/subscriptions/abc123/resourceGroups/rg-existing/providers/Microsoft.Network/virtualNetworks/vnet-main"
}
```

```bash
# Generate config from imports (Terraform 1.5+)
terraform plan -generate-config-out=generated.tf
```

**The import workflow:**

```
1. Write the resource block in .tf (matching the real resource)
2. Run: terraform import <resource_address> <azure_resource_id>
3. Run: terraform plan → should show "No changes" if config matches
4. If plan shows changes → update .tf config to match reality
5. Commit .tf files and state to version control
```

---

### Q9. How do you handle sensitive values in Terraform state?

**Answer:**

```hcl
# Mark outputs as sensitive
output "db_password" {
  value     = azurerm_postgresql_server.main.administrator_login_password
  sensitive = true    # hides value in plan/apply output
}

# Mark variables as sensitive
variable "admin_password" {
  type      = string
  sensitive = true
}
```

**The uncomfortable truth:** Sensitive values are still stored in plaintext in `.tfstate`. Mitigations:

```
1. Never commit state files to Git
2. Use remote backend (Azure Blob) with:
   - Private endpoint (no public access)
   - RBAC: only pipeline SPN has Storage Blob Data Contributor
   - Encryption at rest (automatic with Azure)
   - Soft delete + versioning
3. Use azurerm_key_vault_secret for actual secrets:
   resource "azurerm_key_vault_secret" "db_pwd" {
     name         = "db-password"
     value        = random_password.db.result
     key_vault_id = azurerm_key_vault.main.id
   }
   # State has the secret ID, not the value (KV handles the rest)
```

---

### Q10. Explain `terraform state mv`, `rm`, and `taint`.

**Answer:**

**`terraform state mv`** — rename/move resources in state without destroying them:

```bash
# Rename a resource in your .tf file (refactoring)
# Before: resource "azurerm_subnet" "web_subnet"
# After:  resource "azurerm_subnet" "app_subnet"

terraform state mv \
  azurerm_subnet.web_subnet \
  azurerm_subnet.app_subnet
# Now terraform plan shows no changes
```

**`terraform state rm`** — remove from state without destroying real resource:

```bash
# Stop managing a resource (e.g., handing it to another team's state)
terraform state rm azurerm_resource_group.legacy
# Resource still exists in Azure, Terraform just forgets about it
```

**`terraform taint`** (deprecated, use `-replace` flag now):

```bash
# Force recreation of a resource on next apply
terraform apply -replace="azurerm_virtual_machine.app"
# Useful when: resource is corrupted but Terraform thinks it's healthy
```

---

### Q11. What is `lifecycle` and what are its key arguments?

**Answer:**

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  ...
  
  lifecycle {
    # Don't destroy before creating replacement
    create_before_destroy = true

    # Ignore changes to these fields (e.g., auto-scaled by another system)
    ignore_changes = [
      default_node_pool[0].node_count,     # AKS autoscaler changes this
      tags["LastModified"],                 # changed by Azure Policy
    ]

    # Prevent accidental destruction of critical resources
    prevent_destroy = true

    # Custom validation
    precondition {
      condition     = var.node_count >= 3
      error_message = "AKS cluster must have at least 3 nodes for HA."
    }

    postcondition {
      condition     = self.kube_config_raw != ""
      error_message = "Cluster created but kubeconfig is empty."
    }
  }
}
```

**`prevent_destroy` use case:** Add it to your production AKS cluster, PostgreSQL, and Key Vault. If a plan ever tries to destroy them, Terraform will error and refuse.

---

### Q12. How do you structure Terraform for a large enterprise with multiple teams?

**Answer:**

```
infrastructure/
├── modules/                       ← shared, versioned modules
│   ├── networking/
│   ├── aks-cluster/
│   ├── app-service/
│   └── postgresql/
│
├── platform/                      ← platform team owns this
│   ├── shared-services/           ← hub VNet, DNS, Key Vault
│   │   ├── main.tf
│   │   └── backend.tf             ← state: platform/shared.tfstate
│   └── monitoring/
│
├── teams/
│   ├── team-ecommerce/
│   │   ├── dev/
│   │   │   └── main.tf            ← state: teams/ecommerce/dev.tfstate
│   │   └── prod/
│   │       └── main.tf            ← state: teams/ecommerce/prod.tfstate
│   └── team-payments/
│       ├── dev/
│       └── prod/
```

**Cross-team references using `terraform_remote_state`:**

```hcl
# team-ecommerce/prod/main.tf
# Read outputs from platform team's shared state
data "terraform_remote_state" "platform" {
  backend = "azurerm"
  config = {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "stterraformstate001"
    container_name       = "tfstate"
    key                  = "platform/shared.tfstate"
  }
}

# Use the hub VNet ID from platform state
resource "azurerm_virtual_network_peering" "to_hub" {
  name                      = "peer-to-hub"
  virtual_network_name      = azurerm_virtual_network.app.name
  remote_virtual_network_id = data.terraform_remote_state.platform.outputs.hub_vnet_id
}
```

---

## Terraform in Azure DevOps Pipeline

```yaml
# Complete Terraform pipeline
stages:
- stage: Validate
  jobs:
  - job: Validate
    pool: { vmImage: ubuntu-latest }
    steps:
    - task: TerraformInstaller@1
      inputs:
        terraformVersion: '1.7.x'

    - task: TerraformTaskV4@4
      displayName: Init
      inputs:
        provider: azurerm
        command: init
        backendServiceArm: 'Azure-SC'
        backendAzureRmResourceGroupName: 'rg-terraform-state'
        backendAzureRmStorageAccountName: 'stterraformstate001'
        backendAzureRmContainerName: 'tfstate'
        backendAzureRmKey: 'prod/main.tfstate'

    - task: TerraformTaskV4@4
      displayName: Validate
      inputs:
        provider: azurerm
        command: validate

    - script: |
        curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash
        tflint --init
        tflint
      displayName: tflint

- stage: Plan
  dependsOn: Validate
  jobs:
  - job: Plan
    steps:
    - task: TerraformTaskV4@4
      displayName: Plan
      inputs:
        provider: azurerm
        command: plan
        commandOptions: '-out=$(System.DefaultWorkingDirectory)/tfplan -var-file=prod.tfvars'
        environmentServiceNameAzureRM: 'Azure-SC'
    - publish: $(System.DefaultWorkingDirectory)/tfplan
      artifact: tfplan

- stage: Apply
  dependsOn: Plan
  jobs:
  - deployment: Apply
    environment: 'production'
    steps:
    - download: current
      artifact: tfplan
    - task: TerraformTaskV4@4
      displayName: Apply
      inputs:
        provider: azurerm
        command: apply
        commandOptions: '$(Pipeline.Workspace)/tfplan/tfplan'
        environmentServiceNameAzureRM: 'Azure-SC'
```

---

*Next: `06_powershell_azshell.md` — PowerShell and Azure CLI for DevOps*
