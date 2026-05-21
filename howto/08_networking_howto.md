# Azure Networking — How-To Reference
> Level: Intermediate → Advanced | Blind spots marked with ⚠️

---

## Core Networking Concepts

---

### ⚠️ How Service Endpoints differ from Private Endpoints

```
SERVICE ENDPOINTS:
  - VNet route for Azure service traffic (stays on Azure backbone)
  - Service's PUBLIC endpoint is accessed via private route
  - Source IP: your subnet's IP (for firewall rules on the service)
  - Does NOT give service a private IP
  - Service is STILL accessible from the internet (you still need firewall rules)
  - Cost: free

PRIVATE ENDPOINTS:
  - Service gets a REAL private IP in your VNet
  - DNS resolves service hostname to private IP
  - Public endpoint CAN be fully disabled
  - Service completely inaccessible from internet when public endpoint disabled
  - Cost: ~$7/month per endpoint

COMPARISON:
  Feature                  │ Service Endpoint │ Private Endpoint
  ─────────────────────────┼──────────────────┼──────────────────
  Private IP in VNet       │ No               │ Yes
  Disable public access    │ No               │ Yes
  On-prem access           │ No               │ Yes (via VPN/ER)
  Cross-region             │ No               │ Yes
  NIC visible in VNet      │ No               │ Yes
  Cost                     │ Free             │ ~$7/month

RULE OF THUMB:
  New deployments: always use Private Endpoints
  Existing with SEs: consider migrating for on-prem access or full isolation
```

---

### ⚠️ How UDR (User Defined Routes) override default routing

```
Default Azure routing:
  10.0.0.0/16 → VNet (local)
  0.0.0.0/0   → Internet

After UDR attached to subnet:
  10.0.0.0/16 → VNet (local)            ← can override for VNet peering control
  0.0.0.0/0   → Azure Firewall (10.0.0.4) ← force all outbound through firewall
  10.1.0.0/16 → Virtual Network Gateway  ← route on-prem traffic to VPN

# ⚠️ CRITICAL: UDR on GatewaySubnet affects on-prem routing
# Never add UDR to GatewaySubnet without careful planning

# UDR for forced tunneling through Azure Firewall:
resource "azurerm_route_table" "app_rt" {
  name                          = "rt-app"
  resource_group_name           = var.resource_group_name
  location                      = var.location
  disable_bgp_route_propagation = true   # don't learn VPN gateway routes
}

resource "azurerm_route" "internet_via_firewall" {
  name                   = "default-to-firewall"
  resource_group_name    = var.resource_group_name
  route_table_name       = azurerm_route_table.app_rt.name
  address_prefix         = "0.0.0.0/0"
  next_hop_type          = "VirtualAppliance"
  next_hop_in_ip_address = azurerm_firewall.main.ip_configuration[0].private_ip_address
}

resource "azurerm_subnet_route_table_association" "app" {
  subnet_id      = azurerm_subnet.app.id
  route_table_id = azurerm_route_table.app_rt.id
}
```

---

### ⚠️ How BGP route propagation interacts with UDRs

```
WITHOUT disable_bgp_route_propagation = true:
  VPN Gateway learns on-prem routes → propagates to all subnets
  Your subnet routing table gets on-prem routes automatically

WITH disable_bgp_route_propagation = true:
  BGP routes from VPN Gateway NOT propagated to this route table
  You must add on-prem routes manually as static routes

USE CASES:
  Set to true: subnets that go ONLY through Azure Firewall (not VPN)
               Force all traffic through firewall, including on-prem
  Set to false: subnets that need to reach on-prem directly via VPN
```

---

## NAT Gateway

---

### ⚠️ How NAT Gateway differs from Load Balancer outbound rules

