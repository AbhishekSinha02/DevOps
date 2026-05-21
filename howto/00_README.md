# DevOps & Terraform How-To Knowledge Base

> Blind-spot focused. Interviewer-tested. Candidate-proven.
> The concepts most people skip — and most interviewers ask.

---

## File Index

| File | Topics | Level |
|---|---|---|
| [01_terraform_hcl_core.md](./01_terraform_hcl_core.md) | HCL syntax, expressions, functions, types, meta-arguments | Simple → Intermediate |
| [02_terraform_advanced_patterns.md](./02_terraform_advanced_patterns.md) | Dynamic blocks, providers, modules, moved/check/import blocks | Intermediate → Advanced |
| [03_terraform_state_deep_dive.md](./03_terraform_state_deep_dive.md) | State internals, locking, recovery, drift, refactoring | Advanced |
| [04_azure_devops_pipeline_howto.md](./04_azure_devops_pipeline_howto.md) | YAML expressions, templates, caching, conditions, variables | Simple → Advanced |
| [05_azure_devops_advanced.md](./05_azure_devops_advanced.md) | Decorators, extends, service hooks, audit, permissions | Advanced |
| [06_kubernetes_aks_howto.md](./06_kubernetes_aks_howto.md) | Probes, autoscaling, affinity, RBAC, storage, networking | Intermediate → Advanced |
| [07_security_iam_howto.md](./07_security_iam_howto.md) | Managed Identity, RBAC, Key Vault, Defender, supply chain | All levels |
| [08_networking_howto.md](./08_networking_howto.md) | UDR, NAT, private endpoints, DNS, peering, Firewall | Intermediate → Advanced |
| [09_complex_troubleshooting.md](./09_complex_troubleshooting.md) | Multi-system failure chains, race conditions, phantom resources | Advanced |
| [10_blind_spots_rapid_fire.md](./10_blind_spots_rapid_fire.md) | 100+ bite-sized answers to classic interview gotchas | All levels |

---

## Top Blind Spot Categories

- **Terraform:** `for_each` key changes, `moved` block, `precondition`, `try()`, splat expressions, provider aliasing
- **HCL:** type constraints, `for` map expressions, `dynamic` blocks, `sensitive`, `nonsensitive()`
- **Pipelines:** expression timing (`${{}}` vs `$()`), `isOutput` variables, `stageDependencies`, `extends` security
- **Kubernetes:** probe types and failure behavior, PDB, `topologySpreadConstraints`, init vs sidecar vs ephemeral containers
- **Security:** system vs user-assigned MI, RBAC vs access policy on KV, conditional access impact on SPNs
- **Networking:** service endpoint vs private endpoint, UDR effect on peering, DNS resolution order for private zones
