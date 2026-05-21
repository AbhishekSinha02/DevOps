# Terraform & HCL Core — How-To Reference
> Level: Simple → Intermediate | Blind spots marked with ⚠️

---

## HCL Syntax & Expressions

---

### How to write a heredoc string in HCL

```hcl
resource "azurerm_linux_virtual_machine" "main" {
  custom_data = base64encode(<<-EOT
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    echo "Hello from ${var.environment}" > /var/www/html/index.html
  EOT
  )
}
```
`<<-EOT` strips leading whitespace. `<<EOT` does not.

---

### ⚠️ How string interpolation differs from direct reference

```hcl
# WRONG for non-string types — wraps in string, loses type
variable "count" { type = number }
value = "${var.count}"      # becomes string "3", not number 3

# CORRECT — direct reference preserves type
value = var.count

# Interpolation IS correct for string building
name = "${var.prefix}-${var.environment}-rg"
```

---

### How to use conditional (ternary) expressions

```hcl
locals {
  sku        = var.is_prod ? "P2v3" : "B1"
  node_count = var.environment == "prod" ? 3 : 1
  subnet_id  = var.use_custom_subnet ? var.custom_subnet_id : azurerm_subnet.default.id
}
```

---

### ⚠️ How `for` expressions work — list vs map output

```hcl
# List output: [for item in collection : expression]
locals {
  names = [for s in var.services : upper(s.name)]
  # ["API", "WORKER", "SCHEDULER"]

  # With filter:
  prod_names = [for s in var.services : s.name if s.environment == "prod"]
}

# Map output: {for item in collection : key => value}
locals {
  service_map = {for s in var.services : s.name => s.port}
  # { "api" = 8080, "worker" = 9090 }

  # Map from map: iterate over an existing map
  upper_tags = {for k, v in var.tags : upper(k) => lower(v)}
}
```

---

### ⚠️ How splat expressions work (and when they fail)

```hcl
# Old splat (only for lists): resource[*].attribute
output "all_vm_ids" {
  value = azurerm_linux_virtual_machine.app[*].id
  # Works only when count is used
}

# Full splat (works for any): [for item in list : item.attribute]
output "all_ids" {
  value = [for vm in azurerm_linux_virtual_machine.app : vm.id]
  # Works with count AND for_each
}

# ⚠️ GOTCHA: splat on for_each returns a map, not a list
# azurerm_subnet.main[*].id  ← FAILS with for_each
# Use: values(azurerm_subnet.main)[*].id  or [for s in azurerm_subnet.main : s.id]
```

---

### How to use `toset`, `tolist`, `tomap` type conversion

```hcl
# toset: removes duplicates, sorts, use for for_each
variable "regions" {
  type    = list(string)
  default = ["eastus", "westus", "eastus"]  # duplicate!
}

resource "azurerm_resource_group" "regional" {
  for_each = toset(var.regions)  # becomes {"eastus", "westus"}
  name     = "rg-${each.key}"
  location = each.key
}

# tomap: convert list of objects to map
locals {
  subnet_map = tomap({
    "web"  = "10.0.1.0/24"
    "app"  = "10.0.2.0/24"
    "data" = "10.0.3.0/24"
  })
}
```

---

### How to use `flatten` for nested lists

```hcl
variable "regions_and_zones" {
  default = [
    { region = "eastus",  zones = ["1", "2", "3"] },
    { region = "westus2", zones = ["1", "2"] }
  ]
}

locals {
  # Without flatten: [[{region,zone},{region,zone}],[{...}]]
  # With flatten: [{region,zone},{region,zone},{region,zone},...]
  all_zone_combos = flatten([
    for r in var.regions_and_zones : [
      for z in r.zones : {
        region = r.region
        zone   = z
      }
    ]
  ])
}

resource "something" "per_zone" {
  for_each = { for combo in local.all_zone_combos :
    "${combo.region}-${combo.zone}" => combo
  }
}
```

---

### ⚠️ How `try()` prevents errors on missing attributes

```hcl
# Without try: errors if optional attribute is absent
local { port = var.config.port }  # ← errors if port not set

# With try: returns fallback value instead of erroring
locals {
  port    = try(var.config.port, 8080)
  db_host = try(azurerm_postgresql_server.main.fqdn, "localhost")
  tag_env = try(data.azurerm_resource_group.existing.tags["Environment"], "unknown")
}
```

---

### How `can()` validates expressions without erroring

```hcl
# can() returns true/false — does the expression succeed?
locals {
  has_custom_port = can(var.config.port)
  
  # Useful in variable validation:
}

variable "image_uri" {
  type = string
  validation {
    condition     = can(regex("^\\d+\\.\\d+\\.\\d+$", var.image_uri))
    error_message = "image_uri must be a semantic version like 1.2.3"
  }
}
```

