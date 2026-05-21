# PowerShell & Azure CLI — DevOps Automation
### Your Mentor Says: *"Scripts are automation. Automation is scale. The CLI is your fastest path from idea to infrastructure."*

---

## PowerShell vs Azure CLI (Az Shell) — When to Use Which

| Aspect | PowerShell (Az Module) | Azure CLI (`az` commands) |
|---|---|---|
| Shell | PowerShell (Windows/Linux/Mac) | Bash, PowerShell, cmd |
| Output | .NET objects (pipe-friendly) | JSON/text (jq-friendly) |
| Best for | Complex logic, loops, existing PS skills | Quick operations, scripts, CI/CD |
| Cross-platform | Yes (PowerShell Core) | Yes |
| Learning curve | Higher | Lower |
| Azure Pipelines task | `AzurePowerShell@5` | `AzureCLI@2` |

---

## PowerShell Fundamentals for DevOps

---

### Q1. How do you authenticate to Azure in PowerShell?

**Answer:**

```powershell
# Interactive login (dev machine)
Connect-AzAccount

# Service Principal (CI/CD pipeline)
$cred = New-Object System.Management.Automation.PSCredential(
    $env:ARM_CLIENT_ID,
    (ConvertTo-SecureString $env:ARM_CLIENT_SECRET -AsPlainText -Force)
)
Connect-AzAccount `
    -ServicePrincipal `
    -Credential $cred `
    -Tenant $env:ARM_TENANT_ID

# Managed Identity (on Azure VM or App Service — no credentials needed!)
Connect-AzAccount -Identity

# Set subscription context
Set-AzContext -SubscriptionId "your-subscription-id"

