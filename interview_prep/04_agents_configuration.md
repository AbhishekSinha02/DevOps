# Agent Pools & Configuration
### Your Mentor Says: *"Your agents are the muscle of your pipelines. If they're slow, misconfigured, or missing tools, everything downstream suffers."*

---

## Agent Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     AZURE DEVOPS SERVICE                        │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    AGENT POOL                            │   │
│  │                                                          │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │   │
│  │  │   Agent 1    │  │   Agent 2    │  │   Agent 3    │   │   │
│  │  │ (Ubuntu VM)  │  │ (Windows VM) │  │ (Container)  │   │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Pipeline Job ──► Queue ──► Available Agent ──► Executes Job    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Microsoft-Hosted vs Self-Hosted Agents

| Feature | Microsoft-Hosted | Self-Hosted |
|---|---|---|
| Setup | Zero — ready immediately | Must install and register |
| Maintenance | Microsoft patches OS, tools | You patch, update tools |
| Cost | Free tier (1800 min/month), then paid | Infrastructure cost only |
| Customization | Limited (pre-installed tool set) | Full control |
| Networking | Public internet only | Can access private networks |
| Performance | Shared hardware | Dedicated, predictable |
| Persistent state | None (fresh every job) | Optional (reuse workspace) |
| Pre-installed tools | Extensive (Node, Python, .NET, Docker...) | Only what you install |

**When to use self-hosted:**
- Access to private Azure VNets (SQL servers, Key Vault with private endpoint)
- Specific tool versions or licensed software
- GPU workloads (ML model training)
- Performance-sensitive builds (large codebases)
- Cost reduction at scale (many parallel jobs)

---

## Q&A Section

---

### Q1. How do you set up a self-hosted agent on a Linux VM?

**Answer:**

```bash
# 1. Create a PAT in Azure DevOps
#    User Settings → Personal Access Tokens → New Token
#    Scope: Agent Pools (Read & Manage)

# 2. Download and configure the agent
mkdir /opt/azure-agent && cd /opt/azure-agent

curl -O https://vstsagentpackage.azureedge.net/agent/3.x.x/vsts-agent-linux-x64-3.x.x.tar.gz
tar zxvf vsts-agent-linux-x64-*.tar.gz

# 3. Configure
./config.sh \
  --url https://dev.azure.com/yourorg \
  --auth pat \
  --token <YOUR_PAT> \
  --pool "Self-Hosted-Linux" \
  --agent "agent-vm-01" \
  --acceptTeeEula

# 4. Install and start as a service
sudo ./svc.sh install
sudo ./svc.sh start

# 5. Verify
sudo ./svc.sh status
```

**For Azure VMs, use Managed Identity instead of PAT:**

```bash
./config.sh \
  --url https://dev.azure.com/yourorg \
  --auth SP \
  --clientid <APP_ID> \
  --clientsecret <SECRET> \
  --tenantid <TENANT_ID> \
  ...
```

**Mentor Tip:** Never use a personal PAT for a shared agent — it ties the agent's lifecycle to your personal token. Create a service account, or better, use Managed Identity.

---

### Q2. What are agent capabilities and demands?

**Answer:**

**Capabilities** are properties of an agent that describe what it can do. **Demands** are requirements specified in the pipeline that an agent must satisfy.

```
Agent has capabilities:
  ├── Agent.Name = "build-agent-gpu-01"
  ├── Agent.OS = "Linux"
  ├── CUDA = "12.0"              ← user-defined capability
  └── NodeVersion = "20"        ← user-defined capability

Pipeline specifies demands:
  pool:
    name: Self-Hosted-Linux
    demands:
      - CUDA              ← must have CUDA capability
      - NodeVersion -equals 20
```

**In YAML:**

```yaml
pool:
  name: 'Self-Hosted-Linux'
  demands:
    - agent.os -equals Linux
    - CUDA                          # just presence check
    - NodeVersion -equals 20        # value match
```

**Setting user-defined capabilities:**
Go to: Organization Settings → Agent Pools → Pool → Agent → Capabilities → User capabilities → Add

---

### Q3. How do you scale self-hosted agents automatically?

**Answer:**

Use **Azure Virtual Machine Scale Sets (VMSS)** as agent pools — Azure DevOps manages scaling automatically.