---

### How to use `coalesce` and `coalescelist`

```hcl
# coalesce: returns first non-null, non-empty string argument
locals {
  name = coalesce(var.custom_name, var.default_name, "fallback-name")
  # returns first that isn't null or ""

  # coalescelist: first non-empty list
  subnet_ids = coalescelist(var.custom_subnet_ids, [azurerm_subnet.default.id])
}
```

---

### ⚠️ How `one()` works — the safer single-element extractor

```hcl
# PROBLEM: resource[0] errors if count=0
output "ip" {
  value = azurerm_public_ip.main[0].ip_address  # errors when count=0
}

# SOLUTION: one() returns null if empty, value if single, errors if >1
output "ip" {
  value = one(azurerm_public_ip.main[*].ip_address)
}

# Use with data sources that may return 0 or 1 results
data "azurerm_key_vault" "existing" {
  count               = var.use_existing_kv ? 1 : 0
  name                = var.existing_kv_name
  resource_group_name = var.existing_kv_rg
}
locals {
  kv_id = one(data.azurerm_key_vault.existing[*].id)  # null if not queried
}
```

---

## Type System

---

### How to define complex variable types

```hcl
variable "subnets" {
  type = map(object({
    address_prefix    = string
    service_endpoints = optional(list(string), [])
    delegation = optional(object({
      name    = string
      actions = list(string)
    }))
  }))
}

# Usage:
subnets = {
  "web" = {
    address_prefix    = "10.0.1.0/24"
    service_endpoints = ["Microsoft.Sql"]
    # delegation omitted — uses default (null)
  }
  "app" = {
    address_prefix = "10.0.2.0/24"
    # service_endpoints omitted — uses default ([])
  }
}
```

---

### ⚠️ How `optional()` in object types works (Terraform 1.3+)

```hcl
variable "app_config" {
  type = object({
    name        = string
    port        = optional(number, 8080)     # default 8080
    enable_ssl  = optional(bool, true)       # default true
    tags        = optional(map(string), {})  # default empty map
  })
}

# Caller only provides required fields:
app_config = {
  name = "myapp"
  # port gets 8080, enable_ssl gets true, tags gets {}
}
```

---

### How to use `any` type — and why it's a trap

```hcl
# any means Terraform infers the type from the value
variable "config" {
  type = any   # ← avoid for complex objects; lose type safety
}

# Better: always be explicit
variable "config" {
  type = object({
    name = string
    size = number
  })
}
```

---

### How `sensitive` works in variables and outputs

```hcl
variable "admin_password" {
  type      = string
  sensitive = true   # value hidden in plan/apply output
}

output "connection_string" {
  value     = "Server=${azurerm_sql_server.main.fqdn};Password=${var.admin_password}"
  sensitive = true   # must mark output sensitive if it uses sensitive value
}

# ⚠️ GOTCHA: all outputs that reference a sensitive value MUST be marked sensitive
# or Terraform errors: "Output refers to sensitive values"
```

---

### ⚠️ How `nonsensitive()` strips the sensitive marker

```hcl
# Use when you KNOW it's safe to expose — e.g., a hash, not the raw value
output "password_hash" {
  value = nonsensitive(bcrypt(var.admin_password))
  # The bcrypt hash is safe to log; raw password is not
}

# ⚠️ Never use nonsensitive() just to silence the error — understand WHY first
```

---

## Meta-Arguments

---

### ⚠️ How `depends_on` differs from implicit dependencies

```hcl
# Implicit dependency: Terraform sees the reference
resource "azurerm_role_assignment" "main" {
  scope        = azurerm_key_vault.main.id        # ← implicit: KV created first
  principal_id = azurerm_user_assigned_identity.main.principal_id
}

# Explicit depends_on: for HIDDEN dependencies Terraform can't see
resource "azurerm_kubernetes_cluster" "main" {
  depends_on = [
    azurerm_role_assignment.aks_subnet_contributor  # AKS needs this role to exist
    # but there's no reference to it in the AKS resource block
  ]
}

# ⚠️ COMMON MISTAKE: adding depends_on when you should use a reference
# depends_on forces re-evaluation of the ENTIRE resource on any change
# implicit reference only re-evaluates the specific attribute
```

---

### How `lifecycle` `create_before_destroy` works

```hcl
resource "azurerm_app_service_plan" "main" {
  lifecycle {
    create_before_destroy = true
    # Normal order: destroy old → create new (causes downtime)
    # With flag:    create new → destroy old (zero downtime)
  }
}
# ⚠️ Only works if the resource name/ID can coexist during transition
# Some resources require unique names → will fail even with this flag
```

