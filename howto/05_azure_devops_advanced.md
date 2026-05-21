# Azure DevOps Advanced — How-To Reference
> Level: Advanced | Pipeline decorators, security, audit, service hooks

---

## Pipeline Decorators

---

### ⚠️ How pipeline decorators inject steps into ALL pipelines

```json
// vss-extension.json
{
  "contributions": [
    {
      "id": "my-security-decorator",
      "type": "ms.azure-pipelines.pipeline-decorator",
      "targets": [
        "ms.azure-pipelines-agent-job.pre-job-steps"   // inject before all jobs
        // or: "ms.azure-pipelines-agent-job.post-job-steps"  // after all jobs
      ],
      "properties": {
        "template": "decorator.yml"
      }
    }
  ]
}
```

```yaml
# decorator.yml — injected into EVERY pipeline job in the org
steps:
  - script: |
      echo "Running mandatory SAST scan..."
      ./run-sast.sh --project $(Build.Repository.Name)
    displayName: '[MANDATORY] Security scan'
    condition: always()

  - task: CredScan@3      # scan for credential leaks
    displayName: '[MANDATORY] CredScan'
```

**Key facts:**
- Decorators are installed as **VSIX extensions** at the Organization level
- They run in **every pipeline job** — developers cannot opt out
- `pre-job-steps`: before the first user-defined step
- `post-job-steps`: after the last user-defined step (or cleanup after failure)

---

### ⚠️ How to conditionally apply a decorator

```yaml
# In decorator.yml — use expression to skip for certain repos or pools
steps:
  - ${{ if not(startsWith(variables['Build.Repository.Name'], 'test-')) }}:
    - script: ./mandatory-scan.sh
      displayName: '[MANDATORY] SAST (skipped for test repos)'
```

---

## Service Hooks

---

### How to set up a service hook to trigger on pipeline completion

```
Azure DevOps → Project Settings → Service Hooks → + Create subscription

Event: Build completed / Release deployment completed

Filters:
  ○ Pipeline: [specific pipeline name]
  ○ Status: Failed

Action options:
  → Post to a Slack channel (native integration)
  → Send HTTP request (Webhook) to your endpoint
  → Post to Teams channel
  → Create JIRA issue
  → Trigger Azure Service Bus message
```

**Webhook payload (pipeline completion):**

```json
{
  "eventType": "build.complete",
  "resource": {
    "id": 42,
    "buildNumber": "20240115.1",
    "status": "failed",
    "result": "failed",
    "url": "https://dev.azure.com/org/project/_build/results?buildId=42",
    "definition": { "name": "my-pipeline" },
    "repository": { "name": "my-repo" },
    "sourceBranch": "refs/heads/main"
  }
}
```

---

### How to use service hooks to trigger Terraform runs on infra changes

```
Git push to infra repo → Service Hook → Azure Function → terraform plan/apply

# The Azure Function receives the push event:
{
  "eventType": "git.push",
  "resource": {
    "commits": [...],
    "repository": { "name": "terraform-infra" },
    "refUpdates": [{ "name": "refs/heads/main" }]
  }
}

# Function triggers ADO pipeline via REST API:
POST https://dev.azure.com/{org}/{project}/_apis/pipelines/{id}/runs?api-version=7.1
Authorization: Bearer {token}
{ "resources": { "repositories": { "self": { "refName": "refs/heads/main" } } } }
```

---

## Audit Logs & Compliance

---

### How to query Azure DevOps audit logs via API

```bash
# Get audit events for the last 24 hours
START=$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%SZ)
END=$(date -u +%Y-%m-%dT%H:%M:%SZ)

curl -s \
  "https://auditservice.dev.azure.com/{org}/_apis/audit/auditlog?startTime=$START&endTime=$END&api-version=7.1" \
  -H "Authorization: Basic $(echo -n :$PAT | base64)" \
  | jq '.decoratedAuditLogEntries[] | {time:.timestamp, action:.actionId, actor:.actorDisplayName, data:.data}'

# Key audit events to monitor:
# Git.RefUpdatePoliciesBypassed  — someone force-pushed (branch policy bypass)
# Security.ModifyPermission      — permissions changed
# Pipeline.PipelineCreated       — new pipeline added
# Library.VariableGroupModified  — variable group changed
# ServiceEndpoint.EndpointModified — service connection modified
```

---

### How to export audit logs for SIEM integration

```
Azure DevOps → Organization Settings → Policies → Log Audit Events → On

Then configure streaming:
  Organization Settings → Audit → Streams → Add stream
  Destination:
    → Azure Monitor Log Analytics
    → Azure Event Hubs (→ then to Splunk/Sentinel)
    → Azure Blob Storage
```

---

## Permissions Model

---

### ⚠️ How Azure DevOps permissions are layered

```
INHERITANCE CHAIN (bottom overrides top):

Organization level defaults
    ↓
Project level defaults
    ↓
Object level (specific pipeline/repo/build)
    ↓
User-specific overrides

# Explicitly set DENY beats any inherited ALLOW
# "Not set" (grey) = inherit from parent
# "Allow" (green checkmark) = allowed
# "Deny" (red X) = denied — overrides all inheritance
```

---

### ⚠️ How Build Service permissions work

```
"Project Name Build Service (org)" — the identity pipelines run as
    ├── Needs: Read on Repos (to checkout code)
    ├── Needs: Contribute on Repos (for PR status updates)
    ├── Needs: Queue Builds (if pipeline triggers another pipeline)
    └── Needs: Variable Groups (Read) — to read variable groups

# Common error: Pipeline can't post PR status
# Fix: Repos → Security → "Project Build Service" → Contribute to pull requests → Allow

# Common error: Pipeline can't queue another pipeline
# Fix: Pipelines → Security → "Project Build Service" → Queue builds → Allow
```