```
┌─────────────────────────────────────────────────────────────────┐
│              VMSS AGENT POOL AUTO-SCALING                       │
│                                                                 │
│  Pipeline queue depth → DevOps service → Scale VMSS            │
│                                                                 │
│  0 jobs queued    → Scale down to 0 agents (cost = $0)         │
│  5 jobs queued    → Scale up to 5 agents                       │
│  100 jobs queued  → Scale up to max (e.g., 20 agents)          │
└─────────────────────────────────────────────────────────────────┘
```

**Terraform to create VMSS agent pool:**

```hcl
resource "azurerm_linux_virtual_machine_scale_set" "agent" {
  name                = "devops-agents"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "Standard_D4s_v3"
  instances           = 0                    # starts at 0

  admin_username = "azureuser"
  
  admin_ssh_key {
    username   = "azureuser"
    public_key = var.ssh_public_key
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
    disk_size_gb         = 128
  }

  network_interface {
    name    = "nic"
    primary = true
    ip_configuration {
      name      = "internal"
      primary   = true
      subnet_id = azurerm_subnet.agents.id
    }
  }

  # Custom script to install agent on boot
  extension {
    name                 = "install-agent"
    publisher            = "Microsoft.Azure.Extensions"
    type                 = "CustomScript"
    type_handler_version = "2.1"
    settings = jsonencode({
      script = base64encode(file("${path.module}/scripts/install-agent.sh"))
    })
  }
}
```

**In Azure DevOps:** Organization Settings → Agent Pools → Add Pool → Azure virtual machine scale set → select the VMSS.

---

### Q4. What is a Docker container agent and when would you use it?

**Answer:**

Instead of running a job on the host VM, the agent spins up a Docker container, runs the job inside it, then discards the container.

```yaml
pool:
  name: Self-Hosted-Linux

container:
  image: mcr.microsoft.com/dotnet/sdk:8.0
  options: '--user root'

steps:
  - script: dotnet build
```

**With custom container registry:**

```yaml
resources:
  containers:
    - container: buildEnv
      image: myacr.azurecr.io/build-agent:latest
      endpoint: 'ACR-ServiceConnection'

jobs:
  - job: BuildInContainer
    container: buildEnv
    steps:
      - script: make build
```

**Benefits:**
- Reproducible build environments (no "works on my machine")
- Complete isolation between jobs
- Easy to version the build environment (bump image tag)
- No tool installation/cleanup overhead

**Mentor Tip:** Container jobs require the host agent to have Docker installed and `docker.sock` accessible. If using VMSS, bake Docker into the VM image.

---

### Q5. How do you troubleshoot an agent that shows as "offline" in the pool?

**Answer:**

**Diagnosis steps:**

```bash
# 1. Check service status on the agent VM
sudo systemctl status vsts.agent.yourorg.poolname.agentname.service

# 2. Check agent logs
cat /opt/azure-agent/_diag/Agent_*.log | tail -100

# 3. Check network connectivity (agent polls Azure DevOps)
curl -I https://dev.azure.com/yourorg
curl -I https://vstsagentpackage.azureedge.net

# 4. Check PAT / credential validity
# PAT expired? → Go to User Settings, renew PAT, reconfigure agent

# 5. Restart the service
sudo systemctl restart vsts.agent.yourorg.poolname.agentname.service
```

**Common causes:**

| Symptom | Likely Cause | Fix |
|---|---|---|
| Agent shows offline | Service stopped | `sudo svc.sh start` |
| Agent shows offline | PAT expired | Renew PAT, reconfigure |
| Agent shows offline | Network/firewall | Check outbound 443 to `*.dev.azure.com` |
| Agent accepts jobs then fails | Wrong capabilities | Check demands vs capabilities |
| Agent accepts jobs then fails | Missing tools | Install required tools, add capability |
| Jobs stuck in queue | All agents busy | Scale pool or check if agents are idle |
| Jobs stuck in queue | Demands not met | No agent satisfies demands — check demands config |

**Required outbound URLs (firewall rules):**
```
dev.azure.com
*.dev.azure.com
*.vsassets.io
*.vsblob.visualstudio.com
vstsagentpackage.azureedge.net
login.microsoftonline.com
```

---

### Q6. How do you configure a self-hosted agent to access private Azure resources?

**Answer:**