---

### ⚠️ How `ignore_changes` handles nested blocks vs attributes

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  lifecycle {
    ignore_changes = [
      # Attribute path — dot notation:
      tags["LastModified"],
      
      # Entire attribute:
      default_node_pool[0].node_count,
      
      # ⚠️ Ignore entire block (careful — ignores ALL changes to block):
      default_node_pool,
      
      # Cannot use: ignore_changes = [all]  ← not valid HCL
      # Instead: use -target or lifecycle.replace_triggered_by
    ]
  }
}
```

---

### How `replace_triggered_by` forces replacement on change

```hcl
# Terraform 1.2+
resource "azurerm_linux_virtual_machine" "app" {
  lifecycle {
    replace_triggered_by = [
      azurerm_network_interface.main.id,  # if NIC changes, replace VM too
      var.boot_script_version             # if script version bumps, replace VM
    ]
  }
}
```

---

### How `precondition` and `postcondition` work

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  lifecycle {
    precondition {
      condition     = var.node_count >= 3
      error_message = "Production AKS requires at least 3 nodes for HA."
    }
    
    postcondition {
      condition     = self.kube_config_raw != null && self.kube_config_raw != ""
      error_message = "Cluster was created but kubeconfig is empty — check network."
    }
  }
}

# Variable validation (evaluated at plan time):
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging, or prod."
  }
}
```

---

## Key Functions Reference

---

### How to use string functions

```hcl
locals {
  # Case
  upper_env = upper(var.environment)         # "PROD"
  lower_env = lower(var.environment)         # "prod"
  
  # Trimming
  clean = trimspace("  hello  ")             # "hello"
  trim  = trim("##hello##", "#")             # "hello"
  
  # Checking
  starts = startswith(var.name, "rg-")       # true/false
  ends   = endswith(var.name, "-prod")       # true/false
  has    = strcontains(var.name, "prod")     # true/false (Terraform 1.5+)
  
  # Splitting/joining
  parts  = split(",", "a,b,c")              # ["a","b","c"]
  joined = join("-", ["a", "b", "c"])       # "a-b-c"
  
  # Replace
  slug   = replace(var.name, " ", "-")      # "my-app"
  
  # Formatting
  padded = format("%05d", 42)               # "00042"
  pretty = formatlist("item-%s", ["a","b"]) # ["item-a","item-b"]
  
  # Regex
  match  = regex("(\\d+)", "port-8080")    # ["8080"]
  valid  = can(regex("^rg-", var.rg_name)) # true/false
}
```

---

### How to use collection functions

```hcl
locals {
  items = ["b", "a", "c", "a"]

  sorted   = sort(items)                   # ["a","a","b","c"]
  unique   = distinct(items)               # ["b","a","c"]
  reversed = reverse(items)               # ["a","c","a","b"]
  length   = length(items)                # 4
  contains = contains(items, "a")         # true
  index    = index(items, "c")            # 2
  
  # Map operations
  m      = { a = 1, b = 2, c = 3 }
  keys   = keys(m)                        # ["a","b","c"]
  vals   = values(m)                      # [1,2,3]
  lookup = lookup(m, "b", 0)             # 2 (0 is default)
  has    = contains(keys(m), "a")        # true
  merged = merge(m, { d = 4 })           # {a=1,b=2,c=3,d=4}
  
  # Slice
  first3 = slice(items, 0, 3)            # ["b","a","c"]
  
  # zipmap: create map from two lists
  zipped = zipmap(["a","b"], [1, 2])     # {a=1, b=2}
}
```

---

### ⚠️ How `lookup` vs direct access differs

```hcl
locals {
  m = { a = "1" }
  
  # Direct access: errors if key missing
  val = local.m["b"]           # error: key "b" not found
  
  # lookup: returns default if key missing (never errors)
  val = lookup(local.m, "b", "default")  # "default"
  
  # try: most flexible
  val = try(local.m["b"], "default")     # "default"
}
```

---

### How to use `jsonencode` and `jsondecode`

```hcl
locals {
  # Encode HCL to JSON string (for ARM templates, custom data, etc.)
  policy_json = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:Get*"]
      Resource = "*"
    }]
  })

  # Decode JSON string back to HCL object
  config = jsondecode(file("${path.module}/config.json"))
  port   = local.config.port    # access decoded value
}

# Use in resource:
resource "azurerm_resource_group_policy_assignment" "main" {
  parameters = jsonencode({
    listOfAllowedLocations = { value = var.allowed_locations }
  })
}
```

---

### How `templatefile` works

