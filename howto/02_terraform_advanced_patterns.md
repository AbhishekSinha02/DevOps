# Terraform Advanced Patterns — How-To Reference
> Level: Intermediate → Advanced | Blind spots marked with ⚠️

---

## Dynamic Blocks

---

### How to use `dynamic` blocks to conditionally create nested blocks

```hcl
# Without dynamic: must always include the block or use multiple resources
resource "azurerm_storage_account" "main" {
  name                     = var.name
  resource_group_name      = var.resource_group_name
  location                 = var.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  # dynamic block — only emits if var.ip_rules is non-empty
  dynamic "network_rules" {
    for_each = length(var.ip_rules) > 0 ? [1] : []  # 0 or 1 iteration
    content {
      default_action             = "Deny"
      ip_rules                   = var.ip_rules
      virtual_network_subnet_ids = var.subnet_ids
    }
  }
}

# ⚠️ PATTERN: use [1] or [] to toggle a single-instance block on/off
# for_each = var.condition ? [1] : []
```

---

### ⚠️ How `dynamic` works with repeated blocks (multiple instances)

```hcl
variable "ingress_rules" {
  type = list(object({
    port     = number
    protocol = string
    source   = string
  }))
}

resource "azurerm_network_security_group" "main" {
  name                = "nsg-app"
  resource_group_name = var.resource_group_name
  location            = var.location

  dynamic "security_rule" {
    for_each = var.ingress_rules
    iterator = rule         # rename the iterator (default is block name)
    content {
      name                       = "rule-${rule.key}"
      priority                   = 100 + (rule.key * 10)
      direction                  = "Inbound"
      access                     = "Allow"
      protocol                   = rule.value.protocol
      source_port_range          = "*"
      destination_port_range     = tostring(rule.value.port)
      source_address_prefix      = rule.value.source
      destination_address_prefix = "*"
    }
  }
}
```

---

### How to nest `dynamic` blocks inside `dynamic` blocks

```hcl
variable "node_pools" {
  type = list(object({
    name   = string
    size   = string
    taints = list(string)
  }))
}

resource "azurerm_kubernetes_cluster_node_pool" "pools" {
  for_each = { for np in var.node_pools : np.name => np }

  name                  = each.value.name
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size               = each.value.size

  dynamic "node_taints" {    # ← not a real block, shown for pattern
    for_each = each.value.taints
    content {
      key    = split("=", node_taints.value)[0]
      value  = split("=", split(":", node_taints.value)[0])[1]
      effect = split(":", node_taints.value)[1]
    }
  }
}
```

---

## The `moved` Block

---

### ⚠️ How to rename a resource without destroying it (moved block)

```hcl
# Scenario: You renamed "azurerm_subnet.web_subnet" to "azurerm_subnet.web"
# Without moved block: Terraform deletes old, creates new

# terraform 1.1+: add moved block
moved {
  from = azurerm_subnet.web_subnet
  to   = azurerm_subnet.web
}

# After apply, remove the moved block (it's a one-time migration instruction)
```

---

### ⚠️ How to move a resource into a module

```hcl
# Before: resource defined in root
# resource "azurerm_virtual_network" "main" { ... }

# After: moved into module
# module "networking" { source = "./modules/networking" }
# which contains: resource "azurerm_virtual_network" "main" { ... }

moved {
  from = azurerm_virtual_network.main
  to   = module.networking.azurerm_virtual_network.main
}
```

---

### How to move a `for_each` resource to a different key

```hcl
# Before: for_each = { "old_key" = ... }
# After:  for_each = { "new_key" = ... }

moved {
  from = azurerm_subnet.main["old_key"]
  to   = azurerm_subnet.main["new_key"]
}
```

---

## The `import` Block (Terraform 1.5+)

---

### How to import existing Azure resources into Terraform state

```hcl
# Option A: import block (1.5+) — code-first
import {
  to = azurerm_resource_group.main
  id = "/subscriptions/abc/resourceGroups/rg-existing"
}

import {
  to = azurerm_virtual_network.main
  id = "/subscriptions/abc/resourceGroups/rg-existing/providers/Microsoft.Network/virtualNetworks/vnet-main"
}

# Then generate config:
# terraform plan -generate-config-out=generated.tf
# Review generated.tf, clean it up, run terraform plan (should show no changes)
```

```bash
# Option B: CLI import (all versions)
terraform import azurerm_resource_group.main \
  /subscriptions/abc123/resourceGroups/rg-existing

# Find the Azure resource ID:
az group show --name rg-existing --query id -o tsv
```

---

### ⚠️ How to find the correct import ID for Azure resources

