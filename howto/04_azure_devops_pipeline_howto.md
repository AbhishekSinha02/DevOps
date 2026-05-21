# Azure DevOps Pipelines — How-To Reference
> Level: Simple → Advanced | Blind spots marked with ⚠️

---

## Expression Evaluation Timing — The #1 Blind Spot

---

### ⚠️ How the three expression types differ

```yaml
# THREE EXPRESSION TYPES — evaluated at DIFFERENT times:

# 1. Template expressions: ${{ }} — evaluated at COMPILE TIME (before job runs)
#    Used for: if/else logic, parameter substitution, template insertion
- ${{ if eq(parameters.env, 'prod') }}:
  - script: echo "prod-only step"

# 2. Macro expressions: $() — evaluated at RUNTIME (when step runs)
#    Used for: variable values, predefined variables
- script: echo "Branch is $(Build.SourceBranch)"
- script: echo "My var is $(myVar)"

# 3. Runtime expressions: $[ ] — evaluated at RUNTIME (when job/stage starts)
#    Used for: conditions, stage dependencies, cross-stage output variables
- stage: Deploy
  condition: $[ eq(stageDependencies.Build.result, 'Succeeded') ]
  variables:
    imageTag: $[ stageDependencies.Build.BuildJob.outputs['buildStep.imageTag'] ]
```

---

### ⚠️ How to use `${{ if }}` for compile-time branching

```yaml
parameters:
  - name: environment
    type: string
    default: dev

stages:
  - stage: Deploy
    jobs:
      - job: Deploy
        steps:
          # Compile-time: entire step only exists in YAML for prod
          - ${{ if eq(parameters.environment, 'prod') }}:
            - script: run-prod-only-checks.sh
              displayName: Production safety checks

          # ⚠️ This is NOT the same as condition: (runtime)
          # condition: step still EXISTS but may not RUN
          # ${{ if }}: step literally doesn't exist in parsed YAML
          - script: echo "common step"
            condition: ${{ eq(parameters.environment, 'dev') }}
            # ⚠️ WRONG: parameters in condition use ${{}} but condition is runtime
            # This works but is confusing — prefer ${{ if }} for parameter-based branching
```

---

### ⚠️ How to pass output variables between jobs in the SAME stage

```yaml
jobs:
  - job: Build
    steps:
      - bash: |
          IMAGE_TAG="$(Build.BuildId)-$(git rev-parse --short HEAD)"
          echo "##vso[task.setvariable variable=imageTag;isOutput=true]$IMAGE_TAG"
        name: setVars    # ← 'name' is required for isOutput

  - job: Test
    dependsOn: Build
    variables:
      # syntax: dependencies.<jobName>.outputs['<stepName>.<varName>']
      imageTag: $[ dependencies.Build.outputs['setVars.imageTag'] ]
    steps:
      - script: docker pull myacr.azurecr.io/myapp:$(imageTag)
```

---

### ⚠️ How to pass output variables between STAGES

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - bash: |
              echo "##vso[task.setvariable variable=digest;isOutput=true]sha256:abc"
            name: buildStep

  - stage: Deploy
    dependsOn: Build
    variables:
      # syntax: stageDependencies.<stageName>.<jobName>.outputs['<stepName>.<varName>']
      imageDigest: $[ stageDependencies.Build.BuildJob.outputs['buildStep.digest'] ]
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploying $(imageDigest)"
```

---

### How `##vso` logging commands work

```bash
# Set a variable for subsequent steps in the SAME job
echo "##vso[task.setvariable variable=myVar]myValue"

# Set a variable as an output (accessible from other jobs/stages)
echo "##vso[task.setvariable variable=myVar;isOutput=true]myValue"

# Set a secret variable (value masked in logs)
echo "##vso[task.setvariable variable=mySecret;issecret=true]secretValue"

# Create a warning in the pipeline UI
echo "##vso[task.logissue type=warning]This is a warning message"

# Create an error (but don't fail the step)
echo "##vso[task.logissue type=error]Something looks wrong"

# Mark step as failed
echo "##vso[task.complete result=Failed]Step deliberately failed"

# Mark step as succeeded with issues (yellow, not red)
echo "##vso[task.complete result=SucceededWithIssues]Partial success"

# Upload a file as an artifact within a script
echo "##vso[artifact.upload artifactname=logs]$(System.DefaultWorkingDirectory)/output.log"
```

---

## Template Patterns

---

### How to write a parameterized step template