```
PROBLEM: AKS nodes / App Service VNet integration need outbound internet
  Without NAT: SNAT port exhaustion at scale
  With LB outbound rules: shared SNAT ports among all VMs

NAT GATEWAY:
  - Dedicated outbound IPs (static, predictable)
  - 64,512 SNAT ports per public IP (vs ~1024 per IP with LB)
  - Attach multiple public IPs for more ports
  - Attaches to a subnet (not individual resources)
  - Zero-downtime for outbound connections

# Terraform:
resource "azurerm_nat_gateway" "main" {
  name                    = "natgw-prod"
  resource_group_name     = var.resource_group_name
  location                = var.location
  sku_name                = "Standard"
  idle_timeout_in_minutes = 10
}

resource "azurerm_public_ip" "natgw" {
  name                = "pip-natgw"
  resource_group_name = var.resource_group_name
  location            = var.location
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_nat_gateway_public_ip_association" "main" {
  nat_gateway_id       = azurerm_nat_gateway.main.id
  public_ip_address_id = azurerm_public_ip.natgw.id
}

resource "azurerm_subnet_nat_gateway_association" "app" {
  subnet_id      = azurerm_subnet.app.id
  nat_gateway_id = azurerm_nat_gateway.main.id
}

# ⚠️ NAT Gateway overrides outbound LB rules for subnets it's attached to
# ⚠️ Cannot combine NAT Gateway with Basic SKU Load Balancer
```

---

## DNS

---

### ⚠️ How private DNS zone resolution order works

```
DNS query from within VNet: mydb.database.windows.net

Resolution order:
  1. Check VNet-linked Private DNS zones
     → privatelink.database.windows.net zone linked to this VNet?
     → A record: mydb → 10.0.3.5  ← found! Returns private IP
  
  2. If not found in private zones → Azure public DNS
     → Returns public IP (145.x.x.x)

GOTCHA: Private DNS zone must be LINKED to the VNet where the client lives
  Zone in VNet-A, client in VNet-B peered to VNet-A:
  → Peering does NOT automatically share DNS zones
  → Must link the zone to EACH VNet that needs resolution

# Verify resolution:
nslookup myvault.vault.azure.net
# Should return 10.x.x.x (private IP) if configured correctly
# Returns 52.x.x.x (public IP) if DNS zone not linked to VNet
```

---

### How to configure custom DNS in a VNet

```hcl
resource "azurerm_virtual_network" "main" {
  name                = "vnet-prod"
  address_space       = ["10.0.0.0/16"]
  resource_group_name = var.resource_group_name
  location            = var.location

  # Custom DNS servers (e.g., on-prem DNS or Azure DNS Private Resolver)
  dns_servers = ["10.0.0.4", "168.63.129.16"]
  # 168.63.129.16 = Azure's magic DNS IP (always add as second/fallback)
  # Without 168.63.129.16: private DNS zones may not resolve
}

# ⚠️ After changing dns_servers, VMs need to release/renew DHCP:
# Linux: sudo systemctl restart NetworkManager
# Windows: ipconfig /release && ipconfig /renew
# AKS: coreDNS cache clears automatically after ~30 seconds
```

---

### ⚠️ How CoreDNS in AKS handles Azure private DNS zones

```yaml
# CoreDNS custom configuration for on-prem domain forwarding:
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns-custom
  namespace: kube-system
data:
  corp.internal.server: |
    corp.internal:53 {
        forward . 10.0.0.4 10.0.0.5    # forward corp.internal queries to on-prem DNS
        cache 30
    }
  
  # Override specific record (useful for local testing):
  myapp.override: |
    myapp.corp.internal:53 {
        hosts {
            10.1.2.3 myapp.corp.internal
            fallthrough
        }
    }
```

---

## Network Security Groups

---

### ⚠️ How NSG priority and stateful behavior works

```
NSG rules evaluated in ASCENDING priority order (100 first, 4096 last)
FIRST matching rule wins — subsequent rules not evaluated

DEFAULT RULES (cannot be deleted, priority 65000-65500):
  65000: AllowVNetInBound    — VNet-to-VNet traffic allowed
  65001: AllowAzureLoadBalancerInBound — LB health probes allowed
  65500: DenyAllInBound      — all other inbound denied

STATEFUL behavior:
  If you allow INBOUND traffic on port 443:
  → The RETURN traffic (outbound, same TCP session) is automatically allowed
  → You don't need a separate outbound rule for return traffic

  ⚠️ MISTAKE: Adding outbound rules for every inbound you allow is unnecessary
  ⚠️ EXCEPTION: UDP is stateless — need explicit rules for both directions

# Example: allow HTTPS inbound, response traffic automatic
resource "azurerm_network_security_rule" "allow_https" {
  priority                   = 100
  direction                  = "Inbound"
  access                     = "Allow"
  protocol                   = "Tcp"
  source_port_range          = "*"          # always * for source port
  destination_port_range     = "443"
  source_address_prefix      = "Internet"
  destination_address_prefix = "*"
}
# NO corresponding outbound rule needed for HTTPS responses
```