```bash
# Resource Group
/subscriptions/{sub}/resourceGroups/{name}

# Virtual Network
/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Network/virtualNetworks/{name}

# Subnet
/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Network/virtualNetworks/{vnet}/subnets/{name}

# Key Vault
/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.KeyVault/vaults/{name}

# AKS Cluster
/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.ContainerService/managedClusters/{name}

# Get any resource's full ID via CLI:
az resource show --ids $(az resource list --name myresource --query "[0].id" -o tsv) --query id -o tsv
```

---

## The `check` Block (Terraform 1.5+)

---

### How to add non-blocking assertions with `check`

```hcl
# check blocks validate conditions AFTER apply — they warn, not fail
check "app_service_healthy" {
  data "http" "health" {
    url = "https://${azurerm_linux_web_app.main.default_hostname}/health"
  }
  
  assert {
    condition     = data.http.health.status_code == 200
    error_message = "App Service health check returned ${data.http.health.status_code}"
  }
}

# ⚠️ check block WARNINGS don't fail terraform apply
# Use postcondition (in lifecycle) to FAIL on bad state
```

---

## The `terraform_data` Resource

---

### ⚠️ How `terraform_data` replaces `null_resource`

```hcl
# Terraform 1.4+: terraform_data is built-in (no null provider needed)
resource "terraform_data" "bootstrap" {
  triggers_replace = [
    azurerm_kubernetes_cluster.main.id,   # re-run when cluster recreated
    var.bootstrap_script_version          # re-run when version bumps
  ]

  provisioner "local-exec" {
    command = "kubectl apply -f ${path.module}/manifests/base.yml"
    environment = {
      KUBECONFIG = base64decode(azurerm_kubernetes_cluster.main.kube_config_raw)
    }
  }
}

# ⚠️ null_resource still works but prefer terraform_data for new configs
```

---

## Module Patterns

---

### How to source a module from different locations

```hcl
# Local path
module "networking" {
  source = "./modules/networking"
}

# Terraform Registry (public)
module "aks" {
  source  = "Azure/aks/azurerm"
  version = "7.5.0"
}

# Git repository
module "platform" {
  source = "git::https://github.com/myorg/terraform-modules.git//networking?ref=v1.2.0"
  # double slash = path within repo, ?ref = tag/branch/commit
}

# Azure DevOps git
module "shared" {
  source = "git::https://myorg@dev.azure.com/myorg/Platform/_git/terraform-modules//aks?ref=v2.0"
}
```

---

### ⚠️ How module outputs and `depends_on` interact

```hcl
module "networking" {
  source = "./modules/networking"
}

module "aks" {
  source = "./modules/aks"
  subnet_id = module.networking.app_subnet_id  # implicit dependency (correct)
}

# ⚠️ depends_on on a module means: re-plan ALL resources in the module
# if ANY resource in the dependency changes. Use sparingly.
module "aks" {
  source     = "./modules/aks"
  depends_on = [module.networking]  # ← heavy-handed; prefer explicit output references
}
```

---

### How to pass providers into modules

```hcl
# Module must declare which providers it needs:
# modules/networking/main.tf
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 3.0"
      configuration_aliases = [azurerm.primary, azurerm.secondary]
    }
  }
}

resource "azurerm_virtual_network" "primary" {
  provider = azurerm.primary
  # ...
}

# Root module passes providers in:
module "networking" {
  source = "./modules/networking"
  providers = {
    azurerm.primary   = azurerm.eastus
    azurerm.secondary = azurerm.westus
  }
}
```

---

## Workspaces

---

### ⚠️ How workspaces interact with remote backend keys

```hcl
# With workspace-aware backend, state files are:
# azurerm backend: tfstate/<workspace>/main.tfstate
# local backend:   terraform.tfstate.d/<workspace>/terraform.tfstate

# ⚠️ Workspace "default" is the ONLY workspace if you never create others
# terraform workspace list   →  * default
# This is NOT a separate env — it's just the unnamed state

# Pattern: use workspace name in resource names
locals {
  suffix = terraform.workspace == "default" ? "" : "-${terraform.workspace}"
}

resource "azurerm_resource_group" "main" {
  name = "rg-myapp${local.suffix}"  # "rg-myapp" or "rg-myapp-staging"
}
```

---

### How to switch workspaces safely in CI/CD

```bash
# ⚠️ NEVER run workspace select manually in a shared CI agent
# Two pipelines running simultaneously could select different workspaces
# and write to the wrong state

# CORRECT: use -var-file per environment, separate backend keys
# environments/dev/main.tf  → backend key: dev/main.tfstate
# environments/prod/main.tf → backend key: prod/main.tfstate
# No workspace switching needed — different root modules

# If you must use workspaces in CI:
terraform init
terraform workspace select $ENVIRONMENT || terraform workspace new $ENVIRONMENT
terraform plan -out=tfplan
# Ensure no other pipeline can run concurrently (state locking handles this)
```

