# Azure Networking & Infrastructure — DevOps Perspective
### Your Mentor Says: *"You don't need to be a network engineer, but you do need to know why your app can't talk to its database at 2am."*

---

## Azure Networking Core Concepts

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AZURE NETWORKING HIERARCHY                  │
│                                                                     │
│  Virtual Network (VNet) — 10.0.0.0/16                              │
│  ├── Subnet: snet-web       10.0.1.0/24                            │
│  │   ├── NSG: nsg-web       (inbound 443, outbound all)            │
│  │   └── App Service (VNet Integration)                             │
│  │                                                                  │
│  ├── Subnet: snet-app       10.0.2.0/24                            │
│  │   ├── NSG: nsg-app       (inbound from snet-web only)           │
│  │   └── AKS node pool                                             │
│  │                                                                  │
│  ├── Subnet: snet-data      10.0.3.0/24                            │
│  │   ├── NSG: nsg-data      (inbound from snet-app only, no HTTP)  │
│  │   ├── Private Endpoint: pe-sql                                  │
│  │   └── Private Endpoint: pe-redis                                │
│  │                                                                  │
│  └── Subnet: snet-agents    10.0.4.0/24                            │
│      └── Build agent VMSS                                          │
│                                                                     │
│  Private DNS Zones:                                                 │
│  ├── privatelink.database.windows.net → 10.0.3.4                   │
│  └── privatelink.redis.cache.windows.net → 10.0.3.5                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Q&A Section

---

### Q1. What is the difference between NSG, Azure Firewall, and Application Gateway?

**Answer:**

| | NSG | Azure Firewall | Application Gateway |
|---|---|---|---|
| Layer | L3/L4 (IP, port) | L3/L4/L7 | L7 (HTTP/HTTPS) |
| Scope | Subnet / NIC | VNet-level (hub) | Regional |
| Rules | Allow/Deny by IP:port | Allow/Deny + FQDN + IDPS | URL routing, WAF, SSL offload |
| State | Stateless | Stateful | Stateful |
| Cost | Free | Expensive (~$1/hr + data) | Moderate |
| Use case | Basic subnet isolation | Central egress control, forced tunneling | Web apps with WAF |

```
Internet
   │
   ▼
Application Gateway (WAF + SSL offload + URL routing)
   │
   ▼
Azure Firewall (central policy, FQDN filtering, IDS/IPS)
   │
   ▼
VNet / NSG (subnet-level micro-segmentation)
   │
   ▼
Application (AKS, App Service, VMs)
```

---

### Q2. What are Private Endpoints and how do you set them up with Terraform?

**Answer:**

A **Private Endpoint** gives an Azure service (SQL, Storage, Key Vault) a private IP in your VNet. Traffic stays on the Azure backbone — no public internet.

```
Without Private Endpoint:
  App Server → Public Internet → SQL Server (public endpoint)
  Risk: Data leaves your VNet

With Private Endpoint:
  App Server → Private IP 10.0.3.4 → SQL Server (via Azure backbone)
  Public endpoint disabled → cannot reach SQL from internet
```

**Terraform:**

```hcl
# Private endpoint for Azure SQL
resource "azurerm_private_endpoint" "sql" {
  name                = "pe-sql-prod"
  location            = var.location
  resource_group_name = var.resource_group_name
  subnet_id           = azurerm_subnet.data.id

  private_service_connection {
    name                           = "psc-sql-prod"
    private_connection_resource_id = azurerm_mssql_server.main.id
    subresource_names              = ["sqlServer"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "dns-group-sql"
    private_dns_zone_ids = [azurerm_private_dns_zone.sql.id]
  }
}

# Private DNS zone — required for name resolution
resource "azurerm_private_dns_zone" "sql" {
  name                = "privatelink.database.windows.net"
  resource_group_name = var.resource_group_name
}

# Link DNS zone to VNet
resource "azurerm_private_dns_zone_virtual_network_link" "sql" {
  name                  = "link-sql-dns"
  resource_group_name   = var.resource_group_name
  private_dns_zone_name = azurerm_private_dns_zone.sql.name
  virtual_network_id    = azurerm_virtual_network.main.id
  registration_enabled  = false
}

# Disable public access on SQL Server
resource "azurerm_mssql_server" "main" {
  name                         = "sql-myapp-prod"
  resource_group_name          = var.resource_group_name
  location                     = var.location
  version                      = "12.0"
  administrator_login          = var.sql_admin_username
  administrator_login_password = var.sql_admin_password
  
  public_network_access_enabled = false    # ← disable public endpoint
}
```

