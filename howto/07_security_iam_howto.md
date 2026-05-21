# Security & IAM — How-To Reference
> Level: All levels | Blind spots marked with ⚠️ | Most missed in interviews

---

## Managed Identity

---

### ⚠️ How System-Assigned vs User-Assigned Managed Identity differ

```
SYSTEM-ASSIGNED MANAGED IDENTITY:
  - Created with and tied to ONE resource
  - Lifecycle: deleted when the resource is deleted
  - Identity: automatically named (random GUID)
  - Use case: simple scenarios, one resource needs one identity

USER-ASSIGNED MANAGED IDENTITY:
  - Created as a standalone Azure resource
  - Lifecycle: independent — lives beyond the resources it's assigned to
  - Can be assigned to MULTIPLE resources simultaneously
  - Can be pre-created and roles assigned BEFORE the resource exists
  - Use case: AKS pods (workload identity), shared identity across resources,
              pre-provisioned identity patterns (Terraform)

COMPARISON TABLE:
┌────────────────────────────┬──────────────────┬──────────────────────┐
│ Feature                    │ System-Assigned  │ User-Assigned        │
├────────────────────────────┼──────────────────┼──────────────────────┤
│ Creation                   │ With resource    │ Separately           │
│ Shared across resources    │ No               │ Yes                  │
│ Terraform dependency order │ After resource   │ Before resource      │
│ Survives resource deletion │ No               │ Yes                  │
│ AKS Workload Identity      │ No               │ Yes                  │
│ VMSS (scale set)           │ Yes (per VM)     │ Yes (shared)         │
└────────────────────────────┴──────────────────┴──────────────────────┘
```

---

### ⚠️ How to assign a Managed Identity RBAC roles correctly

```hcl
# User-assigned identity
resource "azurerm_user_assigned_identity" "app" {
  name                = "id-myapp-prod"
  resource_group_name = var.resource_group_name
  location            = var.location
}

# Grant Key Vault secrets access
resource "azurerm_role_assignment" "kv_reader" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"    # read secrets only
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}

# Grant ACR pull
resource "azurerm_role_assignment" "acr_pull" {
  scope                = azurerm_container_registry.main.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
  
  # ⚠️ For Managed Identity (not SPN), set this to avoid Terraform error:
  skip_service_principal_aad_check = true
}

# Assign identity to App Service
resource "azurerm_linux_web_app" "main" {
  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.app.id]
  }
}
```

---

### How to authenticate from code using Managed Identity

```python
# Python - DefaultAzureCredential tries in order:
# 1. EnvironmentCredential (SPN via env vars)
# 2. WorkloadIdentityCredential (AKS workload identity)
# 3. ManagedIdentityCredential (VM/App Service MI)
# 4. AzureCliCredential (developer local)
# 5. AzurePowerShellCredential
# 6. InteractiveBrowserCredential

from azure.identity import DefaultAzureCredential, ManagedIdentityCredential

# Use default chain (recommended for portability):
credential = DefaultAzureCredential()

# Force Managed Identity only (for App Service/VM in production):
credential = ManagedIdentityCredential()

# User-assigned MI with specific client ID:
credential = ManagedIdentityCredential(client_id="your-managed-identity-client-id")
```

```bash
# Azure CLI: authenticate using the VM's Managed Identity
az login --identity
az login --identity --username <client-id>  # user-assigned MI
```

---

## Azure RBAC

---

### ⚠️ How RBAC scope levels work

```
Management Group
└── Subscription
    └── Resource Group
        └── Resource (e.g., specific Key Vault)

# Role assigned at a higher scope = inherited at lower scopes
# Assign at the LOWEST scope that satisfies the requirement (least privilege)

# Examples:
az role assignment create \
  --role "Contributor" \
  --assignee $SP_OBJECT_ID \
  --scope "/subscriptions/$SUB_ID"   # dangerous: can modify ANYTHING in sub

az role assignment create \
  --role "Contributor" \
  --assignee $SP_OBJECT_ID \
  --scope "/subscriptions/$SUB_ID/resourceGroups/rg-prod"  # safer: just one RG

az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee $SP_OBJECT_ID \
  --scope "/subscriptions/$SUB_ID/resourceGroups/rg-prod/providers/Microsoft.KeyVault/vaults/kv-prod"
  # best: only this Key Vault
```

---

### ⚠️ Key Vault — RBAC vs Access Policy (the most confused topic)