---

## Remote State

---

### ⚠️ How `terraform_remote_state` differs from a data source

```hcl
# terraform_remote_state reads another state file's OUTPUTS
# It does NOT read resources directly

# Platform team's state outputs:
output "hub_vnet_id" {
  value = azurerm_virtual_network.hub.id
}

# App team reads platform state:
data "terraform_remote_state" "platform" {
  backend = "azurerm"
  config = {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "stterraformstate"
    container_name       = "tfstate"
    key                  = "platform/hub.tfstate"
  }
}

resource "azurerm_virtual_network_peering" "to_hub" {
  remote_virtual_network_id = data.terraform_remote_state.platform.outputs.hub_vnet_id
}

# ⚠️ COUPLING WARNING: if platform team removes the output, app team breaks
# Alternative: use azurerm data sources to look up by name (looser coupling)
data "azurerm_virtual_network" "hub" {
  name                = "vnet-hub"
  resource_group_name = "rg-hub"
}
```

---

## Provisioners

---

### ⚠️ When (not) to use provisioners

```hcl
# Terraform provisioners are a LAST RESORT
# Problems: not tracked in state, fail silently on re-runs, destroy order issues

# ✓ Acceptable use: bootstrapping something Terraform can't do natively
resource "azurerm_linux_virtual_machine" "main" {
  # ...
  
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get install -y myapp",
      "sudo systemctl enable myapp"
    ]
    connection {
      type        = "ssh"
      user        = "azureuser"
      private_key = file(var.ssh_private_key_path)
      host        = self.public_ip_address
    }
  }
  
  # on_failure: continue means don't fail terraform even if provisioner fails
  # on_failure: fail (default) means terraform marks resource as tainted
}

# ✗ Wrong use: any operation that could be done by the Azure API
# Use azurerm_resource / azurerm data sources instead
```

---

### How `local-exec` provisioner runs commands on the Terraform host

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  # ...
  
  provisioner "local-exec" {
    command = <<-EOT
      az aks get-credentials \
        --name ${self.name} \
        --resource-group ${self.resource_group_name} \
        --overwrite-existing
      kubectl apply -f ${path.module}/manifests/
    EOT
    interpreter = ["/bin/bash", "-c"]
    environment = {
      AZURE_SUBSCRIPTION_ID = var.subscription_id
    }
  }
}
```

---

## Random & Time Providers

---

### How to generate unique resource names

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  # Result: "abc123"
}

resource "azurerm_storage_account" "main" {
  name = "st${var.app_name}${random_string.suffix.result}"
  # "stmyapp abc123" → must be globally unique, 3-24 chars, lowercase alphanumeric
}

# ⚠️ random_string regenerates on every plan unless you use:
resource "random_string" "suffix" {
  keepers = {
    app_name = var.app_name  # only regenerate when app_name changes
  }
}
```

---

### ⚠️ How `random_password` differs from `random_string`

```hcl
resource "random_password" "db" {
  length           = 20
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>?"
  min_upper        = 2
  min_lower        = 2
  min_numeric      = 2
  min_special      = 2
}

# Store in Key Vault (don't output it)
resource "azurerm_key_vault_secret" "db_password" {
  name         = "db-admin-password"
  value        = random_password.db.result
  key_vault_id = azurerm_key_vault.main.id
}

# ⚠️ random_password.result IS stored in state — secure your state file
```

---

### How `time_rotating` and `time_static` work

```hcl
# time_static: a fixed timestamp, only changes when keeper changes
resource "time_static" "created_at" {}
output "created_at" {
  value = time_static.created_at.rfc3339
}

# time_rotating: rotates on a schedule (useful for cert rotation tracking)
resource "time_rotating" "password_rotation" {
  rotation_days = 90
}

resource "random_password" "rotated" {
  keepers = {
    rotation_time = time_rotating.password_rotation.id  # changes every 90 days
  }
  length = 32
}
```

---

## Partial Backend Configuration

---

### ⚠️ How partial backend config enables reusable configurations

```hcl
# backend.tf — partial: only structure, no values
terraform {
  backend "azurerm" {
    # intentionally empty — values passed at init time
  }
}
```

