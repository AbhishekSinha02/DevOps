# Azure DevOps Interview Prep — Complete Guide

> Mentor-style Q&A from beginner to senior level.
> Every answer is written the way you should speak in an interview.

---

## Files in This Guide

| File | Topics Covered | Level |
|---|---|---|
| [01_azure_devops_basics.md](./01_azure_devops_basics.md) | Services, pipelines, triggers, variables, branch policies | Beginner |
| [02_pipelines_cicd.md](./02_pipelines_cicd.md) | End-to-end YAML, templates, secrets, matrix, approvals | Intermediate |
| [03_blue_green_deployments.md](./03_blue_green_deployments.md) | Blue-green, canary, rolling, feature flags, DB migrations | Intermediate |
| [04_agents_configuration.md](./04_agents_configuration.md) | Self-hosted agents, VMSS scaling, Docker agents, security | Intermediate |
| [05_terraform_iac.md](./05_terraform_iac.md) | Modules, state, for_each, lifecycle, workspaces, enterprise patterns | Beginner → Advanced |
| [06_powershell_azshell.md](./06_powershell_azshell.md) | Az PowerShell, Azure CLI, scripting patterns | Intermediate |
| [07_python_scripting.md](./07_python_scripting.md) | Azure SDK, REST API, deployment validators, retry patterns | Intermediate |
| [08_troubleshooting_scenarios.md](./08_troubleshooting_scenarios.md) | Pipeline, agent, Terraform, AKS, networking failures | All levels |
| [09_networking_infra.md](./09_networking_infra.md) | VNet, NSG, private endpoints, Hub-Spoke, AKS networking | Intermediate → Advanced |
| [10_advanced_scenarios.md](./10_advanced_scenarios.md) | Architecture, DR, compliance, cost, migration, DB zero-downtime | Senior |

---

## Study Order

**For a junior/mid role:**
`01` → `02` → `03` → `05` (basics) → `06` → `08`

**For a senior/lead role:**
All files, focus on `03`, `05` (advanced), `09`, `10`

**For a DevOps architect role:**
`10` first (scenarios), then drill into gaps using files `01–09`

---

## Key Themes to Master

1. **Pipeline YAML** — templates, conditions, cross-stage variables, approvals
2. **Deployment strategies** — Blue-green is the most common interview topic
3. **Terraform state** — remote backends, locking, `for_each`, `lifecycle`
4. **Security** — secrets management, SPN RBAC, branch policies, image scanning
5. **Networking** — private endpoints, NSGs, DNS zones — know why apps can't connect
6. **Troubleshooting** — show your process, not just the answer
