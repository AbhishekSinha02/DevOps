# Azure DevOps — Foundations & Core Concepts
### Your Mentor Says: *"Before you can run pipelines, you need to understand the platform you're running them on."*

---

## What Is Azure DevOps?

Azure DevOps is Microsoft's end-to-end DevOps platform. Think of it as a Swiss Army knife for software delivery — it covers everything from tracking work to shipping code to monitoring quality.

```
┌─────────────────────────────────────────────────────────────────┐
│                        AZURE DEVOPS                             │
├──────────────┬──────────────┬────────────┬──────────┬──────────┤
│   Boards     │    Repos     │  Pipelines │  Test    │ Artifacts│
│              │              │            │  Plans   │          │
│ Work items   │ Git repos    │ CI/CD      │ Manual & │ Package  │
│ Sprints      │ Branch       │ YAML       │ automated│ feeds    │
│ Backlogs     │ policies     │ Classic    │ testing  │ NuGet    │
│ Kanban       │ PR reviews   │ Releases   │          │ npm, PyPI│
└──────────────┴──────────────┴────────────┴──────────┴──────────┘
```

---

## Organizational Hierarchy

```
Organization (e.g., contoso)
└── Project (e.g., EcommerceApp)
    ├── Repos
    │   ├── frontend-repo
    │   └── backend-repo
    ├── Pipelines
    │   ├── CI Pipeline
    │   └── CD Pipeline
    ├── Boards
    │   └── Sprints / Backlog
    └── Artifacts
        └── my-feed
```

**Mentor Tip:** One Organization → Multiple Projects. Keep microservices in the same project if they share the same release cadence. Separate projects for truly independent teams.

---

## Beginner Questions

---

### Q1. What are the five services in Azure DevOps and what does each do?

**Answer:**

| Service | Purpose | Real-World Analogy |
|---|---|---|
| **Boards** | Track work: epics, stories, tasks, bugs | JIRA / Trello |
| **Repos** | Host Git repositories, manage branches | GitHub / GitLab |
| **Pipelines** | Automate build, test, deploy (CI/CD) | Jenkins / GitHub Actions |
| **Test Plans** | Manual and exploratory testing | TestRail |
| **Artifacts** | Host packages (NuGet, npm, Maven, Python) | Nexus / JFrog |

---

### Q2. What is the difference between a Classic Pipeline and a YAML Pipeline?

**Answer:**

| Aspect | Classic (GUI) | YAML |
|---|---|---|
| Definition | Stored in Azure DevOps UI | Stored in your Git repo |
| Version control | No | Yes — pipeline changes tracked with code |
| Reusability | Templates are harder | Templates, extends, includes |
| Transparency | Hard to review in PRs | Pipeline changes visible in PR diff |
| Recommendation | Legacy / avoid for new projects | **Preferred — always use YAML** |

**Mentor Tip:** Classic pipelines are being sunset for new features. Any interview will expect you to know YAML pipelines deeply.

---

### Q3. What is a Service Connection and why is it needed?

**Answer:**

A **Service Connection** is a stored, secured set of credentials that allows Azure Pipelines to talk to external services (Azure subscriptions, Docker Hub, GitHub, Kubernetes, etc.).

```
Pipeline Job
    │
    ▼
Service Connection ──► Azure Resource Manager (SPN or Managed Identity)
                  ──► Docker Hub (username/password)
                  ──► GitHub (PAT or OAuth)
                  ──► Generic (any HTTP endpoint)
```

**Types:**
- `Azure Resource Manager` — deploy to Azure (uses Service Principal or Managed Identity)
- `Docker Registry` — push/pull images
- `Kubernetes` — deploy to AKS
- `GitHub` — check out repos in another org

**Mentor Tip:** Always use a **Service Principal with least-privilege RBAC** (e.g., `Contributor` on a specific RG, not the whole subscription). In interviews, mention managed identity as the modern, credential-free option.

---

### Q4. What is the difference between a Build Pipeline and a Release Pipeline?

**Answer:**

| | Build Pipeline (CI) | Release Pipeline (CD) |
|---|---|---|
| Trigger | Code push / PR | Artifact published by build |
| Output | Artifact (zip, docker image, etc.) | Deployed application |
| Gate | Quality checks, tests | Approvals, environment gates |
| In YAML | `stages` with `Build` stage | `stages` with `Deploy` stage |

In modern YAML, you combine both in a **multi-stage pipeline**:

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildApp
  - stage: Deploy_Dev
    dependsOn: Build
  - stage: Deploy_Prod
    dependsOn: Deploy_Dev
```

---

### Q5. What are Environments in Azure Pipelines?

**Answer:**

An **Environment** is a logical grouping of resources (VMs, Kubernetes namespaces) where you deploy your application. Environments give you:

- **Deployment history** — see what was deployed, when, by whom
- **Approvals & checks** — gate deployments with manual approval or automated checks
- **Rollback** — redeploy a previous run

```yaml
- stage: Deploy_Production
  jobs:
    - deployment: DeployWeb
      environment: 'production'        # ← named environment with approval gate
      strategy:
        runOnce:
          deploy:
            steps:
              - script: echo deploying