---

### Q3. Explain VNet Peering vs VPN Gateway vs Azure ExpressRoute.

**Answer:**

| | VNet Peering | VPN Gateway | ExpressRoute |
|---|---|---|---|
| Connection | VNet to VNet (Azure) | VNet to on-prem or VNet | VNet to on-prem (dedicated line) |
| Latency | Very low (Azure backbone) | Higher (encryption overhead) | Very low (dedicated circuit) |
| Bandwidth | Up to 50 Gbps | Up to 10 Gbps | Up to 100 Gbps |
| Encrypted | No (backbone is isolated) | Yes (IPsec) | No (use MACsec for encryption) |
| Cost | Cheap (per GB) | Gateway hourly + data | Expensive (circuit + gateway) |
| Setup | Minutes | Hours | Weeks (physical connection) |

**VNet Peering in Terraform:**

```hcl
# Hub-Spoke: Spoke peering to Hub
resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  name                      = "peer-spoke-to-hub"
  resource_group_name       = var.spoke_rg
  virtual_network_name      = azurerm_virtual_network.spoke.name
  remote_virtual_network_id = data.azurerm_virtual_network.hub.id
  
  allow_forwarded_traffic   = true   # allow traffic from hub's firewall
  use_remote_gateways       = true   # use hub's VPN gateway for on-prem access
}

resource "azurerm_virtual_network_peering" "hub_to_spoke" {
  name                      = "peer-hub-to-spoke"
  resource_group_name       = var.hub_rg
  virtual_network_name      = data.azurerm_virtual_network.hub.name
  remote_virtual_network_id = azurerm_virtual_network.spoke.id
  
  allow_gateway_transit     = true   # hub shares its gateway
}
```

---

### Q4. What is the Hub-Spoke network topology and why is it used?

**Answer:**

```
                         ┌──────────────────────────────┐
                         │          HUB VNet             │
                         │  ┌─────────────────────────┐ │
                         │  │   Azure Firewall         │ │
                         │  │   VPN/ExpressRoute GW    │ │
                         │  │   Bastion Host           │ │
                         │  │   DNS Forwarder          │ │
                         │  └─────────────────────────┘ │
                         └──────────┬────────────────────┘
                         VNet Peer  │  VNet Peer
              ┌──────────────────────┼────────────────────────┐
              ▼                      ▼                         ▼
   ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
   │  SPOKE: Dev       │  │  SPOKE: Prod      │  │  SPOKE: Shared   │
   │  (isolated VNet) │  │  (isolated VNet) │  │  (ACR, KV, etc.) │
   └──────────────────┘  └──────────────────┘  └──────────────────┘
```

**Benefits:**
- **Centralized security** — all traffic passes through Hub Firewall
- **Shared services** — VPN Gateway, Bastion, DNS shared across all spokes
- **Isolation** — Spokes can't talk to each other directly (only through hub)
- **Cost** — One expensive gateway shared across many spokes

**Terraform: Full Hub-Spoke Skeleton**

```hcl
# hub/main.tf
resource "azurerm_virtual_network" "hub" {
  name          = "vnet-hub"
  address_space = ["10.0.0.0/16"]
  # subnets: AzureFirewallSubnet, GatewaySubnet, AzureBastionSubnet
}

# spoke/main.tf (parameterized, used per environment)
resource "azurerm_virtual_network" "spoke" {
  name          = "vnet-spoke-${var.environment}"
  address_space = var.spoke_address_space
}

module "peering" {
  source = "../../modules/vnet-peering"
  hub_vnet_id   = data.azurerm_virtual_network.hub.id
  spoke_vnet_id = azurerm_virtual_network.spoke.id
}
```

---

### Q5. How do you secure an AKS cluster in production?

**Answer:**

```
LAYERS OF AKS SECURITY:

1. CLUSTER LEVEL
   ├── Private cluster (no public API server)
   ├── Authorized IP ranges (if not private)
   ├── Azure AD integration (RBAC with AAD groups)
   └── Defender for Containers enabled

2. NODE LEVEL  
   ├── Managed Identity (no credentials on nodes)
   ├── Node OS auto-upgrade (security patches)
   ├── Node pools in private subnets
   └── Ephemeral OS disks (no data persistence)

3. NETWORK LEVEL
   ├── Azure CNI (pods get VNet IPs, NSGs apply)
   ├── Network Policies (pod-to-pod isolation)
   ├── Private endpoint for ACR
   └── Azure Firewall for egress control

4. WORKLOAD LEVEL
   ├── Pod-managed identities (Workload Identity)
   ├── OPA Gatekeeper / Azure Policy
   ├── Resource limits on all pods
   └── Non-root containers
```

