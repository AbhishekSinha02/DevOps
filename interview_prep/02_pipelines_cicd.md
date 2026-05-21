# CI/CD Pipelines — End-to-End Setup & Deep Dive
### Your Mentor Says: *"A pipeline is a living contract between your team and your codebase. Build it right the first time."*

---

## Pipeline Anatomy

```
┌─────────────────────────────────────────────────────────────────────┐
│                        YAML PIPELINE                                │
│                                                                     │
│  trigger / pr / schedules                                           │
│       │                                                             │
│  variables / variable groups                                        │
│       │                                                             │
│  ┌────▼────┐    ┌────────────┐    ┌────────────┐    ┌───────────┐  │
│  │ Stage 1 │───►│  Stage 2   │───►│  Stage 3   │───►│  Stage 4  │  │
│  │  Build  │    │ Test / QA  │    │ Deploy Dev │    │Deploy Prod│  │
│  └─────────┘    └────────────┘    └────────────┘    └───────────┘  │
│       │                                  │                │         │
│   ┌───▼───┐                         ┌────▼────┐     ┌────▼────┐   │
│   │ Job 1 │                         │  Job 1  │     │  Job 1  │   │
│   └───────┘                         │(deploy) │     │(deploy) │   │
│       │                             └─────────┘     └────┬────┘   │
│   ┌───▼────────────┐                                      │        │
│   │ Step 1: Checkout│                              Manual Approval  │
│   │ Step 2: Build   │                                               │
│   │ Step 3: Test    │                                               │
│   │ Step 4: Publish │                                               │
│   └─────────────────┘                                               │
└─────────────────────────────────────────────────────────────────────┘
```

---

## End-to-End Pipeline: .NET Web App to Azure App Service

### Scenario
You have a .NET 8 Web API in Azure Repos. On push to `main`, it should build, run tests, containerize, push to ACR, and deploy to App Service (dev → staging → prod with manual gate).

### Complete YAML

```yaml
# azure-pipelines.yml

trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - README.md
      - docs/**

variables:
  - group: acr-credentials          # ACR login server, username
  - group: appservice-config        # app service names per env
  - name: imageTag
    value: $(Build.BuildId)
  - name: containerRegistry
    value: myacr.azurecr.io
  - name: imageName
    value: myapp

stages:

# ─────────────────────────────────────────────
# STAGE 1: Build & Test
# ─────────────────────────────────────────────
- stage: Build
  displayName: 'Build & Test'
  jobs:
  - job: BuildJob
    displayName: 'Build, Test, Containerize'
    pool:
      vmImage: ubuntu-latest
    steps:

    - task: UseDotNet@2
      displayName: 'Install .NET 8'
      inputs:
        packageType: sdk
        version: '8.x'

    - script: dotnet restore
      displayName: 'Restore packages'

    - script: dotnet build --configuration Release --no-restore
      displayName: 'Build'

    - script: dotnet test --no-build --verbosity normal --collect:"XPlat Code Coverage"
      displayName: 'Run Tests'

    - task: PublishCodeCoverageResults@1
      inputs:
        codeCoverageTool: Cobertura
        summaryFileLocation: '**/coverage.cobertura.xml'

    - task: Docker@2
      displayName: 'Build Docker image'
      inputs:
        command: build
        repository: $(containerRegistry)/$(imageName)
        dockerfile: Dockerfile
        tags: $(imageTag)

    - task: Docker@2
      displayName: 'Push to ACR'
      inputs:
        command: push
        containerRegistry: 'ACR-ServiceConnection'
        repository: $(imageName)
        tags: $(imageTag)

    - task: PublishPipelineArtifact@1
      displayName: 'Publish k8s manifests'
      inputs:
        targetPath: manifests/
        artifact: manifests

# ─────────────────────────────────────────────
# STAGE 2: Deploy to Dev
# ─────────────────────────────────────────────
- stage: Deploy_Dev
  displayName: 'Deploy → Dev'
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployDev
    environment: 'dev'
    pool:
      vmImage: ubuntu-latest
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebAppContainer@1
            displayName: 'Deploy container to Dev App Service'
            inputs:
              azureSubscription: 'Azure-ServiceConnection'
              appName: $(devAppServiceName)
              containers: $(containerRegistry)/$(imageName):$(imageTag)

# ─────────────────────────────────────────────
# STAGE 3: Deploy to Staging
# ─────────────────────────────────────────────
- stage: Deploy_Staging
  displayName: 'Deploy → Staging'
  dependsOn: Deploy_Dev
  condition: succeeded()
  jobs:
  - deployment: DeployStaging
    environment: 'staging'           # ← approval gate configured in UI
    pool:
      vmImage: ubuntu-latest
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebAppContainer@1
            inputs:
              azureSubscription: 'Azure-ServiceConnection'
              appName: $(stagingAppServiceName)
              containers: $(containerRegistry)/$(imageName):$(imageTag)

# ─────────────────────────────────────────────
# STAGE 4: Deploy to Production
# ─────────────────────────────────────────────
- stage: Deploy_Prod
  displayName: 'Deploy → Production'
  dependsOn: Deploy_Staging
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProd
    environment: 'production'        # ← manual approval required
    pool:
      vmImage: ubuntu-latest
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebAppContainer@1
            inputs:
              azureSubscription: 'Azure-ServiceConnection'
              appName: $(prodAppServiceName)
              containers: $(containerRegistry)/$(imageName):$(imageTag)
```