```yaml
# templates/deploy-steps.yml
parameters:
  - name: environment
    type: string
  - name: appName
    type: string
  - name: imageTag
    type: string
  - name: runSmokeTest
    type: boolean
    default: true

steps:
  - task: AzureCLI@2
    displayName: Deploy to ${{ parameters.environment }}
    inputs:
      azureSubscription: 'Azure-SC'
      scriptType: bash
      inlineScript: |
        az webapp config container set \
          --name ${{ parameters.appName }} \
          --docker-custom-image-name myacr.azurecr.io/myapp:${{ parameters.imageTag }}

  - ${{ if parameters.runSmokeTest }}:
    - script: |
        curl -f https://${{ parameters.appName }}.azurewebsites.net/health
      displayName: Smoke test
```

---

### ⚠️ How `extends` template enforces security policies

```yaml
# secure-template.yml (owned by platform/security team)
parameters:
  - name: deploySteps
    type: stepList
    default: []

resources:
  repositories:
    - repository: templates
      type: git
      name: Platform/pipeline-templates
      ref: refs/tags/v2.0    # ← PINNED VERSION — devs can't use older vulnerable versions

stages:
  - stage: MandatorySecurityScan
    jobs:
      - job: SAST
        steps:
          - script: run-sast-scan.sh
          - script: run-container-scan.sh

  - stage: Deploy
    dependsOn: MandatorySecurityScan
    jobs:
      - job: Deploy
        steps: ${{ parameters.deploySteps }}
```

```yaml
# consumer pipeline (developer-owned)
extends:
  template: secure-template.yml@templates    # from pinned repo
  parameters:
    deploySteps:
      - script: ./deploy.sh
        displayName: My deploy logic

# ⚠️ Developer CANNOT:
#   - Remove the SAST scan stage
#   - Change the template reference
#   - Skip MandatorySecurityScan
# Because extends means the template controls the structure
```

---

### ⚠️ How `resources.repositories` multi-checkout works

```yaml
resources:
  repositories:
    - repository: shared-scripts  # alias
      type: git
      name: Platform/DevOpsScripts
      ref: refs/heads/main
    - repository: config-repo
      type: github
      name: myorg/app-config
      endpoint: GitHub-SC

jobs:
  - job: Build
    steps:
      - checkout: self              # checks out the pipeline's own repo to $(Build.SourcesDirectory)
      - checkout: shared-scripts    # checks out to $(Build.SourcesDirectory)/DevOpsScripts
      - checkout: config-repo       # checks out to $(Build.SourcesDirectory)/app-config

      - script: |
          ls $(Build.SourcesDirectory)/DevOpsScripts/
          bash $(Build.SourcesDirectory)/DevOpsScripts/build.sh
```

---

### How to write a variable template

```yaml
# templates/variables-prod.yml
variables:
  appName: myapp-prod
  resourceGroup: rg-prod
  acrName: myacr
  nodeCount: '3'

# templates/variables-dev.yml
variables:
  appName: myapp-dev
  resourceGroup: rg-dev
  acrName: myacr
  nodeCount: '1'
```

```yaml
# azure-pipelines.yml
variables:
  - ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/main') }}:
    - template: templates/variables-prod.yml
  - ${{ else }}:
    - template: templates/variables-dev.yml
  - name: imageTag
    value: $(Build.BuildId)
```

---

## Caching Strategies

---

### How to cache npm, pip, NuGet correctly

```yaml
# npm
variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

steps:
  - task: Cache@2
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      restoreKeys: |
        npm | "$(Agent.OS)"
      path: $(npm_config_cache)
  - script: npm ci

# pip
steps:
  - task: Cache@2
    inputs:
      key: 'pip | "$(Agent.OS)" | requirements.txt'
      restoreKeys: 'pip | "$(Agent.OS)"'
      path: $(Pipeline.Workspace)/.pip
  - script: pip install -r requirements.txt
    env:
      PIP_CACHE_DIR: $(Pipeline.Workspace)/.pip

# NuGet
steps:
  - task: Cache@2
    inputs:
      key: 'nuget | "$(Agent.OS)" | **/packages.lock.json,!**/bin/**'
      restoreKeys: 'nuget | "$(Agent.OS)"'
      path: $(Pipeline.Workspace)/.nuget/packages
  - task: NuGetCommand@2
    inputs:
      command: restore
```

---

### ⚠️ How cache key design affects hit rate

