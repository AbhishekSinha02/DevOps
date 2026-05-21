# Blind Spots Rapid Fire — 100+ Bite-Sized Answers
> The short answers interviewers expect you to know cold. Study these last.

---

## Terraform — Quick Answers

| Question | Answer |
|---|---|
| What does `terraform init -upgrade` do? | Downloads the LATEST allowed provider versions (within constraints), ignoring lock file |
| What's the difference between `=` and `~>` in provider versions? | `= 3.80` = exact; `~> 3.80` = >= 3.80, < 4.0 |
| Can you use `count` and `for_each` together on one resource? | No. Choose one. |
| What happens if you change a `for_each` key? | Terraform deletes old key's resource and creates new key's resource |
| What does `terraform validate` check? | Syntax and internal consistency only — does NOT check against real state or Azure API |
| What does `terraform fmt` do to your code? | Rewrites `.tf` files with canonical style (indentation, alignment) |
| Can two Terraform resources have the same local name? | No, if same type. Yes, if different types (`azurerm_subnet.main` vs `azurerm_vnet.main`) |
| What is the `lineage` field in state? | A UUID that uniquely identifies a state file — never changes, used to detect wrong state being applied |
| What does `serial` in state do? | Increments on every write — used for optimistic concurrency control |
| What's `terraform graph -plan=`? | Generates dependency graph for a SAVED plan (not current state) |
| Can `locals` reference other `locals`? | Yes, but not circularly |
| What does `output "x" { sensitive = true }` do? | Hides value in CLI output but it's still in state file (not encrypted) |
| What's the `path.module` built-in? | Filesystem path of the current module's directory |
| When do `precondition` blocks run? | During `plan` phase, before resources are created/modified |
| What is `terraform_data`? | Built-in resource (Terraform 1.4+) replacing `null_resource` — stores arbitrary values, runs provisioners |
| What does `moved {}` block do? | Tells Terraform a resource was renamed/moved — avoids destroy+create |
| What is `ignore_changes = all` in lifecycle? | **Invalid HCL** — `all` is not a valid value for `ignore_changes` |
| What does `create_before_destroy = true` NOT guarantee? | That the old resource is destroyed (if the new one also fails, both may exist temporarily) |
| What is the `check {}` block? | Post-apply assertion that warns but doesn't fail `terraform apply` (Terraform 1.5+) |
| What does `-refresh=false` do in plan? | Skips reading current state from Azure — faster plans but may miss manual changes |
| How do you see what a plan will change without applying? | `terraform plan -out=tfplan && terraform show tfplan` |
| What is `terraform providers lock`? | Creates/updates `.terraform.lock.hcl` with checksums for all platforms |
| Can you have multiple `provider` blocks for the same provider? | Yes, if they have different `alias` values |
| What's the difference between `data` and `resource`? | `data` = read-only lookup of existing infra; `resource` = create/manage infra |
| What does `setproduct(["a","b"],["x","y"])` return? | `[["a","x"],["a","y"],["b","x"],["b","y"]]` — cartesian product |
| What's `one()` used for? | Extract single value from 0-or-1-element list; returns null if empty, errors if >1 |
| What is `nonsensitive()` for? | Explicitly removes the sensitive marker — use only when you know the value is safe to expose |
| How do workspaces store state? | Each workspace gets a separate state file in the backend; `default` workspace = root state |
| What's the `terraform_remote_state` data source? | Reads OUTPUTS from another state file (not resources directly) |
| What file should you ALWAYS commit to git? | `.terraform.lock.hcl` — ensures consistent provider versions across team |
| What file should you NEVER commit to git? | `*.tfstate`, `*.tfvars` (if they contain secrets), `.terraform/` directory |

---

## Azure DevOps Pipelines — Quick Answers