---

## Interview Questions

---

### Q1. What is the difference between `job` and `deployment` in YAML?

**Answer:**

| Aspect | `job` | `deployment` |
|---|---|---|
| Purpose | General work | Deployment to an environment |
| Environment tracking | No | Yes — records in Environments tab |
| Deployment strategies | No | `runOnce`, `rolling`, `canary` |
| Approval gates | No | Respects environment approvals |
| Rollback support | Manual | Built-in via re-run |

**Use `deployment` for any job that deploys to a real environment.** Use `job` for build, test, or utility tasks.

---

### Q2. How do you pass values between stages in YAML?

**Answer:**

Use **output variables** with `isOutput=true`:

```yaml
# In Stage 1 / Job A:
- script: |
    echo "##vso[task.setvariable variable=imageDigest;isOutput=true]sha256:abc123"
  name: buildStep

# In Stage 2:
variables:
  - name: imageDigest
    value: $[ stageDependencies.Build.BuildJob.outputs['buildStep.imageDigest'] ]
```

**Reference format:**
- Same job: `$(stepName.varName)`
- Same stage, different job: `$[ dependencies.JobName.outputs['stepName.varName'] ]`
- Different stage: `$[ stageDependencies.StageName.JobName.outputs['stepName.varName'] ]`

**Mentor Tip:** This is a very common interview question. Know the three syntaxes by heart.

---

### Q3. What are Templates in Azure Pipelines and how do you structure them?

**Answer:**

Templates let you extract reusable YAML into separate files. There are four types:

| Template Type | Used For | Keyword |
|---|---|---|
| Step template | Reusable steps | `steps:` |
| Job template | Reusable job | `jobs:` |
| Stage template | Reusable stage | `stages:` |
| Variable template | Shared variables | `variables:` |

**Example — shared build steps template:**

```yaml
# templates/build-steps.yml
parameters:
  - name: dotnetVersion
    type: string
    default: '8.x'

steps:
  - task: UseDotNet@2
    inputs:
      version: ${{ parameters.dotnetVersion }}

  - script: dotnet build --configuration Release
    displayName: Build
```

```yaml
# azure-pipelines.yml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - template: templates/build-steps.yml
            parameters:
              dotnetVersion: '8.x'
```

**`extends` template (enforced security):**

```yaml
# secure-pipeline-template.yml
parameters:
  - name: deploySteps
    type: stepList

stages:
  - stage: Security
    jobs:
      - job: SAST
        steps:
          - script: run-security-scan.sh
  - stage: Deploy
    jobs:
      - job: Deploy
        steps: ${{ parameters.deploySteps }}
```

