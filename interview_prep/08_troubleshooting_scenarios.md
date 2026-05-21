# Troubleshooting Scenarios — Real-World Failures & Fixes
### Your Mentor Says: *"In interviews, troubleshooting questions reveal how you think under pressure. Show your process, not just the answer."*

---

## The Troubleshooting Framework

When asked a troubleshooting question, always structure your answer:

```
1. OBSERVE    — What exactly is failing? Error message? Logs?
2. NARROW     — When did it start? What changed recently?
3. HYPOTHESIZE — What are the top 3 causes?
4. TEST       — Check each hypothesis with minimal blast radius
5. FIX        — Apply the fix
6. VERIFY     — Confirm the fix worked end-to-end
7. PREVENT    — What alarm/check would have caught this earlier?
```

---

## Pipeline Failures

---

### Scenario 1: Pipeline fails with "No hosted parallelism has been purchased or granted"

```
Error: No hosted parallelism has been purchased or granted.
To request a free parallelism grant, please fill out the
following form https://aka.ms/azpipelines-parallelism-request
```

**Root Cause:** New Azure DevOps organizations no longer get free Microsoft-hosted parallelism by default.

**Fixes:**

```
Option A: Request free tier
  → Fill form at https://aka.ms/azpipelines-parallelism-request
  → Takes 2-3 business days

Option B: Use self-hosted agents
  pool:
    name: 'Default'    ← use self-hosted pool instead of vmImage

Option C: Purchase parallel jobs
  → Organization Settings → Pipelines → Parallel jobs → Buy
```

---

### Scenario 2: Build succeeds but artifacts are empty

**Error:** Pipeline shows green, but the publish artifact step created 0 files.

**Diagnosis:**

```yaml
# WRONG: script output goes to a temp location, not the artifact path
- script: dotnet publish -o ./output
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: ./publish    # ← path doesn't match publish output!
    artifact: app

# CORRECT: Paths must align
- script: dotnet publish -o $(Build.ArtifactStagingDirectory)/app
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: $(Build.ArtifactStagingDirectory)/app
    artifact: app
```

**Key predefined variables:**

| Variable | Value Example | Use For |
|---|---|---|
| `Build.SourcesDirectory` | `/home/agent/work/1/s` | Source code |
| `Build.ArtifactStagingDirectory` | `/home/agent/work/1/a` | Output artifacts |
| `Build.BinariesDirectory` | `/home/agent/work/1/b` | Binary output |
| `Pipeline.Workspace` | `/home/agent/work/1` | Workspace root |

---

### Scenario 3: Deployment stage skipped with no clear reason

**Symptom:** Stage shows "Skipped" in the pipeline view. No error message.

**Diagnosis:**

```yaml
# Check the condition on the stage
- stage: Deploy_Prod
  dependsOn: Deploy_Staging
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
```

**Root cause options:**
1. `Deploy_Staging` didn't succeed → `succeeded()` is false
2. Build was triggered from a feature branch, not `main` → branch condition false
3. Stage was manually canceled → `succeeded()` returns false

**Debug:** Add a diagnostic step to print conditions:

```yaml
- script: |
    echo "Build.SourceBranch: $(Build.SourceBranch)"
    echo "Previous stage result: $(stageDependencies.Deploy_Staging.result)"
  displayName: Diagnose conditions
  condition: always()
```

---

### Scenario 4: "Insufficient permissions" on Service Connection

```
ERROR: The user 'Build Service (orgname)' does not have permission
to access this resource.
```

**Checklist:**

```
1. Service Connection exists?
   → Project Settings → Service Connections → verify name matches pipeline

2. Service Connection authorized for this pipeline?
   → Edit Service Connection → Security → Ensure "Grant access to all pipelines"
   OR specific pipeline is listed

3. Service Principal has correct RBAC on Azure?
   → Azure Portal → Subscription/RG → IAM → Check SPN role
   → Need: Contributor (or specific role like "AcrPush" for ACR)

4. Service Principal not expired?
   → Azure Portal → App Registrations → find SPN → Certificates & Secrets
   → Check expiry date

5. In a Terraform pipeline, check env vars:
   ARM_CLIENT_ID, ARM_CLIENT_SECRET, ARM_TENANT_ID, ARM_SUBSCRIPTION_ID
```