```bash
# Pass backend config at init:
terraform init \
  -backend-config="resource_group_name=rg-tfstate" \
  -backend-config="storage_account_name=stterraformstate" \
  -backend-config="container_name=tfstate" \
  -backend-config="key=myapp/prod.tfstate"

# Or use a backend config file per environment:
# backend-dev.conf:
# resource_group_name  = "rg-tfstate"
# storage_account_name = "stterraformstate"
# container_name       = "tfstate"
# key                  = "myapp/dev.tfstate"

terraform init -backend-config=backend-dev.conf
```

---

## The `locals` Block — Advanced Patterns

---

### How to build a resource matrix with `locals`

```hcl
locals {
  environments = ["dev", "staging", "prod"]
  regions      = ["eastus", "westus2"]

  # Create all combinations: dev-eastus, dev-westus2, staging-eastus, ...
  env_region_combos = {
    for combo in setproduct(local.environments, local.regions) :
    "${combo[0]}-${combo[1]}" => {
      environment = combo[0]
      region      = combo[1]
    }
  }
}

resource "azurerm_resource_group" "matrix" {
  for_each = local.env_region_combos
  name     = "rg-myapp-${each.key}"
  location = each.value.region
  tags     = { Environment = each.value.environment }
}
```

---

### ⚠️ How `setproduct` generates cartesian products

```hcl
locals {
  # All combinations of two lists
  pairs = setproduct(["a", "b"], ["x", "y"])
  # [["a","x"], ["a","y"], ["b","x"], ["b","y"]]
  
  # Three lists
  triples = setproduct(["dev","prod"], ["eastus","westus"], ["app","db"])
  # 2 × 2 × 2 = 8 combinations
}
```

---

### How to reference `locals` in module for DRY configuration

```hcl
locals {
  common_tags = {
    ManagedBy   = "Terraform"
    Project     = var.project
    Environment = var.environment
    CostCenter  = var.cost_center
  }
  
  name_prefix = "${var.project}-${var.environment}"
}

resource "azurerm_resource_group" "main" {
  name     = "${local.name_prefix}-rg"
  location = var.location
  tags     = local.common_tags
}

resource "azurerm_virtual_network" "main" {
  name                = "${local.name_prefix}-vnet"
  resource_group_name = azurerm_resource_group.main.name
  location            = var.location
  tags                = local.common_tags
}
```

---

## Terraform Functions — Advanced

---

### ⚠️ How `cidrsubnet` and `cidrhost` automate IP addressing

```hcl
variable "vnet_cidr" {
  default = "10.0.0.0/16"
}

locals {
  # cidrsubnet(prefix, newbits, netnum)
  # newbits: how many extra bits to add (extends the prefix)
  # netnum: which subnet number
  
  web_subnet  = cidrsubnet(var.vnet_cidr, 8, 1)  # 10.0.1.0/24
  app_subnet  = cidrsubnet(var.vnet_cidr, 8, 2)  # 10.0.2.0/24
  data_subnet = cidrsubnet(var.vnet_cidr, 8, 3)  # 10.0.3.0/24
  
  # cidrhost: specific IP in a CIDR block
  gateway_ip  = cidrhost(local.web_subnet, 1)     # 10.0.1.1
  app_ip      = cidrhost(local.web_subnet, 10)    # 10.0.1.10
}

# Auto-generate subnets for N environments
locals {
  subnet_map = {
    for i, env in var.environments :
    env => cidrsubnet(var.vnet_cidr, 8, i + 1)
  }
  # {dev="10.0.1.0/24", staging="10.0.2.0/24", prod="10.0.3.0/24"}
}
```

---

### How `element` and `chunklist` work

```hcl
locals {
  zones     = ["1", "2", "3"]
  vm_count  = 7
  
  # element: wraps around at end of list
  vm_zones = [
    for i in range(local.vm_count) :
    element(local.zones, i)
  ]
  # ["1","2","3","1","2","3","1"] — distributes VMs across zones evenly
  
  # chunklist: split list into chunks
  batches   = chunklist(range(20), 5)
  # [[0,1,2,3,4],[5,6,7,8,9],[10,11,12,13,14],[15,16,17,18,19]]
}
```

---

### ⚠️ How `alltrue` and `anytrue` work for validation

```hcl
variable "node_pool_sizes" {
  type = list(number)
}

locals {
  # alltrue: all elements are true
  all_valid = alltrue([for s in var.node_pool_sizes : s >= 1 && s <= 100])
  
  # anytrue: at least one element is true
  any_gpu = anytrue([for np in var.node_pools : np.enable_gpu])
}

variable "environments" {
  type = list(string)
  validation {
    condition     = alltrue([for e in var.environments : contains(["dev","staging","prod"], e)])
    error_message = "Each environment must be dev, staging, or prod."
  }
}
```

---

*Next: `03_terraform_state_deep_dive.md`*