```yaml
# consumer pipeline
extends:
  template: secure-pipeline-template.yml
  parameters:
    deploySteps:
      - script: echo "my deploy logic"
```

**Mentor Tip:** `extends` templates are the security team's best friend — they enforce mandatory stages (like SAST scans) that can't be removed by developers.

---

### Q4. How do you handle secrets in Azure Pipelines?

**Answer:**

**Never hardcode secrets.** Use this hierarchy:

```
PRIORITY ORDER (most secure → least secure)

1. Azure Key Vault (via Variable Group link)
   └── Rotates automatically, full audit log

2. Pipeline Secret Variable (marked as secret in UI)
   └── Masked in logs, not accessible via REST API

3. Secret Variable in Variable Group (manual)
   └── Centralized, but rotated manually

4. NEVER: Hardcoded in YAML ← automatic failure in security review
```

**Key Vault integration:**

```yaml
variables:
  - group: prod-keyvault-vars    # linked to Key Vault in Library
# Now use: $(secretName) in steps — value pulled at runtime
```

**How secrets work in logs:**

```yaml
- script: echo $(mySecret)    # outputs: ***  ← masked
- script: |
    val=$(mySecret)
    echo $val                 # NOT masked if stored in shell var!
```

**Mentor Tip:** Always warn about the shell variable masking gotcha. Secrets stored in bash variables lose their masking.

---

### Q5. Explain Runtime Parameters vs Variables.

**Answer:**

| | Variables | Runtime Parameters |
|---|---|---|
| Syntax | `$(varName)` | `${{ parameters.name }}` |
| Set by | Pipeline or variable group | User at queue time |
| Expanded | At runtime | At **compile time** (template expansion) |
| Type safety | No | Yes (`string`, `boolean`, `number`, `object`) |
| Use in conditions | Yes | Yes, but evaluated before job runs |

```yaml
parameters:
  - name: environment
    displayName: Target Environment
    type: string
    default: dev
    values:
      - dev
      - staging
      - prod

  - name: runIntegrationTests
    type: boolean
    default: false

stages:
  - stage: Deploy
    displayName: Deploy to ${{ parameters.environment }}
    jobs:
      - ${{ if eq(parameters.runIntegrationTests, true) }}:
        - job: IntegrationTests
          steps:
            - script: run-integration-tests.sh
```

**Mentor Tip:** Use parameters for things users choose at run time (environment, feature flags). Use variables for computed or configuration values.

---

### Q6. What is a matrix strategy and when do you use it?

**Answer:**

A **matrix** runs the same job with different configurations in parallel — great for multi-platform builds or multi-version testing.

```yaml
jobs:
  - job: UnitTests
    strategy:
      matrix:
        Linux_Python39:
          imageName: ubuntu-latest
          pythonVersion: '3.9'
        Linux_Python311:
          imageName: ubuntu-latest
          pythonVersion: '3.11'
        Windows_Python311:
          imageName: windows-latest
          pythonVersion: '3.11'
      maxParallel: 3
    pool:
      vmImage: $(imageName)
    steps:
      - task: UsePythonVersion@0
        inputs:
          versionSpec: $(pythonVersion)
      - script: pytest tests/
```

This creates 3 parallel jobs from one definition. Each gets its own agent.

---

### Q7. How do you implement approval gates and what types exist?

**Answer:**

Approvals and checks are configured on **Environments**, not pipelines.

```
Environment Checks (evaluated before deployment job runs):
├── Manual Approval        — specific users must click Approve
├── Invoke Azure Function  — call an Azure Function; must return success
├── Query Work Items       — block if open bugs above threshold
├── Evaluate Artifact      — container image scan must pass
├── Exclusive Lock         — only one pipeline at a time per environment
└── Business Hours         — only deploy Mon-Fri 9am-5pm
```

**Setting up manual approval via YAML reference:**