**Terraform: Private AKS cluster:**

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-prod"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "aks-prod"
  kubernetes_version  = "1.29.0"

  # Private cluster — no public API endpoint
  private_cluster_enabled             = true
  private_cluster_public_fqdn_enabled = false

  # Azure AD RBAC
  azure_active_directory_role_based_access_control {
    managed                = true
    azure_rbac_enabled     = true
    admin_group_object_ids = [var.aks_admin_group_id]
  }

  # Managed Identity (no service principal)
  identity {
    type = "SystemAssigned"
  }

  default_node_pool {
    name                = "system"
    node_count          = 3
    vm_size             = "Standard_D4s_v3"
    vnet_subnet_id      = azurerm_subnet.aks.id
    os_disk_type        = "Ephemeral"
    
    upgrade_settings {
      max_surge = "33%"
    }
  }

  network_profile {
    network_plugin     = "azure"             # Azure CNI
    network_policy     = "calico"            # Pod network policy
    service_cidr       = "172.16.0.0/16"
    dns_service_ip     = "172.16.0.10"
    load_balancer_sku  = "standard"
    outbound_type      = "userDefinedRouting"  # Force through Azure Firewall
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }

  microsoft_defender {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }

  workload_identity_enabled         = true
  oidc_issuer_enabled               = true

  lifecycle {
    ignore_changes = [default_node_pool[0].node_count]  # AKS autoscaler
    prevent_destroy = true
  }
}