**Fix for AcrPush permission:**

```bash
# Get the service principal's object ID
SP_APP_ID=$(az ad sp list --display-name "MyPipelineSP" --query "[0].appId" -o tsv)

# Assign AcrPush role to the specific registry
az role assignment create \
    --assignee $SP_APP_ID \
    --role "AcrPush" \
    --scope "/subscriptions/$SUB_ID/resourceGroups/rg-prod/providers/Microsoft.ContainerRegistry/registries/myacr"
```

---

### Scenario 5: Pipeline runs slower than expected — diagnosis and fix

**Symptom:** Build pipeline takes 18 minutes. Yesterday it took 6 minutes.

**Diagnosis steps:**

```
1. Open pipeline run → Click "..." next to each job → "View raw logs"
   Look for the slowest step.

2. Check agent queue time:
   "Waiting for an available agent: X minutes"
   → All agents busy? → Scale pool

3. Check npm/pip/nuget install:
   "npm ci: 8 minutes"
   → Cache not hitting? Check cache key

4. Check test execution:
   "dotnet test: 11 minutes"
   → Tests increased? Add --parallel flag
   → Integration tests included? Separate them to a different job

5. Check Docker build:
   → Not using BuildKit? → Add DOCKER_BUILDKIT=1
   → Base image not cached? → Use --cache-from
```

**Quick wins:**

```yaml
# 1. Enable cache for dependencies
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    path: $(npm_config_cache)

# 2. Parallel test execution
- script: dotnet test --parallel

# 3. Docker BuildKit with layer cache
- task: Docker@2
  inputs:
    command: build
    arguments: >
      --build-arg BUILDKIT_INLINE_CACHE=1
      --cache-from $(containerRegistry)/$(imageName):cache
  env:
    DOCKER_BUILDKIT: '1'

# 4. Skip unmodified paths
trigger:
  paths:
    include:
      - src/**         # only trigger on source changes
    exclude:
      - docs/**
      - '*.md'
```

---

## Agent Failures

---

### Scenario 6: Self-hosted agent is online but jobs fail immediately

```
Error: Job preparation failed: The directory /opt/azure-agent/_work 
does not exist. Make sure the agent is configured and the directory exists.
```

**Fix:**

```bash
# Workspace directory was deleted or not created
mkdir -p /opt/azure-agent/_work
chown -R azuredevops:azuredevops /opt/azure-agent/_work

# Or reconfigure the agent
cd /opt/azure-agent
./config.sh remove
./config.sh --url https://dev.azure.com/yourorg --auth pat --token <PAT> ...
sudo ./svc.sh install && sudo ./svc.sh start
```

---

### Scenario 7: Docker build fails on self-hosted agent

```
ERROR: Got permission denied while trying to connect to the Docker daemon socket
at unix:///var/run/docker.sock
```

**Fix:**

```bash
# Add the agent service account to the docker group
sudo usermod -aG docker azuredevops

# Restart the agent service
sudo systemctl restart vsts.agent.*.service

# Verify
sudo -u azuredevops docker info
```

---

## Terraform Failures

---

### Scenario 8: `terraform apply` fails with state lock error

```
Error: Error locking state: Error acquiring the state lock
Lock Info:
  ID:        abc123
  Operation: OperationTypeApply
  Who:       user@machine
  Created:   2024-01-15 10:30:00
```

**Root Cause:** Previous `terraform apply` was interrupted (agent crashed, pipeline canceled) without releasing the lock.

**Fix:**