```yaml
# Environment 'production' must have approval configured in Azure DevOps UI
# Environments > production > Approvals and checks > + Add > Approvals

- stage: Deploy_Prod
  jobs:
    - deployment: ProdDeploy
      environment: 'production'    # pipeline pauses here waiting for approval
```

**Mentor Tip:** Approvals are on the *environment*, not the pipeline. This means any pipeline deploying to `production` environment must get approval — there's no way to bypass it per-pipeline.

---

### Q8. How do you cache dependencies to speed up pipelines?

**Answer:**

```yaml
variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

steps:
  - task: Cache@2
    displayName: Cache npm packages
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      restoreKeys: |
        npm | "$(Agent.OS)"
      path: $(npm_config_cache)

  - script: npm ci
    displayName: Install dependencies
```

**Cache key design:**
- `'npm | "$(Agent.OS)" | package-lock.json'` — exact match on lockfile hash
- `restoreKeys` — fallback to partial match (same OS, any lockfile)

**When cache restores:** The task checks if the key exists. If yes, restores and skips download. If no, runs normally, then saves cache at end of job.

---

### Q9. What are pipeline decorators?

**Answer:**

**Pipeline decorators** are extensions that inject steps into every pipeline in an organization — even ones you don't control. Useful for enforcing:
- Security scans (SAST, dependency scanning)
- Compliance logging
- Artifact signing

```json
// vss-extension.json target contribution
"targets": [
  { "id": "ms.azure-pipelines-agent-job.pre-job-steps" },
  { "id": "ms.azure-pipelines-agent-job.post-job-steps" }
]
```

**Mentor Tip:** Decorators are an advanced concept that enterprise/platform teams use. Mentioning them in interviews for senior roles shows architectural awareness.

---

### Q10. What is the `checkout` step and what options does it have?

**Answer:**

```yaml
steps:
  - checkout: self               # default — checks out the repo the pipeline belongs to
  - checkout: none               # don't check out any code (useful in deploy-only jobs)
  - checkout: git://MyProject/MyRepo   # check out a different repo in same org

# Advanced options:
  - checkout: self
    fetchDepth: 1                # shallow clone (faster)
    lfs: true                    # fetch Git LFS files
    submodules: true             # init and update submodules
    persistCredentials: true     # keep auth for subsequent git commands
    clean: true                  # wipe workspace before checkout
```

**Multiple repo checkout:**

```yaml
resources:
  repositories:
    - repository: tools
      type: git
      name: SharedTools/DevOpsTools
      ref: refs/heads/main

steps:
  - checkout: self
  - checkout: tools
  # Files available at: $(Build.SourcesDirectory)/DevOpsTools/
```

---

## Pipeline Execution Flow

```
Developer pushes to main
         │
         ▼
   Trigger fires
         │
         ▼
  Agent picks up job
         │
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Stage: Build                                    │
  │  ├── Checkout code                               │
  │  ├── Restore dependencies (cache hit?)           │
  │  ├── Build application                           │
  │  ├── Run unit tests                              │
  │  ├── Publish test results & coverage             │
  │  ├── Build Docker image                          │
  │  ├── Scan image (Trivy/Anchore)                  │
  │  ├── Push to ACR                                 │
  │  └── Publish pipeline artifact                   │
  └──────────────────────────────────────────────────┘
         │ artifact published
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Stage: Deploy Dev (auto)                        │
  │  └── deployment job → environment: dev           │
  └──────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Environment Check: staging                      │
  │  └── Azure Function: smoke test passes?          │
  └──────────────────────────────────────────────────┘
         │ passes
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Stage: Deploy Staging (auto after check)        │
  └──────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Environment Check: production                   │
  │  └── Manual Approval: 2 of 3 reviewers           │
  └──────────────────────────────────────────────────┘
         │ approved
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Stage: Deploy Production                        │
  │  ├── Blue-green slot swap                        │
  │  └── Post-deploy smoke test                      │
  └──────────────────────────────────────────────────┘
```

---

*Next: `03_blue_green_deployments.md` — Deployment strategies in depth*