```yaml
# BAD: key changes too often (timestamp in key)
key: 'npm | $(Build.BuildId)'  # NEVER hits cache

# BAD: key too broad (always hits stale cache)
key: 'npm'  # hits even when package-lock.json changed

# GOOD: key tied to lockfile hash
key: 'npm | "$(Agent.OS)" | package-lock.json'
# Cache MISS when:  package-lock.json changes (new/updated deps)
# Cache HIT when:   same OS, same package-lock.json

# GOOD with fallback:
key: 'npm | "$(Agent.OS)" | package-lock.json'
restoreKeys: |
  npm | "$(Agent.OS)"   # partial hit: same OS, any lockfile
  npm                   # broader fallback
```

---

## Pipeline Security

---

### ⚠️ How to restrict which pipelines can use a service connection

```
Azure DevOps UI:
  Project Settings → Service Connections → Edit → Security

Options:
  ○ Grant access to all pipelines (dangerous for prod)
  ● Grant access to specific pipelines only:
      + my-app-pipeline
      + platform-infra-pipeline
      (other pipelines get "access denied" at queue time)
```

---

### How to use `$SYSTEM_ACCESSTOKEN` for ADO API calls within pipeline

```yaml
jobs:
  - job: PostComment
    steps:
      - script: |
          PR_ID=$(System.PullRequest.PullRequestId)
          ORG=$(System.TeamFoundationCollectionUri)
          PROJECT=$(System.TeamProject)
          REPO=$(Build.Repository.ID)
          
          curl -s -X POST \
            -H "Authorization: Bearer $SYSTEM_ACCESSTOKEN" \
            -H "Content-Type: application/json" \
            "$ORG$PROJECT/_apis/git/repositories/$REPO/pullRequests/$PR_ID/threads?api-version=7.1" \
            -d '{"comments":[{"content":"Build passed ✓","commentType":1}],"status":1}'
        env:
          SYSTEM_ACCESSTOKEN: $(System.AccessToken)   # must be explicitly mapped
```

---

### ⚠️ How secret variables behave differently from regular variables

```yaml
variables:
  regularVar: "hello"
  secretVar: $(MY_SECRET)   # from Key Vault variable group

steps:
  # Regular: value visible in logs
  - script: echo $(regularVar)   # output: hello

  # Secret: value masked in logs
  - script: echo $(secretVar)    # output: ***

  # ⚠️ TRAP: store secret in env var or shell var → loses masking
  - script: |
      MY_VAL=$(secretVar)
      echo $MY_VAL          # NOT masked — Azure DevOps can't mask shell variables
    # Fix: pass via env: mapping
  - script: echo "$MY_SECRET"
    env:
      MY_SECRET: $(secretVar)   # masked when passed this way
```

---

## Conditions — Advanced

---

### ⚠️ How `condition` interacts with `dependsOn` when a stage is skipped

```yaml
# If Deploy_Dev is SKIPPED (not failed, just skipped):
- stage: Deploy_Prod
  dependsOn: Deploy_Dev
  condition: succeeded()      # ← FAILS: skipped stage is not "succeeded"

# Fix:
  condition: in(dependencies.Deploy_Dev.result, 'Succeeded', 'Skipped')

# Or use succceededOrFailed() to include both:
  condition: succeededOrFailed()

# ⚠️ Common mistake: using succeeded() and then wondering why prod skips
#    when dev was skipped by a condition earlier
```

---

### How to use `and()`, `or()`, `not()` in conditions

```yaml
# Deploy only from main, and only if tests passed
- stage: Deploy_Prod
  condition: >
    and(
      succeeded(),
      eq(variables['Build.SourceBranch'], 'refs/heads/main'),
      ne(variables['Build.Reason'], 'Schedule')
    )

# Run cleanup always, even on failure
- job: Cleanup
  condition: always()

# Skip on PR builds
- stage: IntegrationTests
  condition: ne(variables['Build.Reason'], 'PullRequest')

# Combine: run if either branch condition matches
- stage: Deploy
  condition: >
    or(
      eq(variables['Build.SourceBranch'], 'refs/heads/main'),
      startsWith(variables['Build.SourceBranch'], 'refs/heads/release/')
    )
```

---

## Artifact Patterns

---

### ⚠️ How pipeline artifacts differ from build artifacts

```yaml
# Pipeline Artifacts (modern — use these):
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: $(Build.ArtifactStagingDirectory)
    artifact: 'drop'              # artifact name
    publishLocation: pipeline     # or 'fileShare'

# Download in subsequent stage:
- task: DownloadPipelineArtifact@2
  inputs:
    artifact: 'drop'
    path: $(Pipeline.Workspace)/drop

# Build Artifacts (legacy — avoid for new pipelines):
- task: PublishBuildArtifacts@1   # ← older, slower
  inputs:
    PathtoPublish: $(Build.ArtifactStagingDirectory)
    ArtifactName: drop
    publishLocation: Container

# Key difference:
# Pipeline artifacts: faster, stored differently, supports cross-pipeline download
# Build artifacts: works across both classic and YAML, slower upload/download
```