```hcl
# cloud-init.sh.tpl:
# #!/bin/bash
# export APP_NAME="${app_name}"
# export DB_HOST="${db_host}"
# export PORT="${port}"

resource "azurerm_linux_virtual_machine" "main" {
  custom_data = base64encode(templatefile("${path.module}/cloud-init.sh.tpl", {
    app_name = var.app_name
    db_host  = azurerm_postgresql_server.main.fqdn
    port     = 8080
  }))
}

# ⚠️ GOTCHA: templatefile uses ${} for all substitutions
# Escape literal $ signs: $${literal_dollar}
```

---

### How `file`, `filebase64`, `filesha256` work

```hcl
locals {
  # Read file content as string
  script_content = file("${path.module}/scripts/init.sh")
  
  # Base64 encode file (for custom_data, startup scripts)
  script_b64 = filebase64("${path.module}/scripts/init.sh")
  
  # Hash file — trigger resource replacement when file changes
  script_hash = filesha256("${path.module}/scripts/init.sh")
}

resource "azurerm_linux_virtual_machine" "main" {
  # VM replaced when script file content changes
  tags = { ScriptVersion = local.script_hash }
  lifecycle {
    replace_triggered_by = [local.script_hash]
  }
}
```

---

### How to use `path` built-in references

```hcl
# path.module   — directory of the current module's .tf files
# path.root     — directory of the root module (where terraform is run)
# path.cwd      — current working directory

resource "local_file" "output" {
  filename = "${path.root}/outputs/result.json"
  content  = jsonencode(local.results)
}

data "template_file" "script" {
  template = file("${path.module}/scripts/deploy.sh.tpl")
}
```

---

### ⚠️ How `format` vs string interpolation differs for numbers

```hcl
locals {
  n = 7
  
  # Interpolation: always converts to string
  s1 = "${n}"         # "7"
  
  # format: controlled formatting
  s2 = format("%d", n)       # "7"
  s3 = format("%03d", n)     # "007"
  s4 = format("%.2f", 3.1)   # "3.10"
  
  # Useful for zero-padded resource names
  vm_name = format("vm-%03d", count.index + 1)  # "vm-001", "vm-002"
}
```

---

### How `abs`, `ceil`, `floor`, `max`, `min` work

```hcl
locals {
  # Rounding
  up   = ceil(2.1)    # 3
  down = floor(2.9)   # 2
  
  # Range
  biggest  = max(1, 5, 3)   # 5
  smallest = min(1, 5, 3)   # 1
  
  # Practical: calculate burst node count
  burst_count = max(var.min_nodes, ceil(var.expected_pods / var.pods_per_node))
}
```

---

## Provider Configuration

---

### How to configure multiple providers (provider aliasing)

```hcl
# Default provider
provider "azurerm" {
  features {}
  subscription_id = var.primary_subscription_id
}

# Aliased provider for a second subscription
provider "azurerm" {
  alias           = "dr"
  features {}
  subscription_id = var.dr_subscription_id
}

# Use aliased provider in a resource
resource "azurerm_resource_group" "dr" {
  provider = azurerm.dr          # ← specify alias
  name     = "rg-dr"
  location = "westus2"
}

# Pass aliased provider into a module
module "dr_networking" {
  source = "./modules/networking"
  providers = {
    azurerm = azurerm.dr         # ← module uses aliased provider
  }
}
```

---

### ⚠️ How provider version constraints work

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.80"    # >= 3.80.0, < 4.0.0  (most common)
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = ">= 2.40, < 3.0"   # range constraint
    }
    random = {
      source  = "hashicorp/random"
      version = "= 3.5.1"    # exact pin
    }
  }
}

# Operator meanings:
# =  x.y.z   exact version only
# != x.y.z   exclude this version
# >  x.y.z   greater than
# >= x.y.z   greater than or equal
# <  x.y.z   less than
# <= x.y.z   less than or equal
# ~> x.y     pessimistic constraint: >= x.y, < (x+1).0
# ~> x.y.z   pessimistic constraint: >= x.y.z, < x.(y+1).0
```

---

### How to lock provider versions with `terraform providers lock`

```bash
# Generate or update .terraform.lock.hcl for specific platforms
terraform providers lock \
  -platform=linux_amd64 \
  -platform=windows_amd64 \
  -platform=darwin_arm64

# Commit .terraform.lock.hcl to git — ensures ALL team members
# and CI agents use the exact same provider binary hashes

# ⚠️ If you add a new platform after initial lock:
terraform providers lock -platform=linux_arm64  # adds arm64 hashes to existing lock
```

---

### How `required_version` constrains Terraform CLI

```hcl
terraform {
  required_version = ">= 1.6, < 2.0"
  # Enforces: CI agents and developers must use Terraform 1.6+
  # Without this: silent behavior differences between versions
}
```

---

*Next: `02_terraform_advanced_patterns.md`*