---

### How Application Security Groups simplify NSG rules

```hcl
# Without ASG: rules reference IP ranges (brittle, hard to maintain)
source_address_prefix = "10.0.1.0/24"   # web tier IP range

# With ASG: rules reference logical groups (resilient, readable)
resource "azurerm_application_security_group" "web" {
  name                = "asg-web"
  resource_group_name = var.resource_group_name
  location            = var.location
}

resource "azurerm_application_security_group" "app" {
  name                = "asg-app"
  resource_group_name = var.resource_group_name
  location            = var.location
}

resource "azurerm_network_security_rule" "web_to_app" {
  source_application_security_group_ids      = [azurerm_application_security_group.web.id]
  destination_application_security_group_ids = [azurerm_application_security_group.app.id]
  # ← No IP ranges — add/remove VMs from ASG to control access
  
  access                    = "Allow"
  protocol                  = "Tcp"
  destination_port_range    = "8080"
  priority                  = 100
  direction                 = "Inbound"
  source_port_range         = "*"
}

# Assign NIC to ASG (Terraform):
resource "azurerm_network_interface_application_security_group_association" "web" {
  network_interface_id          = azurerm_network_interface.web.id
  application_security_group_id = azurerm_application_security_group.web.id
}
```

---

## Load Balancing

---

### ⚠️ How Azure Load Balancer, Application Gateway, and Front Door differ

```
AZURE LOAD BALANCER (L4):
  - TCP/UDP load balancing
  - No SSL termination
  - No path-based routing
  - Millisecond failover
  - Use: VM-to-VM, AKS services, database TCP
  - SKUs: Basic (no SLA), Standard (99.99% SLA)

APPLICATION GATEWAY (L7, regional):
  - HTTP/HTTPS load balancing
  - SSL termination / end-to-end SSL
  - URL path-based routing (/api → API pool, / → web pool)
  - WAF (OWASP rules, custom rules)
  - Cookie-based session affinity
  - Use: web apps in one region
  - SKUs: Standard_v2, WAF_v2

AZURE FRONT DOOR (L7, global):
  - Global HTTP/HTTPS load balancing (multi-region)
  - Anycast routing (closest POP)
  - WAF with global policies
  - CDN capabilities
  - Health probes across regions
  - Use: multi-region apps, global CDN, DDoS mitigation
  - SKUs: Standard, Premium

TRAFFIC MANAGER (DNS-based, global):
  - DNS-level routing (returns different IP based on routing method)
  - NOT a proxy — client connects directly to backend
  - Routing methods: Priority, Weighted, Performance (latency), Geographic
  - Use: failover between regions, multi-cloud routing
  - ⚠️ Does NOT terminate connections — just DNS routing
```

---

### ⚠️ How Application Gateway backend health probes work

```hcl
resource "azurerm_application_gateway" "main" {
  # Custom health probe:
  probe {
    name                = "api-health-probe"
    protocol            = "Https"
    host                = "api.myapp.com"        # or use pick_host_name_from_backend_http_settings
    path                = "/health"
    interval            = 30                     # seconds between probes
    timeout             = 20                     # probe timeout
    unhealthy_threshold = 3                      # consecutive failures before unhealthy
    
    match {
      body        = ""                           # check body contains this string
      status_code = ["200-399"]                  # valid HTTP status codes
    }
  }

  backend_http_settings {
    name                                = "api-https-settings"
    cookie_based_affinity               = "Disabled"
    port                                = 443
    protocol                            = "Https"
    request_timeout                     = 60
    probe_name                          = "api-health-probe"
    pick_host_name_from_backend_address = true   # use backend VM's hostname for SNI
  }
}
```

---

## VNet Peering — Advanced

---

### ⚠️ Why peered VNets cannot communicate without NSG allowance