| Question | Answer |
|---|---|
| When is `${{ }}` evaluated vs `$()`? | `${{}}` = compile time (template expansion); `$()` = runtime |
| What does `condition: always()` do? | Step/job runs even if previous steps failed or were canceled |
| What does `isOutput=true` do in setvariable? | Makes the variable accessible from OTHER jobs/stages (not just current job) |
| How do you reference a stage output variable? | `$[ stageDependencies.StageName.JobName.outputs['stepName.varName'] ]` |
| What's the difference between `job` and `deployment`? | `deployment` records history in Environments, supports deployment strategies and approval gates |
| Can you use `${{ parameters.x }}` in a condition? | Yes, but evaluated at compile time — use for conditions that depend only on parameters |
| What does `checkout: none` do? | Skips code checkout — saves time in jobs that only deploy artifacts |
| What's `trigger: none`? | Pipeline only runs when triggered manually or by another pipeline |
| What's a pipeline decorator? | Extension that injects steps into every pipeline in an org — developers can't opt out |
| What's the `extends` keyword for? | Forces a pipeline to inherit structure from a template — used for mandatory security stages |
| What's the difference between `environment: prod` and `environment: prod.namespace`? | Second form targets a specific Kubernetes namespace resource within the environment |
| What does `cache hit ratio` mean for Cache@2? | Percentage of builds where the cache key was found (100% = always found, 0% = never found) |
| How do you skip artifact download in a stage? | `download: none` at job level |
| What is `System.AccessToken`? | OAuth token for the pipeline identity — must be mapped via `env:` to use in scripts |
| When does a condition use `dependencies` vs `stageDependencies`? | `dependencies`: within same stage (job conditions); `stageDependencies`: across stages (stage conditions) |
| What does `succeeded('StageName')` do? | Returns true only if the named stage succeeded specifically |
| How many approvers can an environment require? | No hard limit — configure multiple approvers with any of / all of logic |
| What happens when an approval times out? | Pipeline is rejected (deployment doesn't proceed) |
| What is a pipeline resource trigger? | Runs this pipeline automatically when another specific pipeline completes |
| Can you use runtime expressions in template expressions? | No — `${{ }}` is expanded before runtime, so `$(variables.x)` isn't available inside `${{}}` |

---

## Kubernetes — Quick Answers

| Question | Answer |
|---|---|
| What's the difference between liveness and readiness probes? | Liveness: pod restarted on failure; Readiness: pod removed from LB endpoints on failure |
| What does a startup probe do? | Delays liveness/readiness checks until app finishes starting — prevents premature restarts |
| What does `initialDelaySeconds` do on a liveness probe? | Waits N seconds before first probe — prevents restart during startup |
| What's a PodDisruptionBudget? | Prevents too many pods being unavailable simultaneously during voluntary disruptions |
| What disruptions does PDB NOT protect against? | Pod crashes, OOM kills, hardware failures, node failures |
| What's the difference between HPA and VPA? | HPA adds/removes pod replicas; VPA adjusts resource requests/limits on existing pods |
| What does `topologySpreadConstraints` do? | Spreads pods evenly across zones/nodes with configurable skew tolerance |
| What is the Guaranteed QoS class? | Pod where requests == limits for ALL containers — highest priority, last to be evicted |
| What exit code means OOMKilled? | 137 |
| What's a sidecar container? | Container in same pod that runs alongside the main container (shares network/volumes) |
| What's an init container? | Container that runs to completion BEFORE app containers start |
| What's an ephemeral container? | Debug container added to a running pod at runtime (not in spec) |
| What does `kubectl drain` do? | Cordons node (no new pods) then evicts all pods respecting PDB |
| What is `emptyDir`? | Temporary volume that lives as long as the pod — shared between containers in pod |
| What's the difference between ConfigMap mounted as env vs file? | Env vars require pod restart to update; mounted files update automatically (~1 min) |
| What does the `VirtualNetwork` NSG service tag include? | Both the local VNet AND all peered VNets |
| How do you debug a pod with no shell? | `kubectl debug -it pod --image=busybox --target=container` |
| What is KEDA? | Kubernetes-based Event Driven Autoscaling — scales deployments to 0 based on external events |
| What does `kubectl rollout undo` do? | Rolls back deployment to previous ReplicaSet |
| What's the default restart policy for Kubernetes Deployments? | Always (pods always restarted on failure) |
| What's a DaemonSet? | Runs exactly one pod per node (e.g., log forwarder, monitoring agent) |
| What's a StatefulSet? | Like Deployment but pods have stable network identity and persistent storage |

---

## Azure Networking — Quick Answers

| Question | Answer |
|---|---|
| What's the max size subnet for AzureBastionSubnet? | Minimum /26; name must be exactly "AzureBastionSubnet" |
| What does `disable_bgp_route_propagation = true` do on a route table? | Prevents VPN Gateway from propagating on-prem routes to that route table |
| What's the 168.63.129.16 IP? | Azure's magic DNS IP — always include as fallback when setting custom DNS |
| Do peered VNets share private DNS zones? | No — you must link the private DNS zone to each VNet separately |
| What does a UDR do when 0.0.0.0/0 points to Azure Firewall? | Forces ALL outbound internet traffic through the firewall (forced tunneling) |
| What's the difference between Service Endpoint and Private Endpoint? | SE: private route to public endpoint; PE: service gets private IP in your VNet |
| Does VNet peering support transitive routing? | No — VNet-A to Hub to VNet-B doesn't work without NVA (firewall) in hub |
| What's NAT Gateway used for? | Provides stable outbound IPs and prevents SNAT port exhaustion |
| Can NSGs be on subnets AND NICs simultaneously? | Yes — both are evaluated, traffic must pass BOTH |
| What's an ASG (Application Security Group)? | Logical group of NICs — use in NSG rules instead of IP ranges |
| How many public IPs can a NAT Gateway have? | Up to 16 (provides 64,512 SNAT ports each = ~1M total outbound connections) |
| What protocol is NSG stateless for? | UDP — must explicitly allow both directions |
| What's the AzureLoadBalancer NSG service tag? | Azure Load Balancer health probe source IP — allow this for health probes to work |
| What does Azure Front Door SKU "Premium" add over Standard? | Private Link origins (backends not publicly exposed), more WAF rules |

---

## Security & IAM — Quick Answers

| Question | Answer |
|---|---|
| What's the difference between system-assigned and user-assigned MI? | System: tied to resource lifecycle; User: standalone, shareable, pre-creatable |
| Can a single VM have both system and user-assigned MI? | Yes — both types simultaneously |
| What role does Terraform SPN need to create role assignments? | User Access Administrator (or Owner) — Contributor alone cannot assign roles |
| What does purge protection on Key Vault prevent? | Anyone (including admins) from permanently deleting secrets during retention period |
| What's the minimum soft-delete retention for Key Vault? | 7 days (maximum: 90 days) |
| How do you disable public access on Key Vault? | `public_network_access_enabled = false` + private endpoint |
| What's the difference between Key Vault RBAC and Access Policy? | RBAC: Azure IAM, can scope to individual secrets; Access Policy: vault-level, max 1024 |
| What does `skip_service_principal_aad_check = true` fix in Terraform? | Suppresses Terraform's wait for AAD propagation when the principal is a Managed Identity |
| What is federated credentials (OIDC) for SPN? | Token exchange: pipeline presents OIDC token, Azure exchanges for access token — no secrets stored |
| What does `AzureADTokenExchange` audience mean? | Standard audience for federated credentials in Azure AD |

---

## HCL — Quick Answers

| Question | Answer |
|---|---|
| What does `<<-EOT` vs `<<EOT` do? | `<<-` strips leading whitespace from heredoc; `<<` preserves it |
| What's the type of `count.index`? | `number` (integer) |
| What does `toset()` do to a list with duplicates? | Removes duplicates and sorts — safe to use with `for_each` |
| What's the return type of a `for` expression with `{}` delimiters? | Map |
| What's the return type of a `for` expression with `[]` delimiters? | List (or tuple) |
| Can you use `for_each` with a list directly? | No — must convert to set (`toset()`) or map first |
| What does `try(expr, fallback)` return? | `expr` if it evaluates successfully; `fallback` if `expr` errors |
| What's the difference between `lookup(map, key, default)` and `map[key]`? | `lookup` returns default if key missing; `map[key]` errors if key missing |
| What's the minimum number of arguments for `coalesce()`? | 1 (but only useful with 2+) |
| What does `can(regex("^rg-", "rg-prod"))` return? | `true` — regex matches, no error |
| What does `cidrsubnet("10.0.0.0/16", 8, 3)` produce? | `10.0.3.0/24` |
| What is `path.root`? | Directory where `terraform` command is run (root module) |
| What does `sensitive = true` in a variable do? | Prevents Terraform from logging the value in plan/apply output |
| Can you use `nonsensitive()` on a non-sensitive value? | Yes, it's a no-op — doesn't cause an error |
| What's the max depth for nested `dynamic` blocks? | No official limit, but 2-3 levels is a warning sign to refactor |

---

## General DevOps Philosophy — Interview Zingers

| Question | Sharp Answer |
|---|---|
| What's the difference between DevOps and SRE? | DevOps: cultural practice of collaboration between dev and ops. SRE: Google's opinionated implementation — quantifies reliability with error budgets and SLOs |
| What's an error budget? | (1 - SLO) × time period. If SLO is 99.9%, error budget is 43 min/month. When exhausted, freeze new releases |
| What's the difference between RTO and RPO? | RTO: how long until service is restored. RPO: how much data can be lost. Both measured in time |
| What's GitOps? | Git as the single source of truth for infrastructure and app config. Changes made via PRs; automated sync tools (Flux, ArgoCD) apply changes to cluster |
| What's the difference between push vs pull in GitOps? | Push: CI pipeline deploys directly to cluster. Pull: agent in cluster watches git, pulls changes |
| What's shift-left security? | Moving security checks earlier in the SDLC — in PR reviews, developer tools, not just in prod |
| What's toil in SRE? | Manual, repetitive, automatable work that scales with service load. SREs target reducing toil |
| What's a postmortem? | Blameless analysis of an incident — focuses on system failures, not individuals |
| When should you NOT automate something? | When the failure mode of bad automation is worse than manual error. Or when it happens once a year |
| What's the difference between horizontal and vertical scaling? | Horizontal: add more instances. Vertical: increase size of existing instance |

---

*You've covered the full knowledge base. Go ace that interview.*