---

### How to download artifacts from a different pipeline

```yaml
resources:
  pipelines:
    - pipeline: buildPipeline         # reference alias
      source: 'MyApp-Build-Pipeline'  # pipeline name in ADO
      trigger:
        branches:
          include: [main]

steps:
  - download: buildPipeline           # download artifacts from the upstream pipeline
    artifact: docker-manifest
  
  # Files available at:
  # $(Pipeline.Workspace)/buildPipeline/docker-manifest/
```

---

## Agent Pool Selection

---

### ⚠️ How to select agents based on demands

```yaml
# Microsoft-hosted (simple):
pool:
  vmImage: ubuntu-latest   # ubuntu-22.04, windows-2022, macOS-13

# Self-hosted by pool name:
pool:
  name: 'Self-Hosted-Linux'

# Self-hosted with demands:
pool:
  name: 'Self-Hosted-Linux'
  demands:
    - CUDA              # agent must have CUDA capability
    - agent.os -equals Linux
    - NodeVersion -equals 20

# Per-job pool (override pipeline-level pool):
jobs:
  - job: BuildLinux
    pool:
      vmImage: ubuntu-latest
  - job: BuildWindows
    pool:
      vmImage: windows-latest
```

---

### How to use container jobs for isolated builds

```yaml
pool:
  vmImage: ubuntu-latest  # host agent (must have Docker)

container:
  image: mcr.microsoft.com/dotnet/sdk:8.0
  # Job runs INSIDE this container

steps:
  - script: dotnet build   # runs in the container, not on the host
  - script: dotnet test
```

---

## Deployment Strategies in YAML

---

### ⚠️ How `runOnce`, `rolling`, and `canary` strategies differ

```yaml
# runOnce: deploy once to all targets
- deployment: Deploy
  strategy:
    runOnce:
      deploy:
        steps: [...]

# rolling: deploy to batches of targets
- deployment: Deploy
  strategy:
    rolling:
      maxParallel: 25%      # update 25% at a time
      preDeploy:
        steps: [...]
      deploy:
        steps: [...]
      routeTraffic:
        steps: [...]
      postRouteTraffic:
        steps: [...]
      on:
        failure:
          steps: [...]
        success:
          steps: [...]

# canary: deploy to percentage of targets
- deployment: Deploy
  strategy:
    canary:
      increments: [10, 50]  # 10% → 50% → 100%
      deploy:
        steps: [...]
      postRouteTraffic:
        steps: [...]
      on:
        failure:
          steps: [...]   # automatic rollback logic here
```

---

## Predefined Variables Quick Reference

---

### ⚠️ Variables candidates always forget exist

```yaml
# Build info
$(Build.BuildId)                    # unique numeric build ID
$(Build.BuildNumber)                # formatted build number (1.2.3)
$(Build.SourceBranch)               # refs/heads/main
$(Build.SourceBranchName)           # main (just the name)
$(Build.SourceVersion)              # full git commit SHA
$(Build.Repository.Name)           # repo name
$(Build.Reason)                     # Manual, IndividualCI, BatchedCI, Schedule, PullRequest

# PR-specific (only set when Build.Reason == PullRequest)
$(System.PullRequest.PullRequestId)
$(System.PullRequest.SourceBranch)  # feature/my-feature
$(System.PullRequest.TargetBranch)  # main

# Pipeline/system
$(Build.ArtifactStagingDirectory)   # where to put artifacts: /home/agent/work/1/a
$(Build.SourcesDirectory)           # source code root: /home/agent/work/1/s
$(Pipeline.Workspace)               # pipeline workspace: /home/agent/work/1
$(Agent.TempDirectory)              # temp dir, cleaned between jobs
$(Agent.ToolsDirectory)             # installed tools directory
$(System.AccessToken)               # OAuth token for ADO API (map via env:)
$(System.DefaultWorkingDirectory)   # same as $(Build.SourcesDirectory)

# Deployment
$(Environment.Name)                 # environment name
$(Environment.Id)                   # environment ID
$(Strategy.Name)                    # runOnce, rolling, canary
```

---

*Next: `05_azure_devops_advanced.md`*