```bash
# Option 1: Force-unlock (only if you're SURE no other apply is running)
terraform force-unlock abc123

# Option 2: Azure CLI — break the blob lease directly
az storage blob lease break \
    --account-name stterraformstate001 \
    --container-name tfstate \
    --blob-name prod/main.tfstate

# Option 3: If using Azure DevOps pipeline — wait for the locked pipeline to finish
# or cancel it first, then re-run
```

**Prevention:** Always use `-out=tfplan` and never cancel a running apply.

---

### Scenario 9: Terraform plan shows unexpected resource replacement

```
# module.aks.azurerm_kubernetes_cluster.main must be replaced
-/+ resource "azurerm_kubernetes_cluster" "main" {
      ~ name = "aks-prod" # forces replacement
```

**Root Cause:** An immutable field was changed (e.g., cluster name, VNet, location).

**Diagnosis:**

```bash
# See exactly which attribute caused the replacement
terraform plan -detailed-exitcode 2>&1 | grep "forces replacement"

# Check what changed in git
git diff HEAD~1 -- environments/prod/main.tf
```

**Recovery options:**

```bash
# Option A: Revert the change (if accidental)
git revert <commit>

# Option B: Import the existing resource under the new config (if intentional rename)
terraform state mv azurerm_kubernetes_cluster.old_name azurerm_kubernetes_cluster.new_name

# Option C: Use lifecycle ignore_changes (if a non-critical attribute)
resource "azurerm_kubernetes_cluster" "main" {
  lifecycle {
    ignore_changes = [tags]
  }
}

# Option D: Accept the replacement (if planned) — add prevent_destroy = false
# WARN: For AKS this means downtime. Plan the maintenance window.
```

---

### Scenario 10: Terraform fails with "provider plugin crash"

```
panic: runtime error: invalid memory address or nil pointer dereference
```

**Fixes:**

```bash
# 1. Update the provider to the latest patch version
# In versions.tf:
azurerm = {
  source  = "hashicorp/azurerm"
  version = "~> 3.85"   # was 3.80
}

# 2. Re-initialize to download new provider
terraform init -upgrade

# 3. If the issue is in a specific resource, check GitHub issues:
# https://github.com/hashicorp/terraform-provider-azurerm/issues
# Search for the resource type + "nil pointer"

# 4. Enable verbose provider logging for more detail
TF_LOG=DEBUG TF_LOG_PATH=./tf.log terraform apply
```

---

## AKS & Container Failures

---

### Scenario 11: Pods in `CrashLoopBackOff` after deployment

**Diagnosis flow:**

```bash
# 1. Check pod status
kubectl get pods -n myapp

# 2. Describe the failing pod
kubectl describe pod myapp-abc123 -n myapp
# Look for: Events section — "Back-off restarting failed container"
# Look for: Last State: OOMKilled? → memory limit too low
#           Exit Code: 1 → application error
#           Exit Code: 137 → OOMKilled

# 3. Get last log output (before crash)
kubectl logs myapp-abc123 -n myapp --previous

# 4. Check resource limits
kubectl get pod myapp-abc123 -n myapp -o jsonpath='{.spec.containers[0].resources}'

# 5. Exec into a running pod (if any are up)
kubectl exec -it myapp-abc123 -n myapp -- /bin/sh
```

**Common causes and fixes:**

| Exit Code | Meaning | Fix |
|---|---|---|
| 1 | Application crash | Check logs for startup error |
| 137 | OOM killed | Increase memory limits |
| 139 | Segfault | Native code bug / wrong architecture |
| 143 | SIGTERM not handled | Add graceful shutdown handler |

---

### Scenario 12: Kubernetes deployment stuck in `Pending` state

```bash
kubectl get pods
# NAME         READY   STATUS    RESTARTS   AGE
# myapp-xyz    0/1     Pending   0          5m
```

**Diagnosis:**

```bash
kubectl describe pod myapp-xyz
# Events section will show:
# "0/3 nodes are available: 3 Insufficient cpu"
# OR: "0/3 nodes are available: 3 node(s) had taint, 3 didn't tolerate"
# OR: "no nodes match pod's node selector"
```