```

**Mentor Tip:** Always associate production deployments with a named environment that has a required reviewer. This gives you audit trail and prevents accidental deploys.

---

### Q6. What are Variable Groups and when would you use them?

**Answer:**

**Variable Groups** are collections of variables that can be shared across multiple pipelines. They support **Azure Key Vault linking**, so secrets rotate automatically.

**Use cases:**
- Shared connection strings across 10 microservice pipelines
- Environment-specific config (dev vs prod endpoints)
- Secrets pulled from Key Vault without hardcoding

```yaml
variables:
  - group: my-app-prod-vars    # ← links to variable group in Library
  - name: buildConfig
    value: Release
```

**Mentor Tip:** Never put secrets in pipeline YAML variables directly. Always use a variable group backed by Key Vault for anything sensitive.

---

### Q7. Explain the relationship between Organizations, Projects, and Teams.

**Answer:**

```
Organization: contoso.visualstudio.com
├── Project: MobileApp          ← separate billing/visibility boundary
│   ├── Team: iOS Team
│   ├── Team: Android Team
│   └── Team: QA Team
└── Project: BackendServices
    ├── Team: Platform Team
    └── Team: Data Team
```

- **Organization** — top-level namespace, billed here, SSO configured here
- **Project** — contains repos, pipelines, boards; visibility (public/private) set here
- **Team** — subset of project members with their own backlog view and sprint

---

### Q8. What are Branch Policies and why are they important?

**Answer:**

Branch policies enforce rules before code can be merged into a protected branch (usually `main` or `release`).

| Policy | What It Enforces |
|---|---|
| Require a minimum number of reviewers | At least 2 approvals before merge |
| Check for linked work items | Every PR must have a ticket |
| Check for comment resolution | All review comments resolved |
| Require a successful build | CI must pass before merge |
| Require specific reviewers | Security team must approve infra changes |
| Limit merge types | Only squash merge allowed |

**Mentor Tip:** In an interview, say: *"Branch policies are our first line of defense — they enforce quality and compliance before a single line hits main."*

---

### Q9. What is the difference between `dependsOn` and `condition` in YAML pipelines?

**Answer:**

- **`dependsOn`** — defines execution order (stage/job B runs after A)
- **`condition`** — defines *whether* something runs at all

```yaml
stages:
  - stage: Build
  
  - stage: Deploy_Dev
    dependsOn: Build                          # runs after Build
    condition: succeeded()                    # only if Build succeeded

  - stage: Deploy_Prod
    dependsOn: Deploy_Dev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    # only on main branch AND if Deploy_Dev succeeded
```

**Common condition functions:**

| Function | Meaning |
|---|---|
| `succeeded()` | Previous stage/job passed |
| `failed()` | Previous stage/job failed |
| `always()` | Run regardless |
| `canceled()` | Previous was canceled |
| `eq(a, b)` | Equality check |
| `ne(a, b)` | Not equal |

---

### Q10. What are the different types of triggers in Azure Pipelines?

**Answer:**

```
┌────────────────────────────────────────────────────────┐
│                    PIPELINE TRIGGERS                   │
├─────────────────┬──────────────────────────────────────┤
│ CI Trigger      │ Push to branch (trigger: main)       │
│ PR Trigger      │ Pull request opened/updated          │
│ Scheduled       │ Cron expression (nightly build)      │
│ Pipeline        │ Another pipeline completes           │
│ Manual          │ User clicks "Run pipeline"           │
└─────────────────┴──────────────────────────────────────┘
```

```yaml
# CI trigger
trigger:
  branches:
    include:
      - main
      - release/*
  paths:
    exclude:
      - docs/**

# PR trigger
pr:
  branches:
    include:
      - main

# Scheduled trigger
schedules:
  - cron: "0 2 * * *"        # 2am UTC daily
    displayName: Nightly Build
    branches:
      include:
        - main
    always: true              # run even if no code changes
```

---

## Key Concepts Summary Table

| Concept | One-Line Definition |
|---|---|
| Agent | A machine that runs pipeline jobs |
| Artifact | Output of a build (binaries, Docker image) |
| Stage | Major phase of a pipeline (Build, Test, Deploy) |
| Job | Unit of work within a stage, runs on one agent |
| Step | Individual task/script within a job |
| Template | Reusable YAML snippet extracted to a file |
| Environment | Named deployment target with history & gates |
| Service Connection | Credentials for external service access |
| Variable Group | Shared variables (optionally Key Vault-backed) |
| Branch Policy | PR merge rules for a protected branch |

---

*Next: `02_pipelines_cicd.md` — Deep dive into YAML pipeline architecture and end-to-end setup*