```
TWO MODELS — mutually exclusive per vault:

ACCESS POLICY MODEL (legacy, default):
  - Permission plane: Key Vault → Access policies tab
  - Grant: Vault-level permissions (can't restrict to specific secrets)
  - Principal types: users, SPNs, managed identities
  - Max policies: 1024 per vault
  - CLI: az keyvault set-policy

RBAC MODEL (modern, recommended):
  - Permission plane: Azure RBAC (IAM tab on Key Vault)
  - Grant: Can scope to individual secrets, keys, certificates
  - Roles: Key Vault Secrets User, Key Vault Secrets Officer, Key Vault Administrator
  - Terraform: azurerm_role_assignment (not azurerm_key_vault_access_policy)
  - Requires: vault created with enable_rbac_authorization = true

# ⚠️ CANNOT MIX: if RBAC enabled, access policies are ignored entirely
# Check which model your vault uses:
az keyvault show --name myvault --query "properties.enableRbacAuthorization"
```

```hcl
# RBAC model vault:
resource "azurerm_key_vault" "main" {
  enable_rbac_authorization = true
  # ← No azurerm_key_vault_access_policy blocks — use azurerm_role_assignment
}

resource "azurerm_role_assignment" "kv_reader" {
  scope                = "${azurerm_key_vault.main.id}/secrets/my-secret"  # specific secret!
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}
```

---

### How soft-delete and purge protection affect Key Vault operations

```bash
# Soft delete (enabled by default since 2020):
# Deleted secrets go to "soft-deleted" state for 7-90 days
# Can be recovered during retention period
# Can be purged (permanently deleted) during retention period

# Purge protection: prevents anyone (including admins) from purging
# az keyvault update --enable-purge-protection true  ← IRREVERSIBLE

# Impact on Terraform:
# terraform destroy → KV goes to soft-deleted state
# terraform apply (recreate) → FAILS: "A soft-deleted vault with this name exists"

# Fix: purge the soft-deleted vault first
az keyvault purge --name kv-myapp-prod --location eastus

# Or in Terraform, use:
resource "azurerm_key_vault" "main" {
  soft_delete_retention_days = 7    # minimum
  purge_protection_enabled   = false  # allow purge (don't enable in prod)
}
```

---

## Service Principals

---

### ⚠️ How to create a Service Principal for Azure DevOps

```bash
# Create SPN with Contributor on a resource group:
az ad sp create-for-rbac \
  --name "sp-azure-devops-myapp-prod" \
  --role "Contributor" \
  --scopes "/subscriptions/$SUB_ID/resourceGroups/rg-prod" \
  --json-auth     # output includes all fields needed for service connection

# Output:
# {
#   "clientId": "abc-123",
#   "clientSecret": "secret...",
#   "subscriptionId": "sub-id",
#   "tenantId": "tenant-id",
#   "activeDirectoryEndpointUrl": ...,
#   "resourceManagerEndpointUrl": ...,
#   ...
# }

# In Azure DevOps:
# Project Settings → Service Connections → + New → Azure Resource Manager
# → App registration or managed identity → paste these values
```

---

### ⚠️ How SPN client secrets expire and what breaks

```bash
# Check when SPN secrets expire:
APP_ID="abc-123"
az ad app credential list --id $APP_ID --query "[].{End:endDateTime, Id:keyId}" -o table

# SPN secret expired → pipelines fail with:
# "AADSTS7000215: Invalid client secret provided"

# Rotate before expiry:
NEW_SECRET=$(az ad app credential reset \
  --id $APP_ID \
  --display-name "pipeline-secret-2024" \
  --years 1 \
  --query password -o tsv)

# Update in Azure DevOps service connection:
# Project Settings → Service Connections → Edit → update client secret

# ⚠️ Set calendar reminder 30 days before expiry
# Or better: use Managed Identity (no secrets, no expiry)
```

---

### How to use federated credentials (no secrets at all)

```bash
# Modern approach: OIDC federation — no secrets needed

# 1. In Azure DevOps, create service connection with "Workload Identity Federation":
# Project Settings → Service Connections → + New → Azure Resource Manager
# → Workload Identity federation (automatic)
# ADO creates an app registration + federated credential automatically

# 2. In Terraform pipelines, set ARM_USE_OIDC=true:
- task: AzureCLI@2
  inputs:
    azureSubscription: 'Azure-OIDC-SC'
    addSpnToEnvironment: true    # sets ARM_CLIENT_ID, ARM_TENANT_ID, ARM_OIDC_TOKEN
  inlineScript: |
    export ARM_USE_OIDC=true
    terraform plan
```

---

## Azure Policy

---

### ⚠️ How Azure Policy differs from Azure RBAC