**Fixes:**

```bash
# Insufficient resources → scale node pool
az aks nodepool scale \
    --cluster-name aks-prod \
    --resource-group rg-prod \
    --name agentpool \
    --node-count 5

# Taint issue → add toleration to pod spec
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"

# Node selector issue → check if label exists
kubectl get nodes --show-labels | grep special
```

---

## Networking Failures

---

### Scenario 13: App Service can't reach SQL Server (private endpoint)

```
SqlException: A connection attempt failed because the connected party
did not properly respond after a period of time
```

**Diagnosis checklist:**

```bash
# 1. Is VNet integration enabled on the App Service?
az webapp vnet-integration list --name myapp --resource-group rg-prod

# 2. Is the route-all-traffic setting correct?
az webapp config appsettings list --name myapp --resource-group rg-prod \
    --query "[?name=='WEBSITE_VNET_ROUTE_ALL']"
# Should be "1"

# 3. Does NSG allow traffic from App Service subnet to SQL subnet?
az network nsg rule list \
    --nsg-name nsg-data \
    --resource-group rg-prod \
    --output table

# 4. Is private DNS zone configured?
az network private-dns zone list --output table
# Should see: privatelink.database.windows.net

# 5. Is the DNS zone linked to the VNet?
az network private-dns link vnet list \
    --resource-group rg-prod \
    --zone-name "privatelink.database.windows.net" \
    --output table

# 6. Does the private endpoint have the right IP?
az network private-endpoint show \
    --name pe-sql-prod \
    --resource-group rg-prod \
    --query "customDnsConfigs"

# 7. Test from the App Service (Kudu console or SSH)
# In Kudu: Tools → Debug Console
nslookup myserver.database.windows.net
# Should resolve to private IP (10.x.x.x), NOT public IP
```

---

### Scenario 14: AKS can't pull images from ACR

```
Failed to pull image "myacr.azurecr.io/myapp:latest":
rpc error: code = Unknown desc = failed to pull and unpack image:
unauthorized: authentication required
```

**Fix:**

```bash
# Option A: Attach ACR to AKS (recommended)
az aks update \
    --name aks-prod \
    --resource-group rg-prod \
    --attach-acr myacr

# This grants AcrPull role to AKS managed identity

# Option B: Create imagePullSecret manually
kubectl create secret docker-registry acr-secret \
    --docker-server=myacr.azurecr.io \
    --docker-username=myacr \
    --docker-password=$(az acr credential show --name myacr --query passwords[0].value -o tsv) \
    --namespace myapp

# Reference in deployment:
spec:
  imagePullSecrets:
  - name: acr-secret
  containers:
  - name: myapp
    image: myacr.azurecr.io/myapp:latest
```

---

## Quick Reference: Common Error → Fix Table

| Error Message | Likely Cause | First Action |
|---|---|---|
| `No hosted parallelism` | No parallel jobs granted | Request free tier or use self-hosted |
| `Exit code 1` in script | Script returned error | Add `set -e && ...` and read the output above |
| `state lock error` | Interrupted apply | `terraform force-unlock <ID>` |
| `CrashLoopBackOff` | App crash on startup | `kubectl logs pod-name --previous` |
| `ImagePullBackOff` | Can't pull container | Check ACR auth and image tag exists |
| `Pending` pod | No resources or taint | `kubectl describe pod` → Events |
| `Unauthorized` service connection | SPN expired or wrong permissions | Check SPN in Azure AD and RBAC role |
| `NXDOMAIN` for private endpoint | Missing private DNS zone | Add private DNS zone and VNet link |
| Artifact not found in release | Pipeline artifact name mismatch | Match `artifact:` in publish and download steps |
| Slow builds | No cache | Add Cache@2 task for dependencies |

---

*Next: `09_networking_infra.md` — Azure networking and infrastructure deep dive*