---

### How to use YAML pipeline permissions

```yaml
# Grant pipeline access to a specific environment (in YAML):
# Cannot be done via YAML — must be done in UI:
# Project Settings → Environments → {env} → Security → + Add pipeline

# Grant pipeline access to a service connection (in UI):
# Project Settings → Service connections → Edit → Security
# → Add pipeline (or "Grant access to all pipelines")

# ⚠️ First time a pipeline tries to use a protected resource, it pauses:
# "This pipeline needs permission to access a resource..."
# Someone must approve in the UI to proceed
```

---

## Environments — Advanced

---

### ⚠️ How environment resources work (Kubernetes namespace)

```yaml
# Register a Kubernetes namespace as an environment resource
# Project Settings → Environments → myenv → + Add resource → Kubernetes

# In pipeline, target a specific namespace within the environment:
- deployment: Deploy
  environment: 'production.myapp-namespace'   # env.namespace
  # This creates a deployment record in the "production" environment
  # scoped to the "myapp-namespace" Kubernetes namespace
  strategy:
    runOnce:
      deploy:
        steps:
          - task: KubernetesManifest@0
            inputs:
              action: deploy
              namespace: myapp-namespace
              manifests: manifests/*.yml
```

---

### How environment checks work with Azure Functions

```
Environment check: "Invoke Azure Function"
  URL: https://myfunc.azurewebsites.net/api/DeploymentGate
  Method: POST
  Body: {"pipelineId":"$(System.DefinitionId)","buildId":"$(Build.BuildId)"}
  
  Azure Function response:
    {"Status": "approved"} → gate passes, deployment proceeds
    {"Status": "rejected", "Reason": "..."} → gate fails, deployment stops
    HTTP 5xx → gate retries (up to configured max)

Use cases:
  - Check ITSM for open change request (ServiceNow)
  - Validate smoke tests in dev passed in last N hours
  - Ensure SLA window (no deploys during peak hours)
  - Cross-team approval via Slack bot
```

---

## YAML Schema & Validation

---

### How to validate YAML pipeline syntax locally

```bash
# Install Azure Pipelines YAML extension for VS Code:
# Extension: ms-azure-devops.azure-pipelines

# Or validate via REST API (requires repo is in Azure DevOps):
curl -s \
  "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelineConfigurationParameters?api-version=7.1" \
  -H "Authorization: Basic $B64_PAT" \
  -H "Content-Type: application/json" \
  -d '{"yamlOverride": "<your yaml content>"}'

# Or use the ADO YAML pipeline validation endpoint:
POST https://dev.azure.com/{org}/{project}/_apis/pipelines?api-version=7.1
# Submit pipeline creation with yamlOverride — errors returned if invalid

# VSCode schema for autocomplete:
# Add to .vscode/settings.json:
{
  "yaml.schemas": {
    "https://raw.githubusercontent.com/microsoft/azure-pipelines-vscode/main/service-schema.json": [
      "azure-pipelines.yml",
      "**/pipelines/**/*.yml"
    ]
  }
}
```

---

## Release Gates (Classic → YAML Equivalent)

---

### ⚠️ How classic release gates map to YAML environment checks

| Classic Release Gate | YAML Environment Check Equivalent |
|---|---|
| Query Azure Monitor Alerts | Invoke Azure Function (query monitor API) |
| Invoke Azure Function | Invoke Azure Function |
| Invoke REST API | Invoke Azure Function (wraps REST call) |
| Query Work Items | Query Work Items check (native) |
| Security compliance assessment | Evaluate artifact policy |
| Manual intervention | Manual approval |

```yaml
# The closest YAML equivalent to classic "Query Azure Monitor":
# → Use Invoke Azure Function check on the environment
# → Azure Function queries Monitor API and returns approved/rejected
# → More flexible than classic gates

# Key insight: classic release gates poll repeatedly until pass/timeout
# YAML environment checks: evaluated once per deployment attempt
```

---

## Pipeline As Code Best Practices

---

### ⚠️ How to version your pipeline templates

```yaml
# In consumer pipelines — pin template to a specific ref:
resources:
  repositories:
    - repository: templates
      type: git
      name: Platform/pipeline-templates
      ref: refs/tags/v1.5.2    # ← pinned to tag, not branch

# ⚠️ BAD: ref: refs/heads/main
# If template team introduces a breaking change, all consumer pipelines break
# immediately on next run — no notice, no review

# GOOD: Tag your template releases
# Template team: git tag v1.5.2 && git push origin v1.5.2
# Consumers: update ref when they're ready to consume the new version
```

---

### How to use pipeline badges in README

```markdown
# In your README.md:
[![Build Status](https://dev.azure.com/{org}/{project}/_apis/build/status/{pipeline-name}?branchName=main)](https://dev.azure.com/{org}/{project}/_build/latest?definitionId={id}&branchName=main)

# Get the badge URL from:
# Pipeline → ... → Status Badge → copy markdown
```

---

### How `trigger: none` combined with `pipeline` trigger works

```yaml
# This pipeline only triggers when "my-build-pipeline" completes:
trigger: none   # don't trigger on code push

resources:
  pipelines:
    - pipeline: upstream
      source: 'my-build-pipeline'
      trigger:
        branches:
          include: [main]
        stages: [Build]     # only trigger after Build stage completes

# ⚠️ Pipeline triggers require the pipelines to be in the same project
# OR use service connections for cross-project triggers
```

---

*Next: `06_kubernetes_aks_howto.md`*