# In Azure Pipelines, the AzurePowerShell task handles auth automatically:
# task: AzurePowerShell@5
#   inputs:
#     azureSubscription: 'Azure-SC'
#     ScriptType: InlineScript
#     Inline: |
#       Get-AzResourceGroup  # already authenticated
```

---

### Q2. Write a PowerShell script to deploy an ARM template with parameter validation.

**Answer:**

```powershell
# deploy-arm.ps1
param(
    [Parameter(Mandatory)]
    [string]$ResourceGroupName,
    
    [Parameter(Mandatory)]
    [string]$TemplateFile,
    
    [Parameter(Mandatory)]
    [string]$ParametersFile,
    
    [ValidateSet('dev','staging','prod')]
    [string]$Environment = 'dev',
    
    [switch]$WhatIf
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

# Validate files exist
foreach ($file in @($TemplateFile, $ParametersFile)) {
    if (-not (Test-Path $file)) {
        throw "File not found: $file"
    }
}

# Validate resource group exists
$rg = Get-AzResourceGroup -Name $ResourceGroupName -ErrorAction SilentlyContinue
if (-not $rg) {
    throw "Resource group '$ResourceGroupName' does not exist."
}

Write-Host "Deploying to: $ResourceGroupName (environment: $Environment)" -ForegroundColor Cyan

$deploymentParams = @{
    ResourceGroupName = $ResourceGroupName
    TemplateFile      = $TemplateFile
    TemplateParameterFile = $ParametersFile
    Name              = "deploy-$(Get-Date -Format 'yyyyMMddHHmmss')"
    Verbose           = $true
}

if ($WhatIf) {
    # Validate only — don't deploy
    $result = Test-AzResourceGroupDeployment @deploymentParams
    if ($result) {
        Write-Warning "Validation errors:"
        $result | ForEach-Object { Write-Warning $_.Message }
        exit 1
    }
    Write-Host "Validation passed. No deployment made (-WhatIf)." -ForegroundColor Green
} else {
    $deployment = New-AzResourceGroupDeployment @deploymentParams
    
    if ($deployment.ProvisioningState -eq 'Succeeded') {
        Write-Host "Deployment succeeded!" -ForegroundColor Green
        # Return outputs
        $deployment.Outputs.GetEnumerator() | ForEach-Object {
            Write-Host "$($_.Key) = $($_.Value.Value)"
        }
    } else {
        throw "Deployment failed with state: $($deployment.ProvisioningState)"
    }
}
```

---

### Q3. How do you use PowerShell to query and filter Azure resources efficiently?

**Answer:**

```powershell
# Get all VMs in a subscription with specific tags
$vms = Get-AzVM | Where-Object { 
    $_.Tags.ContainsKey('Environment') -and 
    $_.Tags['Environment'] -eq 'Production' 
}

# Get resource usage (CPU, memory) across all VMs in a resource group
$vms = Get-AzVM -ResourceGroupName "rg-prod" -Status
$vms | Select-Object Name, 
    @{N='PowerState'; E={$_.Statuses[1].DisplayStatus}},
    @{N='Location'; E={$_.Location}} |
    Format-Table -AutoSize

# Find all storage accounts without HTTPS-only enforcement
Get-AzStorageAccount | 
    Where-Object { $_.EnableHttpsTrafficOnly -eq $false } |
    Select-Object StorageAccountName, ResourceGroupName |
    Format-Table

# Get all App Services and their outbound IPs (useful for firewall rules)
Get-AzWebApp | ForEach-Object {
    [PSCustomObject]@{
        Name         = $_.Name
        ResourceGroup = $_.ResourceGroup
        OutboundIPs  = $_.OutboundIpAddresses
        State        = $_.State
    }
} | Format-Table

# Export to CSV for reporting
Get-AzResource | 
    Select-Object Name, ResourceType, ResourceGroupName, Location,
        @{N='Environment'; E={$_.Tags['Environment'] ?? 'untagged'}} |
    Export-Csv -Path "azure-inventory.csv" -NoTypeInformation
```

---

### Q4. Write a PowerShell function to rotate a Key Vault secret and update App Service.

**Answer:**

```powershell
function Invoke-SecretRotation {
    <#
    .SYNOPSIS
        Rotates a Key Vault secret and restarts affected App Services.
    #>
    param(
        [Parameter(Mandatory)] [string]$KeyVaultName,
        [Parameter(Mandatory)] [string]$SecretName,
        [Parameter(Mandatory)] [string]$NewValue,
        [string[]]$AppServicesToRestart = @()
    )
    
    $ErrorActionPreference = 'Stop'
    
    # 1. Get current secret version for rollback reference
    $currentSecret = Get-AzKeyVaultSecret -VaultName $KeyVaultName -Name $SecretName
    Write-Host "Current version: $($currentSecret.Version)"
    
    # 2. Set new version
    $secureValue = ConvertTo-SecureString $NewValue -AsPlainText -Force
    $newSecret = Set-AzKeyVaultSecret `
        -VaultName $KeyVaultName `
        -Name $SecretName `
        -SecretValue $secureValue
    
    Write-Host "New version: $($newSecret.Version)" -ForegroundColor Green
    
    # 3. Restart App Services to pick up new secret
    foreach ($appName in $AppServicesToRestart) {
        try {
            $app = Get-AzWebApp -Name $appName
            Write-Host "Restarting $appName in $($app.ResourceGroup)..."
            Restart-AzWebApp -Name $appName -ResourceGroupName $app.ResourceGroup
            Write-Host "Restarted $appName" -ForegroundColor Green
        }
        catch {
            Write-Warning "Failed to restart $appName : $_"
        }
    }
    
    # 4. Verify connectivity (app-specific health check)
    Start-Sleep -Seconds 10
    foreach ($appName in $AppServicesToRestart) {
        $app = Get-AzWebApp -Name $appName
        $healthUrl = "https://$($app.DefaultHostName)/health"
        
        try {
            $response = Invoke-WebRequest -Uri $healthUrl -TimeoutSec 15 -UseBasicParsing
            if ($response.StatusCode -eq 200) {
                Write-Host "$appName health check: PASS" -ForegroundColor Green
            }
        }
        catch {
            Write-Warning "$appName health check FAILED after secret rotation: $_"
        }
    }
    
    return @{
        PreviousVersion = $currentSecret.Version
        NewVersion      = $newSecret.Version
        RotatedAt       = (Get-Date).ToString('o')
    }
}

# Usage:
$result = Invoke-SecretRotation `
    -KeyVaultName "kv-myapp-prod" `
    -SecretName "DatabasePassword" `
    -NewValue $newDbPassword `
    -AppServicesToRestart @("app-api-prod", "app-worker-prod")
```

---

## Azure CLI (az shell)

---

### Q5. What are the most important `az` commands for a DevOps engineer?

**Answer:**

```bash
# ─── Account / Context ───────────────────────────────────────────
az login                                          # interactive
az login --service-principal -u $APP_ID -p $SECRET --tenant $TENANT
az account list --output table
az account set --subscription "My Subscription"
az account show --query "{Sub:id, Tenant:tenantId}" -o table

# ─── Resource Groups ─────────────────────────────────────────────
az group create --name rg-myapp-prod --location eastus
az group list --query "[?tags.Environment=='Production']" -o table
az group delete --name rg-old --yes --no-wait

# ─── App Service ─────────────────────────────────────────────────
az webapp list --resource-group rg-prod --output table
az webapp restart --name myapp --resource-group rg-prod
az webapp log tail --name myapp --resource-group rg-prod
az webapp config appsettings set \
    --name myapp --resource-group rg-prod \
    --settings KEY=VALUE ANOTHER_KEY=VALUE2
az webapp deployment slot swap \
    --name myapp --resource-group rg-prod \
    --slot staging --target-slot production

# ─── AKS ─────────────────────────────────────────────────────────
az aks get-credentials --name aks-prod --resource-group rg-prod
az aks upgrade --name aks-prod --resource-group rg-prod --kubernetes-version 1.29.0
az aks scale --name aks-prod --resource-group rg-prod \
    --node-count 5 --nodepool-name agentpool
az aks nodepool add --cluster-name aks-prod --resource-group rg-prod \
    --name gpupool --node-vm-size Standard_NC6 --node-count 2

# ─── Container Registry ──────────────────────────────────────────
az acr login --name myacr
az acr repository list --name myacr --output table
az acr repository show-tags --name myacr --repository myapp --output table
az acr task run --name build-task --registry myacr

# ─── Key Vault ───────────────────────────────────────────────────
az keyvault secret set --vault-name kv-prod --name DBPassword --value "secret"
az keyvault secret show --vault-name kv-prod --name DBPassword --query value -o tsv
az keyvault secret list --vault-name kv-prod --output table

# ─── Networking ──────────────────────────────────────────────────
az network vnet list --output table
az network nsg rule list --nsg-name nsg-app --resource-group rg-prod --output table
az network public-ip list --output table --query "[].{Name:name,IP:ipAddress}"
```

---

### Q6. How do you use JMESPath queries with Azure CLI to extract specific data?

**Answer:**

JMESPath is the query language for `--query` in Azure CLI.

```bash
# Get just VM names
az vm list --query "[].name" -o tsv

# Get name and location in a table
az vm list --query "[].{Name:name, Location:location, Size:hardwareProfile.vmSize}" -o table

# Filter: only running VMs
az vm list --show-details \
    --query "[?powerState=='VM running'].{Name:name, RG:resourceGroup}" \
    -o table

# Get a specific App Service's outbound IPs
az webapp show \
    --name myapp \
    --resource-group rg-prod \
    --query "outboundIpAddresses" \
    -o tsv | tr ',' '\n'

# Get all secrets expiring in the next 30 days
az keyvault secret list \
    --vault-name kv-prod \
    --query "[?attributes.expires != null && attributes.expires < '$(date -d '+30 days' -u +%Y-%m-%dT%H:%M:%SZ)'].{Name:name, Expires:attributes.expires}" \
    -o table

# Sum total storage used across all storage accounts
az storage account list \
    --query "length([?kind=='StorageV2'])" \
    -o tsv
```

---

### Q7. Write a Bash script using Azure CLI to implement a complete deployment with validation.

**Answer:**

```bash
#!/bin/bash
# deploy-appservice.sh
set -euo pipefail

# ─── Configuration ────────────────────────────────────────────────
RESOURCE_GROUP="rg-myapp-prod"
APP_NAME="myapp-api-prod"
ACR_NAME="myacr"
IMAGE_NAME="myapp-api"
IMAGE_TAG="${1:-latest}"
SLOT_NAME="staging"

# ─── Functions ────────────────────────────────────────────────────
log() { echo "[$(date '+%H:%M:%S')] $*"; }
error() { echo "[ERROR] $*" >&2; exit 1; }

health_check() {
    local url="$1"
    local max_attempts=12
    local wait_seconds=10
    
    log "Health check: $url"
    for i in $(seq 1 $max_attempts); do
        status=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$url" || echo "000")
        if [ "$status" = "200" ]; then
            log "Health check passed (attempt $i)"
            return 0
        fi
        log "Attempt $i/$max_attempts: HTTP $status — retrying in ${wait_seconds}s..."
        sleep $wait_seconds
    done
    return 1
}

# ─── Main Deployment ──────────────────────────────────────────────
log "Starting deployment of $IMAGE_NAME:$IMAGE_TAG"

# Verify image exists in ACR
log "Verifying image in ACR..."
az acr repository show-tags \
    --name "$ACR_NAME" \
    --repository "$IMAGE_NAME" \
    --query "contains(@, '$IMAGE_TAG')" \
    --output tsv | grep -q "true" || error "Image tag '$IMAGE_TAG' not found in ACR"

log "Image verified: $ACR_NAME.azurecr.io/$IMAGE_NAME:$IMAGE_TAG"

# Deploy to staging slot
log "Deploying to staging slot..."
az webapp config container set \
    --name "$APP_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --slot "$SLOT_NAME" \
    --docker-custom-image-name "$ACR_NAME.azurecr.io/$IMAGE_NAME:$IMAGE_TAG" \
    --output none

# Restart staging slot
log "Restarting staging slot..."
az webapp restart \
    --name "$APP_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --slot "$SLOT_NAME"

# Wait and health check staging
sleep 15
STAGING_URL="https://${APP_NAME}-${SLOT_NAME}.azurewebsites.net/health"
if ! health_check "$STAGING_URL"; then
    error "Staging health check failed. Aborting deployment."
fi

# Swap slots
log "Swapping staging → production..."
az webapp deployment slot swap \
    --name "$APP_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --slot "$SLOT_NAME" \
    --target-slot production

# Verify production
PROD_URL="https://${APP_NAME}.azurewebsites.net/health"
if ! health_check "$PROD_URL"; then
    log "Production health check failed. Initiating rollback..."
    az webapp deployment slot swap \
        --name "$APP_NAME" \
        --resource-group "$RESOURCE_GROUP" \
        --slot "$SLOT_NAME" \
        --target-slot production
    error "Deployment rolled back due to failed health check."
fi

log "Deployment complete. Production is healthy."
log "Image: $ACR_NAME.azurecr.io/$IMAGE_NAME:$IMAGE_TAG"
```

---

### Q8. How do you use Azure CLI to diagnose a failing App Service?

**Answer:**

```bash
# Quick triage checklist
APP="myapp-api-prod"
RG="rg-prod"

# 1. Check app state
az webapp show --name $APP --resource-group $RG \
    --query "{State:state, AvailabilityState:availabilityState, Enabled:enabled}" \
    -o table

# 2. Check recent activity log (what changed recently?)
az monitor activity-log list \
    --resource-group $RG \
    --start-time "2024-01-15T00:00:00Z" \
    --query "[?contains(resourceId, '$APP')].{Time:eventTimestamp, Op:operationName.localizedValue, Status:status.value, Caller:caller}" \
    -o table

# 3. Stream live logs
az webapp log tail --name $APP --resource-group $RG

# 4. Download logs
az webapp log download --name $APP --resource-group $RG --log-file app_logs.zip

# 5. Check app settings (look for missing config)
az webapp config appsettings list --name $APP --resource-group $RG -o table

# 6. Check connection strings
az webapp config connection-string list --name $APP --resource-group $RG -o table

# 7. Check outbound connectivity (is VNet integration working?)
az webapp vnet-integration list --name $APP --resource-group $RG -o table

# 8. Run Kudu console command (check if process is running)
az webapp ssh --name $APP --resource-group $RG
# Then: ps aux | grep dotnet

# 9. Check deployment history
az webapp deployment list --name $APP --resource-group $RG \
    --query "[].{Time:lastSuccessEndTime, Status:status, Deployer:deployer}" \
    -o table
```

---

### Q9. Useful PowerShell one-liners for Azure DevOps automation

**Answer:**

```powershell
# ─── Find all pipelines that haven't run in 30+ days ─────────────
$org = "https://dev.azure.com/yourorg"
$project = "MyProject"
$token = $env:AZURE_DEVOPS_PAT
$headers = @{ Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$token")) }

$pipelines = Invoke-RestMethod "$org/$project/_apis/pipelines?api-version=7.1" -Headers $headers
$cutoff = (Get-Date).AddDays(-30)

$pipelines.value | ForEach-Object {
    $runs = Invoke-RestMethod "$org/$project/_apis/pipelines/$($_.id)/runs?api-version=7.1" -Headers $headers
    $lastRun = $runs.value | Sort-Object finishedDate -Descending | Select-Object -First 1
    if (-not $lastRun -or [DateTime]$lastRun.finishedDate -lt $cutoff) {
        [PSCustomObject]@{
            PipelineName = $_.name
            LastRun = $lastRun?.finishedDate ?? "Never"
        }
    }
} | Format-Table

# ─── Get all App Service outbound IPs for firewall rules ─────────
Get-AzWebApp | Select-Object Name, ResourceGroup,
    @{N='OutboundIPs'; E={$_.OutboundIpAddresses -split ','}} |
    ForEach-Object {
        $app = $_
        $app.OutboundIPs | ForEach-Object {
            "$($app.Name): $_"
        }
    }

# ─── Find storage accounts with public blob access ───────────────
Get-AzStorageAccount | Where-Object {
    $_.AllowBlobPublicAccess -eq $true
} | Select-Object StorageAccountName, ResourceGroupName, Location |
    Export-Csv "public-storage-accounts.csv" -NoTypeInformation

# ─── Tag all untagged resources in a resource group ──────────────
$rg = "rg-prod"
Get-AzResource -ResourceGroupName $rg | 
    Where-Object { $_.Tags.Count -eq 0 } |
    ForEach-Object {
        Set-AzResource -ResourceId $_.ResourceId -Tag @{
            ManagedBy   = "Terraform"
            Environment = "Production"
            TaggedBy    = "AutoScript"
        } -Force
        Write-Host "Tagged: $($_.Name)"
    }
```

---

*Next: `07_python_scripting.md` — Python for DevOps automation*