```
┌─────────────────────────────────────────────────────────────────┐
│                      PRIVATE NETWORK SETUP                      │
│                                                                 │
│  Azure VNet                                                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ┌──────────────┐  Private     ┌────────────────────┐   │   │
│  │  │  Build Agent │─────────────►│  SQL Server        │   │   │
│  │  │  (VMSS)      │  endpoint    │  (private endpoint)│   │   │
│  │  └──────────────┘              └────────────────────┘   │   │
│  │         │                                               │   │
│  │         │ Private              ┌────────────────────┐   │   │
│  │         └──────────────────────►  Azure Key Vault   │   │   │
│  │                                │  (private endpoint)│   │   │
│  │                                └────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Agent → Azure DevOps: OUTBOUND 443 only (public internet)      │
└─────────────────────────────────────────────────────────────────┘
```

**Terraform setup:**

```hcl
# Agent VMSS in the same VNet as private resources
resource "azurerm_subnet" "agents" {
  name                 = "snet-buildagents"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.4.0/24"]
}

# NSG: Allow outbound 443 to Azure DevOps, deny all else inbound
resource "azurerm_network_security_group" "agents" {
  name                = "nsg-buildagents"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  security_rule {
    name                       = "allow-outbound-azuredevops"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "AzureDevOps"   # service tag
  }
}

# Managed Identity for the agent VMSS
resource "azurerm_user_assigned_identity" "agent" {
  name                = "id-buildagent"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
}

# Grant Key Vault access
resource "azurerm_key_vault_access_policy" "agent" {
  key_vault_id = azurerm_key_vault.main.id
  tenant_id    = data.azurerm_client_config.current.tenant_id
  object_id    = azurerm_user_assigned_identity.agent.principal_id

  secret_permissions = ["Get", "List"]
}
```

---

### Q7. What is the `demands` vs `capabilities` distinction in practice?

**Answer:**

**Capabilities** are facts about an agent. **Demands** are requirements from the pipeline.

```
Agent "build-gpu-01" capabilities:
  CUDA=12.0
  GPU_COUNT=4
  os=Linux

Pipeline A (ML training job):
  demands:
    - CUDA              ← matched: agent has CUDA
    - GPU_COUNT -equals 4  ← matched: agent has 4 GPUs
  Result: Agent selected ✓

Pipeline B (simple web app build):
  demands:
    - CUDA              ← requires CUDA
  Result: Any agent with CUDA selected ✓
  (could still land on GPU agent unnecessarily)

Pipeline C (web app, no GPU):
  # No GPU demands → any agent
  Result: May land on GPU agent, wasting expensive resource ✗
  Fix: Add demands: agent.name -not-contains gpu
```

---

### Q8. How do you maintain agent security?

**Answer:**

1. **Run as a low-privilege service account** (not root/admin)
2. **Rotate PATs regularly** — or switch to Managed Identity (no secrets)
3. **Isolate agent network** — agents don't need inbound traffic, only outbound 443
4. **Clean workspace between jobs** for untrusted code:
   ```yaml
   pool:
     name: Self-Hosted-Linux
   workspace:
     clean: all     # options: outputs | resources | all
   ```
5. **Use separate pools for prod vs dev** — don't let dev builds run on prod agents
6. **Audit agent pool permissions** — who can add agents? who can see secrets?
7. **Container jobs** for complete isolation — compromised job can't affect host

**Pool permission model:**

```
Organization → Agent Pool → Roles:
  ├── Reader: can view agents
  ├── User: can use pool in pipelines
  ├── Administrator: can manage agents and pool settings
  └── (Project-level) Override: grant/restrict per project
```

---

## Agent Pool Design for Large Organizations

```
┌─────────────────────────────────────────────────────────────────┐
│                    RECOMMENDED POOL STRUCTURE                   │
│                                                                 │
│  Pool: Microsoft-Hosted-Ubuntu   (public, no private access)   │
│  ├── General open-source builds                                 │
│  └── PR validation (untrusted code)                             │
│                                                                 │
│  Pool: Private-Linux-Build       (VNet-connected VMSS)          │
│  ├── Internal NuGet/npm builds needing private feeds            │
│  └── Integration tests needing private SQL/Redis                │
│                                                                 │
│  Pool: Private-Windows-Build     (for .NET Framework legacy)    │
│  ├── Requires Windows-specific SDKs                             │
│  └── MSBuild/SSIS/SSRS artifacts                                │
│                                                                 │
│  Pool: GPU-Agents                (expensive VMSS, scale-to-0)  │
│  ├── ML model training                                          │
│  └── Video encoding                                             │
│                                                                 │
│  Pool: Production-Deploy         (locked down, only admins)     │
│  └── Production deployment jobs ONLY                            │
└─────────────────────────────────────────────────────────────────┘
```

---

*Next: `05_terraform_iac.md` — Terraform from zero to advanced patterns*