# Attach ACR to AKS (AcrPull permission)
resource "azurerm_role_assignment" "aks_acr_pull" {
  principal_id                     = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
  role_definition_name             = "AcrPull"
  scope                            = azurerm_container_registry.main.id
  skip_service_principal_aad_check = true
}
```

---

### Q6. How do you implement network segmentation with NSGs using Terraform?

**Answer:**

```hcl
# nsg for the application tier
resource "azurerm_network_security_group" "app" {
  name                = "nsg-app"
  location            = var.location
  resource_group_name = var.resource_group_name

  # Allow HTTPS from the web tier only
  security_rule {
    name                       = "allow-https-from-web"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "10.0.1.0/24"   # web subnet CIDR
    destination_address_prefix = "*"
  }

  # Allow health probe from Load Balancer
  security_rule {
    name                       = "allow-lb-probe"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "AzureLoadBalancer"  # service tag
    destination_address_prefix = "*"
  }

  # Allow outbound to data tier
  security_rule {
    name                       = "allow-outbound-to-data"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["1433", "6380"]  # SQL + Redis
    source_address_prefix      = "*"
    destination_address_prefix = "10.0.3.0/24"   # data subnet CIDR
  }

  # Allow outbound to Azure services (Key Vault, ACR, etc.)
  security_rule {
    name                       = "allow-outbound-azure"
    priority                   = 110
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "AzureCloud"     # service tag
  }

  # Deny all other inbound
  security_rule {
    name                       = "deny-all-inbound"
    priority                   = 4096
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# Associate NSG with subnet
resource "azurerm_subnet_network_security_group_association" "app" {
  subnet_id                 = azurerm_subnet.app.id
  network_security_group_id = azurerm_network_security_group.app.id
}
```

---

### Q7. How do you expose an AKS application to the internet securely?

**Answer:**

```
Option 1: Azure Application Gateway + Ingress Controller (AGIC)
Option 2: Azure Front Door + Ingress
Option 3: Internal Load Balancer + API Management

RECOMMENDED FOR PRODUCTION:

Internet → Azure Front Door (WAF, CDN, global routing)
    │
    ▼
Application Gateway (L7 load balancer, SSL termination)
    │
    ▼
AKS Ingress Controller (NGINX or AGIC)
    │
    ▼
Kubernetes Services (ClusterIP)
    │
    ▼
Pods
```

**Kubernetes Ingress with TLS:**

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: myapp
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.myapp.com
    secretName: tls-secret       # cert-manager will populate this
  rules:
  - host: api.myapp.com
    http:
      paths:
      - path: /api/v1
        pathType: Prefix
        backend:
          service:
            name: myapp-api
            port: { number: 80 }
      - path: /api/v2
        pathType: Prefix
        backend:
          service:
            name: myapp-api-v2
            port: { number: 80 }
```

**Terraform: AGIC with Application Gateway:**

```hcl
resource "azurerm_application_gateway" "main" {
  name                = "agw-myapp-prod"
  resource_group_name = var.resource_group_name
  location            = var.location

  sku {
    name     = "WAF_v2"
    tier     = "WAF_v2"
    capacity = 2
  }

  waf_configuration {
    enabled          = true
    firewall_mode    = "Prevention"
    rule_set_type    = "OWASP"
    rule_set_version = "3.2"
  }

  gateway_ip_configuration {
    name      = "gateway-ip-config"
    subnet_id = azurerm_subnet.agw.id
  }

  frontend_port {
    name = "https-port"
    port = 443
  }

  frontend_ip_configuration {
    name                 = "public-ip-config"
    public_ip_address_id = azurerm_public_ip.agw.id
  }

  ssl_certificate {
    name                = "tls-cert"
    key_vault_secret_id = azurerm_key_vault_certificate.main.secret_id
  }
  # ... backend pools, routing rules, etc.
}
```

---

### Q8. What is Azure DNS Private Resolver and when do you need it?

**Answer:**

```
PROBLEM without DNS Private Resolver:

On-prem machine tries to resolve: myserver.database.windows.net
  → On-prem DNS → Azure DNS? Can't reach it from on-prem
  → Resolves to PUBLIC IP (private endpoint not used!)
  → Connection rejected (private endpoint has public disabled)

SOLUTION: Azure DNS Private Resolver

On-prem DNS server
    │ (forwards *.database.windows.net to Resolver)
    ▼
DNS Private Resolver Inbound Endpoint (10.0.10.4)
    │
    ▼
Azure Private DNS Zone (privatelink.database.windows.net)
    │
    ▼
Returns: 10.0.3.4 (private endpoint IP) ✓
```

**Terraform:**

```hcl
resource "azurerm_private_dns_resolver" "main" {
  name                = "dns-resolver-hub"
  resource_group_name = var.resource_group_name
  location            = var.location
  virtual_network_id  = azurerm_virtual_network.hub.id
}

resource "azurerm_private_dns_resolver_inbound_endpoint" "main" {
  name                    = "inbound-endpoint"
  private_dns_resolver_id = azurerm_private_dns_resolver.main.id
  location                = var.location

  ip_configurations {
    private_ip_allocation_method = "Dynamic"
    subnet_id                    = azurerm_subnet.dns_inbound.id
  }
}

resource "azurerm_private_dns_resolver_outbound_endpoint" "main" {
  name                    = "outbound-endpoint"
  private_dns_resolver_id = azurerm_private_dns_resolver.main.id
  location                = var.location
  subnet_id               = azurerm_subnet.dns_outbound.id
}

# Forwarding rule: forward on-prem domain to on-prem DNS
resource "azurerm_private_dns_resolver_forwarding_ruleset" "main" {
  name                                       = "ruleset-onprem"
  resource_group_name                        = var.resource_group_name
  location                                   = var.location
  private_dns_resolver_outbound_endpoint_ids = [azurerm_private_dns_resolver_outbound_endpoint.main.id]
}

resource "azurerm_private_dns_resolver_forwarding_rule" "onprem" {
  name                      = "forward-to-onprem"
  dns_forwarding_ruleset_id = azurerm_private_dns_resolver_forwarding_ruleset.main.id
  domain_name               = "corp.internal."
  enabled                   = true
  target_dns_servers {
    ip_address = "192.168.1.10"    # on-prem DNS
    port       = 53
  }
}
```

---

## Infrastructure Sizing Quick Reference

| Workload | AKS Node Size | Notes |
|---|---|---|
| Web API (light) | Standard_D2s_v3 (2 vCPU, 8GB) | Good for PoC/dev |
| Web API (prod) | Standard_D4s_v3 (4 vCPU, 16GB) | 2-3 pods per node |
| Background workers | Standard_D8s_v3 (8 vCPU, 32GB) | Memory-intensive tasks |
| ML inference | Standard_NC6 (GPU) | TensorFlow/PyTorch serving |
| Database (PostgreSQL) | General Purpose 4-8 vCores | Enable HA for prod |
| Redis Cache | C2/C3 | Enable persistence for prod |

---

*Next: `10_advanced_scenarios.md` — Senior-level end-to-end scenarios and architecture questions*