```
VNet-A (10.0.0.0/16) peered to VNet-B (10.1.0.0/16)

Default behavior after peering:
  ✓ Routes exist (10.1.0.0/16 routes added to VNet-A subnets)
  ✗ NSGs on subnets in VNet-A may BLOCK traffic from VNet-B
  
NSG source for VNet-B traffic: "VirtualNetwork" service tag
  → Includes both local VNet AND all peered VNets

But if you have explicit rules:
  AllowHTTPS from "10.0.0.0/16" → only allows local VNet, NOT peered VNet
  Fix: Allow from "VirtualNetwork" service tag OR add VNet-B CIDR explicitly

# ⚠️ Common mistake: peering works "at network level" but app can't connect
# Root cause: NSG allows only the local VNet CIDR, not the peered CIDR
```

---

### ⚠️ How transitive peering does NOT work

```
VNet-A peered to Hub, Hub peered to VNet-B:
  VNet-A ←→ Hub    (peering exists)
  Hub    ←→ VNet-B (peering exists)
  VNet-A    VNet-B (NO direct routing — transitive peering doesn't exist)

For A to reach B: traffic must go through Hub's NVA (Azure Firewall, etc.)
  VNet-A → Hub Firewall → VNet-B

This is WHY Hub-Spoke topology uses Azure Firewall in the hub:
  - All spoke-to-spoke traffic routes through firewall
  - Firewall can filter/log inter-spoke traffic
  - Allows central policy enforcement
```

---

## Azure Firewall

---

### How Azure Firewall rule collection priorities work

```hcl
resource "azurerm_firewall_policy_rule_collection_group" "main" {
  name               = "DefaultRules"
  firewall_policy_id = azurerm_firewall_policy.main.id
  priority           = 100

  # Network rules (L4 — IP + port)
  network_rule_collection {
    name     = "AllowOutbound"
    priority = 100
    action   = "Allow"

    rule {
      name                  = "allow-dns"
      protocols             = ["UDP"]
      source_addresses      = ["10.0.0.0/8"]
      destination_addresses = ["168.63.129.16"]
      destination_ports     = ["53"]
    }
  }

  # Application rules (L7 — FQDN)
  application_rule_collection {
    name     = "AllowFQDN"
    priority = 200
    action   = "Allow"

    rule {
      name              = "allow-ubuntu-updates"
      source_addresses  = ["10.0.0.0/8"]
      destination_fqdns = [
        "*.ubuntu.com",
        "security.ubuntu.com",
        "*.azurecr.io",
        "login.microsoftonline.com"
      ]
      protocols {
        type = "Https"
        port = 443
      }
    }
  }

  # DNAT rules (expose services behind firewall)
  nat_rule_collection {
    name     = "DNAT-SSH"
    priority = 100
    action   = "Dnat"
    rule {
      name                = "ssh-to-jumpbox"
      protocols           = ["TCP"]
      source_addresses    = [var.admin_ip]
      destination_address = azurerm_public_ip.firewall.ip_address
      destination_ports   = ["22"]
      translated_address  = "10.0.1.10"
      translated_port     = "22"
    }
  }
}
```

---

## Bastion

---

### ⚠️ How Azure Bastion tiers differ

```
BASIC TIER:
  - Browser-based RDP/SSH only
  - No native RDP client support
  - No IP-based connection
  - 2 scale units (max 20 concurrent sessions)
  - Cannot be upgraded to Standard without recreation

STANDARD TIER:
  - Native RDP client (mstsc) via tunnel
  - Native SSH client support
  - IP-based connection (connect to VM by private IP)
  - Shareable links
  - Up to 50 scale units (hundreds of concurrent sessions)
  - Azure AD auth support

DEVELOPER TIER (preview):
  - Cheapest option
  - No dedicated infrastructure (shared)
  - Single VNet scope only
  - No customization

# ⚠️ AzureBastionSubnet requirements:
#   - Name MUST be: AzureBastionSubnet (exact, case-sensitive)
#   - Minimum size: /26 (64 IPs)
#   - No UDR attached (Bastion manages its own routing)
#   - No NSG required (but if present, specific rules needed)
```

---

*Next: `09_complex_troubleshooting.md`*