```
RBAC:   WHO can do WHAT on WHICH resource (access control)
Policy: WHAT configurations are ALLOWED/REQUIRED (compliance)

They complement each other:
  RBAC: "Developer can't create public storage accounts" (no permission)
  Policy: "No storage accounts allowed without HTTPS-only" (audits or denies)

Policy effects (in order of enforcement strength):
  Disabled   → policy not evaluated
  Audit      → non-compliant logged but allowed
  AuditIfNotExists → audit if related resource doesn't exist
  Deny       → request blocked
  Modify     → automatically add/change tags or properties
  DeployIfNotExists → auto-deploy a related resource if missing
  Append     → add fields to resource (e.g., required tags)
```

---

### How to exempt a resource from Azure Policy

```bash
# Create an exemption (e.g., for a dev subscription):
az policy exemption create \
  --name "dev-subscription-exemption" \
  --policy-assignment "/subscriptions/$PROD_SUB/providers/Microsoft.Authorization/policyAssignments/require-https" \
  --scope "/subscriptions/$DEV_SUB" \
  --exemption-category Waiver \
  --description "Dev subscription exempt from HTTPS-only policy" \
  --expires-on "2024-12-31"

# In Terraform:
resource "azurerm_resource_policy_exemption" "dev" {
  name                 = "dev-exemption"
  resource_id          = azurerm_storage_account.dev.id
  policy_assignment_id = data.azurerm_policy_assignment.https_required.id
  exemption_category   = "Waiver"
  expires_on           = "2024-12-31T00:00:00Z"
  description          = "Dev storage account, HTTPS not enforced"
}
```

---

## Defender for DevOps

---

### How to enable Defender for DevOps in Azure DevOps

```
Azure Portal → Defender for Cloud → Environment Settings → + Add environment
→ Azure DevOps → connect organization → select projects

Capabilities enabled:
  - Code scanning (SAST) results surface in Defender
  - IaC scanning: Terraform, ARM, Bicep files scanned for misconfigurations
  - Secret scanning: find credentials in repos
  - Dependency scanning: CVEs in open source packages

# In pipeline, add the Microsoft Security DevOps task:
- task: MicrosoftSecurityDevOps@1
  displayName: 'Microsoft Security DevOps'
  inputs:
    categories: 'IaC, secrets, code'  # what to scan
    # Results appear in Defender for Cloud dashboard
```

---

## Supply Chain Security

---

### ⚠️ How to sign container images and verify at deploy time

```bash
# Sign with Cosign (Sigstore):
# Install: https://docs.sigstore.dev/cosign/installation

# Sign after push to ACR:
IMAGE="myacr.azurecr.io/myapp:v1.2.3"
cosign sign --key cosign.key $IMAGE
# Signs with private key, pushes signature to ACR

# Verify before deploy (in pipeline):
cosign verify \
  --key cosign.pub \
  --certificate-identity "https://github.com/myorg/myrepo" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  $IMAGE

# Azure Policy: enforce signed images only in AKS
# Defender for Containers → image integrity policy
```

---

### How to generate and store SBOM (Software Bill of Materials)

```bash
# Generate SBOM with Syft:
syft myacr.azurecr.io/myapp:v1.2.3 -o spdx-json > sbom.spdx.json

# Attest SBOM to image (stored alongside image in ACR):
cosign attest \
  --predicate sbom.spdx.json \
  --type spdxjson \
  --key cosign.key \
  myacr.azurecr.io/myapp:v1.2.3

# Verify SBOM attestation:
cosign verify-attestation \
  --type spdxjson \
  --key cosign.pub \
  myacr.azurecr.io/myapp:v1.2.3

# In Azure Pipelines:
- script: |
    syft $(imageName):$(imageTag) -o spdx-json > sbom.spdx.json
  displayName: Generate SBOM
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: sbom.spdx.json
    artifact: sbom
```

---

### ⚠️ How to prevent dependency confusion attacks in Azure Artifacts

```
Dependency confusion: attacker publishes public package with same name as
your private internal package. npm/pip prefers higher version → installs attacker's.

PREVENTION in Azure Artifacts:
1. Use upstream sources: Azure Artifacts acts as proxy for public registries
   All packages from one feed (your private + public through upstream)

2. Package namescoping:
   @mycompany/mypackage  ← scoped to org namespace (npm)
   mycompany.internal.pkg ← prefixed name pattern (NuGet)

3. In .npmrc:
   registry=https://myorg.pkgs.visualstudio.com/_packaging/myfeed/npm/registry/
   always-auth=true
   # ALL package lookups go through Azure Artifacts first

4. In pipeline — install only from Azure Artifacts:
- script: npm install --registry $(feedUrl)
  displayName: Install from private feed only
```

---

*Next: `08_networking_howto.md`*
