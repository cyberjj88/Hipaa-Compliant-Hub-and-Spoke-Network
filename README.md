# Lab 06: HIPAA-Compliant Hub and Spoke Network

### Watch me do it here

https://www.loom.com/share/69bf590c506e442e94130923aba84deb

**Author:** Jair Smith
**Series:** Azure Cloud Security Series
**Lab Number:** 06 of ongoing curriculum
**Difficulty:** Intermediate to Advanced
**Estimated Time:** 4-5 Hours
**Estimated Cost:** ~$8-15/day while running (Azure Firewall is the primary cost driver at ~$1.25/hour)
**Terraform Version:** v1.5+
**Services:** Azure Firewall, VNet Peering, NSGs, Key Vault, Log Analytics, Defender for Cloud, Azure Bastion, Terraform

---

## Overview

Healthcare organisations that handle electronic Protected Health Information (ePHI) are legally required under HIPAA to implement specific technical safeguards: encryption in transit and at rest, audit controls that log all access, integrity controls, and transmission security. Violations carry fines of up to $1.9 million per violation category per year, and breaches require public disclosure that damages reputation and patient trust.

The **hub and spoke** topology is the standard pattern for meeting these requirements at scale. Instead of bolting security controls onto each workload, the hub provides centralised shared services (firewall inspection, audit logging, secret management, admin access) that every spoke inherits automatically. A new clinical application deployed into a spoke gets compliant network controls from day one.

This lab builds that pattern entirely with Terraform:

- A **hub VNet** with Azure Firewall, Azure Bastion, Log Analytics, Key Vault, and an audit storage account
- **Spoke 1** for clinical workloads that touch raw ePHI: isolated, no public IPs, egress only through the firewall
- **Spoke 2** for analytics on de-identified data: separate network, separate resource group, no direct path to Spoke 1
- All cross-spoke and internet-bound traffic forced through the firewall, where it can be inspected and logged

### Real-World Applications

- A hospital network separating clinical systems (EHR, imaging) from analytics and reporting
- A health insurer isolating claims processing from fraud analytics
- A pharmaceutical company separating clinical trial data from business intelligence
- A healthcare SaaS provider giving each customer tenant an isolated spoke while sharing hub security services

> **Scope note:** This lab implements the **technical network controls** relevant to HIPAA. A production HIPAA environment also requires Business Associate Agreements (BAAs), written policies, physical safeguards, workforce training, and organisational controls that are outside the scope of this lab.

---

## Architecture Overview

Spoke 1 and Spoke 2 are each peered to the Hub but **not to each other**. Cross-spoke traffic is denied at the NSG level and at the firewall. The only path between spokes is through the firewall. No spoke resource has a public IP address.

```
                              Internet
                                 ^
                                 | (only the firewall and Bastion hold public IPs)
                                 |
+------------------------------------------------------------------------------+
|  HUB   rg-hipaa-hub-[yourname]        vnet-hub  10.0.0.0/16                  |
|                                                                              |
|  +---------------------+  +---------------------+  +---------------------+   |
|  | AzureFirewallSubnet |  | AzureBastionSubnet  |  | GatewaySubnet       |   |
|  | 10.0.1.0/26         |  | 10.0.2.0/27         |  | 10.0.3.0/27         |   |
|  |                     |  |                     |  | (reserved, future   |   |
|  | Azure Firewall Std  |  | Azure Bastion Std   |  |  VPN gateway)       |   |
|  | + Firewall Policy   |  | admin access, no    |  +---------------------+   |
|  | + Public IP         |  | shared credentials  |                            |
|  +----------+----------+  +---------------------+                            |
|             |                                                                |
|  +----------+------------------------------------------------------+         |
|  | shared-services-subnet 10.0.4.0/24                               |         |
|  +------------------------------------------------------------------+         |
|                                                                              |
|  Key Vault (RBAC, purge protection, default Deny)                            |
|  Log Analytics Workspace (90-day retention)                                  |
|  Audit Storage Account (flow logs, soft delete, TLS 1.2)                     |
|  Defender for Cloud + HIPAA HITECH policy initiative                         |
+-----------------+----------------------------------+-------------------------+
                  | VNet Peering                     | VNet Peering
                  | (forwarded traffic allowed)      | (forwarded traffic allowed)
                  v                                  v
+-------------------------------------+  +-------------------------------------+
| SPOKE 1  rg-hipaa-spoke1-[yourname] |  | SPOKE 2  rg-hipaa-spoke2-[yourname] |
| Clinical ePHI                       |  | Analytics (de-identified)           |
| vnet-spoke1  10.1.0.0/16            |  | vnet-spoke2  10.2.0.0/16            |
|                                     |  |                                     |
| app-subnet   10.1.1.0/24  + NSG     |  | analytics-subnet 10.2.1.0/24 + NSG  |
| data-subnet  10.1.2.0/24  + NSG     |  | data-subnet      10.2.2.0/24 + NSG  |
|                                     |  |                                     |
| UDR: 0.0.0.0/0 -> Firewall IP       |  | UDR: 0.0.0.0/0 -> Firewall IP       |
+-------------------------------------+  +-------------------------------------+
        X------------------------------------------X
          NO direct peering. NSG deny rules and
          firewall deny rules block spoke-to-spoke.

Traffic rules:
  Spoke egress to internet  --> UDR --> Azure Firewall --> allow-listed FQDNs only
  Spoke 1 <--> Spoke 2      --> blocked (NSG deny + firewall deny + no peering)
  Admin access to spoke VMs --> Azure Bastion in hub (NSG allows hub range only)
  All logs                  --> Log Analytics (diagnostics) + Storage (flow logs)
```

---

## HIPAA Technical Safeguards Mapping

HIPAA section 164.312 defines the technical safeguards for ePHI. The table maps each requirement to the Azure control and states honestly whether this lab's Terraform actually deploys it. Being precise here matters. In an audit or an interview, claiming a control that is not deployed is worse than not claiming it.

| HIPAA Requirement | Azure Control | In This Lab's Terraform? |
|-------------------|---------------|--------------------------|
| **Access Control** (164.312(a)(1)): unique user ID, automatic logoff, encryption | Azure AD RBAC, Bastion for admin access (no shared credentials), Key Vault for secrets | Yes: Bastion, Key Vault, RBAC role assignment |
| **Audit Controls** (164.312(b)): record and examine access | Log Analytics workspace, firewall diagnostics, NSG flow logs, 90-day retention | Partial: workspace, firewall diagnostics, and 3 NSG flow logs deployed (see Security Review Notes) |
| **Integrity** (164.312(c)(1)): protect ePHI from improper alteration or destruction | Soft delete on Key Vault and Storage, immutable storage, SQL TDE | Partial: soft delete deployed. Immutable storage and SQL TDE are not in this code |
| **Transmission Security** (164.312(e)(1)): guard against unauthorised access in transit | TLS 1.2 minimum, no public data endpoints, private endpoints for Key Vault and SQL | Partial: TLS 1.2, HTTPS-only, and Key Vault default Deny deployed. Private endpoints are not in this code |
| **Encryption** (164.312(a)(2)(iv), (e)(2)(ii)) | Customer-managed keys in Key Vault, TDE, Storage Service Encryption, HTTPS-only | Partial: Storage encryption and HTTPS-only deployed. CMK and TDE are not in this code |
| **Network Segmentation** (addressable) | Hub and spoke, NSG on every subnet, firewall inspection, no spoke-to-spoke path | Yes |
| **Threat Detection** (addressable) | Defender for Cloud with HIPAA built-in initiative | Yes |

---

## What Gets Built

```
Three Resource Groups:
|-- rg-hipaa-hub-[yourname]             Shared services
|   |-- vnet-hub-[yourname]             10.0.0.0/16
|   |   |-- AzureFirewallSubnet         10.0.1.0/26
|   |   |-- AzureBastionSubnet          10.0.2.0/27
|   |   |-- GatewaySubnet               10.0.3.0/27
|   |   +-- shared-services-subnet      10.0.4.0/24
|   |-- Azure Firewall (Standard) + Public IP + Firewall Policy
|   |-- Azure Bastion (Standard) + Public IP
|   |-- Key Vault (RBAC, purge protection, default Deny)
|   |-- Log Analytics Workspace (90-day retention)
|   |-- Storage Account (audit logs + flow logs)
|   |-- Network Watcher
|   +-- Defender for Cloud + HIPAA policy initiative
|
|-- rg-hipaa-spoke1-[yourname]          Clinical ePHI workloads
|   |-- vnet-spoke1-[yourname]          10.1.0.0/16
|   |   |-- app-subnet                  10.1.1.0/24 + NSG
|   |   +-- data-subnet                 10.1.2.0/24 + NSG
|   |-- VNet Peering to Hub
|   +-- UDR: 0.0.0.0/0 -> Azure Firewall private IP
|
+-- rg-hipaa-spoke2-[yourname]          Analytics (de-identified)
    |-- vnet-spoke2-[yourname]          10.2.0.0/16
    |   |-- analytics-subnet            10.2.1.0/24 + NSG
    |   +-- data-subnet                 10.2.2.0/24 + NSG
    |-- VNet Peering to Hub
    +-- UDR: 0.0.0.0/0 -> Azure Firewall private IP
```

---

## Prerequisites

| Requirement | How to Verify |
|-------------|---------------|
| Azure CLI installed and authenticated | `az account show` |
| Terraform v1.5+ | `terraform -version` |
| Active Azure subscription | `az account list --output table` |
| Owner, or Contributor plus User Access Administrator, on the subscription | `az role assignment list --assignee $(az account show --query user.name -o tsv)` |

> **Cost warning:** Azure Firewall costs approximately $1.25/hour (about $30/day) and Bastion Standard adds more. Destroy the deployment when you are not actively using it. The lab is designed to be torn down and redeployed quickly with `terraform destroy` and `terraform apply`.

---

## Step-by-Step Instructions

### Part 1: Project Structure

Create the project directory and the Terraform files.

**Mac / Linux**

```bash
mkdir -p ~/repos/hipaa-hub-spoke && cd ~/repos/hipaa-hub-spoke
touch main.tf variables.tf outputs.tf terraform.tfvars
echo "terraform.tfvars" >> .gitignore
echo "*.tfstate" >> .gitignore
echo "*.tfstate.backup" >> .gitignore
echo ".terraform/" >> .gitignore
echo "*.tfplan" >> .gitignore
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\repos\hipaa-hub-spoke" | Out-Null
cd "$HOME\repos\hipaa-hub-spoke"
New-Item -ItemType File main.tf, variables.tf, outputs.tf, terraform.tfvars
@("terraform.tfvars","*.tfstate","*.tfstate.backup",".terraform/","*.tfplan") | Set-Content .gitignore
```

> **Why these .gitignore entries?** State files can contain secrets in plain text, and `terraform.tfvars` often holds environment-specific values. Neither belongs in a public GitHub repo. One deliberate change from the original lab: `.terraform.lock.hcl` is **not** ignored here. HashiCorp recommends committing the lock file so every engineer and pipeline uses the same provider versions.

---

### Part 2: Write variables.tf

```hcl
variable "yourname" {
  description = "Your name suffix for all resource names. Lowercase, no spaces."
  type        = string
}

variable "location" {
  description = "Azure region for all resources."
  type        = string
  default     = "eastus2"
}

variable "tags" {
  description = "Tags applied to all resources."
  type        = map(string)
  default = {
    project     = "hipaa-hub-spoke"
    environment = "lab"
    managed_by  = "terraform"
    compliance  = "hipaa"
  }
}

# Hub address space
variable "hub_address_space" {
  type    = string
  default = "10.0.0.0/16"
}

variable "hub_firewall_subnet" {
  type    = string
  default = "10.0.1.0/26"
}

variable "hub_bastion_subnet" {
  type    = string
  default = "10.0.2.0/27"
}

variable "hub_gateway_subnet" {
  type    = string
  default = "10.0.3.0/27"
}

variable "hub_shared_subnet" {
  type    = string
  default = "10.0.4.0/24"
}

# Spoke 1 address space - clinical ePHI
variable "spoke1_address_space" {
  type    = string
  default = "10.1.0.0/16"
}

variable "spoke1_app_subnet" {
  type    = string
  default = "10.1.1.0/24"
}

variable "spoke1_data_subnet" {
  type    = string
  default = "10.1.2.0/24"
}

# Spoke 2 address space - analytics
variable "spoke2_address_space" {
  type    = string
  default = "10.2.0.0/16"
}

variable "spoke2_app_subnet" {
  type    = string
  default = "10.2.1.0/24"
}

variable "spoke2_data_subnet" {
  type    = string
  default = "10.2.2.0/24"
}
```

> **Formatting note:** Each variable block is written across multiple lines. HCL does not allow multiple arguments inside a single-line block, so a one-line `variable "x" { type = string default = "..." }` fails with an "Invalid single-argument block definition" error.

---

### Part 3: Write terraform.tfvars

```hcl
yourname = "jsmith"
location = "eastus2"
```

> **Naming limits:** The storage account name is `sthipaaaudit` plus your name, and storage account names must be 3-24 characters, lowercase letters and digits only. That leaves **12 characters** for `yourname`. Key Vault names are limited to 24 characters and must be globally unique.

---

### Part 4: Write main.tf

Paste each section into `main.tf` in order.

#### Provider

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy    = true
      recover_soft_deleted_key_vaults = true
    }
  }
}

data "azurerm_client_config" "current" {}
```

#### Resource Groups

```hcl
# -- Resource Groups ---------------------------------------------------
resource "azurerm_resource_group" "hub" {
  name     = "rg-hipaa-hub-${var.yourname}"
  location = var.location
  tags     = var.tags
}

resource "azurerm_resource_group" "spoke1" {
  name     = "rg-hipaa-spoke1-${var.yourname}"
  location = var.location
  tags     = var.tags
}

resource "azurerm_resource_group" "spoke2" {
  name     = "rg-hipaa-spoke2-${var.yourname}"
  location = var.location
  tags     = var.tags
}
```

#### Log Analytics Workspace: Centralised Audit Logging

90-day retention supports the HIPAA audit control requirement (164.312(b)). All hub and spoke resources ship diagnostic logs here.

```hcl
# -- Log Analytics Workspace -------------------------------------------
# HIPAA requires audit logs be retained and protected.
# 90 days is the minimum recommended; production should be 365+.
resource "azurerm_log_analytics_workspace" "hub" {
  name                = "law-hipaa-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  sku                 = "PerGB2018"
  retention_in_days   = 90
  tags                = var.tags
}
```

#### Storage Account: Audit Log Archive

Stores raw NSG flow logs. TLS 1.2 minimum and HTTPS-only are transmission security controls.

```hcl
# -- Storage Account for audit log archive -----------------------------
resource "azurerm_storage_account" "audit" {
  name                       = "sthipaaaudit${var.yourname}"
  resource_group_name        = azurerm_resource_group.hub.name
  location                   = azurerm_resource_group.hub.location
  account_tier               = "Standard"
  account_replication_type   = "LRS"
  min_tls_version            = "TLS1_2"
  https_traffic_only_enabled = true

  # Soft delete - prevents accidental or malicious deletion of audit logs
  blob_properties {
    delete_retention_policy {
      days = 90
    }
  }

  tags = var.tags
}
```

#### Key Vault: Secret and Key Management

RBAC authorization, soft delete, and purge protection ensure keys cannot be accidentally or maliciously destroyed.

```hcl
# -- Key Vault ---------------------------------------------------------
resource "azurerm_key_vault" "hub" {
  name                       = "kv-hipaa-${var.yourname}"
  location                   = azurerm_resource_group.hub.location
  resource_group_name        = azurerm_resource_group.hub.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  enable_rbac_authorization  = true
  soft_delete_retention_days = 90
  purge_protection_enabled   = true

  # Deny all public network access - HIPAA transmission security
  network_acls {
    default_action = "Deny"
    bypass         = "AzureServices"
  }

  tags = var.tags
}

# Grant your account Key Vault Administrator
resource "azurerm_role_assignment" "kv_admin" {
  scope                = azurerm_key_vault.hub.id
  role_definition_name = "Key Vault Administrator"
  principal_id         = data.azurerm_client_config.current.object_id
}
```

#### Hub VNet and Subnets

```hcl
# -- Hub VNet ----------------------------------------------------------
resource "azurerm_virtual_network" "hub" {
  name                = "vnet-hub-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  address_space       = [var.hub_address_space]
  tags                = var.tags
}

# AzureFirewallSubnet - name must be exactly this, minimum /26
resource "azurerm_subnet" "hub_firewall" {
  name                 = "AzureFirewallSubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.hub_firewall_subnet]
}

# AzureBastionSubnet - name must be exactly this, minimum /27
resource "azurerm_subnet" "hub_bastion" {
  name                 = "AzureBastionSubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.hub_bastion_subnet]
}

resource "azurerm_subnet" "hub_gateway" {
  name                 = "GatewaySubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.hub_gateway_subnet]
}

resource "azurerm_subnet" "hub_shared" {
  name                 = "shared-services-subnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = [var.hub_shared_subnet]
}
```

#### Azure Firewall

The firewall is the inspection point for all spoke egress and cross-spoke traffic. Diagnostic settings ship firewall logs to Log Analytics.

```hcl
# -- Azure Firewall ----------------------------------------------------
resource "azurerm_public_ip" "firewall" {
  name                = "pip-firewall-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = var.tags
}

resource "azurerm_firewall" "hub" {
  name                = "fw-hipaa-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  sku_name            = "AZFW_VNet"
  sku_tier            = "Standard"
  tags                = var.tags

  ip_configuration {
    name                 = "configuration"
    subnet_id            = azurerm_subnet.hub_firewall.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }
}

# Firewall diagnostic settings - ship all logs to Log Analytics
resource "azurerm_monitor_diagnostic_setting" "firewall" {
  name                       = "diag-firewall"
  target_resource_id         = azurerm_firewall.hub.id
  log_analytics_workspace_id = azurerm_log_analytics_workspace.hub.id

  enabled_log { category = "AzureFirewallApplicationRule" }
  enabled_log { category = "AzureFirewallNetworkRule" }
  enabled_log { category = "AzureFirewallDnsProxy" }

  metric {
    category = "AllMetrics"
    enabled  = true
  }
}

# Firewall Policy - Application rules allowing HTTPS egress
resource "azurerm_firewall_policy" "hub" {
  name                = "fwpol-hipaa-${var.yourname}"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  sku                 = "Standard"
  tags                = var.tags
}

resource "azurerm_firewall_policy_rule_collection_group" "main" {
  name               = "rcg-hipaa"
  firewall_policy_id = azurerm_firewall_policy.hub.id
  priority           = 100

  # Allow HTTPS egress to Azure services only
  application_rule_collection {
    name     = "allow-azure-services"
    priority = 100
    action   = "Allow"

    rule {
      name              = "allow-azure-monitor"
      source_addresses  = ["10.1.0.0/16", "10.2.0.0/16"]
      destination_fqdns = ["*.ods.opinsights.azure.com", "*.oms.opinsights.azure.com", "*.monitoring.azure.com"]
      protocols {
        type = "Https"
        port = 443
      }
    }

    rule {
      name              = "allow-azure-updates"
      source_addresses  = ["10.1.0.0/16", "10.2.0.0/16"]
      destination_fqdns = ["*.windowsupdate.microsoft.com", "*.update.microsoft.com"]
      protocols {
        type = "Https"
        port = 443
      }
    }
  }

  # Block spoke-to-spoke traffic in both directions
  network_rule_collection {
    name     = "deny-spoke-to-spoke"
    priority = 200
    action   = "Deny"

    rule {
      name                  = "deny-spoke1-to-spoke2"
      source_addresses      = ["10.1.0.0/16"]
      destination_addresses = ["10.2.0.0/16"]
      protocols             = ["Any"]
      destination_ports     = ["*"]
    }

    rule {
      name                  = "deny-spoke2-to-spoke1"
      source_addresses      = ["10.2.0.0/16"]
      destination_addresses = ["10.1.0.0/16"]
      protocols             = ["Any"]
      destination_ports     = ["*"]
    }
  }
}
```

> **Read this before moving on:** In this code the firewall resource does not reference the policy. Without a `firewall_policy_id`, the policy and its rule collections exist in Azure but are **not attached to the firewall, so none of the rules are enforced**. See Security Review Notes (item 1) for the one-line fix.

#### Azure Bastion

Bastion provides admin access to spoke VMs without public IPs. Sessions are proxied through an authenticated portal session and logged.

```hcl
# -- Azure Bastion -----------------------------------------------------
resource "azurerm_public_ip" "bastion" {
  name                = "pip-bastion-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = var.tags
}

resource "azurerm_bastion_host" "hub" {
  name                = "bastion-hipaa-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  sku                 = "Standard"
  tags                = var.tags

  ip_configuration {
    name                 = "configuration"
    subnet_id            = azurerm_subnet.hub_bastion.id
    public_ip_address_id = azurerm_public_ip.bastion.id
  }
}
```

#### Spoke 1: Clinical ePHI Network

Spoke 1 hosts workloads that handle raw ePHI. The UDR forces all egress through the firewall. NSGs deny internet and cross-spoke traffic.

```hcl
# -- Spoke 1 VNet ------------------------------------------------------
resource "azurerm_virtual_network" "spoke1" {
  name                = "vnet-spoke1-${var.yourname}"
  location            = azurerm_resource_group.spoke1.location
  resource_group_name = azurerm_resource_group.spoke1.name
  address_space       = [var.spoke1_address_space]
  tags                = var.tags
}

# NSG - Spoke 1 App Subnet
resource "azurerm_network_security_group" "spoke1_app" {
  name                = "nsg-spoke1-app-${var.yourname}"
  location            = azurerm_resource_group.spoke1.location
  resource_group_name = azurerm_resource_group.spoke1.name
  tags                = var.tags

  # Allow management from hub (Bastion)
  security_rule {
    name                       = "allow-hub-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["22", "3389"]
    source_address_prefix      = var.hub_address_space
    destination_address_prefix = "*"
  }

  # Deny all direct internet inbound
  security_rule {
    name                       = "deny-internet-inbound"
    priority                   = 4000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "Internet"
    destination_address_prefix = "*"
  }

  # Deny cross-spoke traffic (belt-and-suspenders with firewall rule)
  security_rule {
    name                       = "deny-spoke2-inbound"
    priority                   = 3000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = var.spoke2_address_space
    destination_address_prefix = "*"
  }
}

resource "azurerm_subnet" "spoke1_app" {
  name                 = "app-subnet"
  resource_group_name  = azurerm_resource_group.spoke1.name
  virtual_network_name = azurerm_virtual_network.spoke1.name
  address_prefixes     = [var.spoke1_app_subnet]
}

resource "azurerm_subnet_network_security_group_association" "spoke1_app" {
  subnet_id                 = azurerm_subnet.spoke1_app.id
  network_security_group_id = azurerm_network_security_group.spoke1_app.id
}

resource "azurerm_network_security_group" "spoke1_data" {
  name                = "nsg-spoke1-data-${var.yourname}"
  location            = azurerm_resource_group.spoke1.location
  resource_group_name = azurerm_resource_group.spoke1.name
  tags                = var.tags

  # Only allow inbound from spoke1 app subnet - data tier isolation
  security_rule {
    name                       = "allow-spoke1-app-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["1433", "443"]
    source_address_prefix      = var.spoke1_app_subnet
    destination_address_prefix = "*"
  }

  # Deny everything else - ePHI data tier is maximally locked down
  security_rule {
    name                       = "deny-all-other-inbound"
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

resource "azurerm_subnet" "spoke1_data" {
  name                 = "data-subnet"
  resource_group_name  = azurerm_resource_group.spoke1.name
  virtual_network_name = azurerm_virtual_network.spoke1.name
  address_prefixes     = [var.spoke1_data_subnet]
}

resource "azurerm_subnet_network_security_group_association" "spoke1_data" {
  subnet_id                 = azurerm_subnet.spoke1_data.id
  network_security_group_id = azurerm_network_security_group.spoke1_data.id
}

# UDR - force all egress through Azure Firewall
resource "azurerm_route_table" "spoke1" {
  name                          = "rt-spoke1-${var.yourname}"
  location                      = azurerm_resource_group.spoke1.location
  resource_group_name           = azurerm_resource_group.spoke1.name
  disable_bgp_route_propagation = true
  tags                          = var.tags

  route {
    name                   = "force-internet-via-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = azurerm_firewall.hub.ip_configuration[0].private_ip_address
  }
}

resource "azurerm_subnet_route_table_association" "spoke1_app" {
  subnet_id      = azurerm_subnet.spoke1_app.id
  route_table_id = azurerm_route_table.spoke1.id
}

resource "azurerm_subnet_route_table_association" "spoke1_data" {
  subnet_id      = azurerm_subnet.spoke1_data.id
  route_table_id = azurerm_route_table.spoke1.id
}
```

#### Spoke 2: Analytics Network

Spoke 2 mirrors the NSG and UDR pattern of Spoke 1 but stays completely separate.

```hcl
# -- Spoke 2 VNet ------------------------------------------------------
resource "azurerm_virtual_network" "spoke2" {
  name                = "vnet-spoke2-${var.yourname}"
  location            = azurerm_resource_group.spoke2.location
  resource_group_name = azurerm_resource_group.spoke2.name
  address_space       = [var.spoke2_address_space]
  tags                = var.tags
}

resource "azurerm_network_security_group" "spoke2_app" {
  name                = "nsg-spoke2-app-${var.yourname}"
  location            = azurerm_resource_group.spoke2.location
  resource_group_name = azurerm_resource_group.spoke2.name
  tags                = var.tags

  security_rule {
    name                       = "allow-hub-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["22", "3389"]
    source_address_prefix      = var.hub_address_space
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "deny-internet-inbound"
    priority                   = 4000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "Internet"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "deny-spoke1-inbound"
    priority                   = 3000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = var.spoke1_address_space
    destination_address_prefix = "*"
  }
}

resource "azurerm_subnet" "spoke2_app" {
  name                 = "analytics-subnet"
  resource_group_name  = azurerm_resource_group.spoke2.name
  virtual_network_name = azurerm_virtual_network.spoke2.name
  address_prefixes     = [var.spoke2_app_subnet]
}

resource "azurerm_subnet_network_security_group_association" "spoke2_app" {
  subnet_id                 = azurerm_subnet.spoke2_app.id
  network_security_group_id = azurerm_network_security_group.spoke2_app.id
}

resource "azurerm_network_security_group" "spoke2_data" {
  name                = "nsg-spoke2-data-${var.yourname}"
  location            = azurerm_resource_group.spoke2.location
  resource_group_name = azurerm_resource_group.spoke2.name
  tags                = var.tags

  security_rule {
    name                       = "allow-spoke2-app-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["1433", "443"]
    source_address_prefix      = var.spoke2_app_subnet
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "deny-all-other-inbound"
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

resource "azurerm_subnet" "spoke2_data" {
  name                 = "data-subnet"
  resource_group_name  = azurerm_resource_group.spoke2.name
  virtual_network_name = azurerm_virtual_network.spoke2.name
  address_prefixes     = [var.spoke2_data_subnet]
}

resource "azurerm_subnet_network_security_group_association" "spoke2_data" {
  subnet_id                 = azurerm_subnet.spoke2_data.id
  network_security_group_id = azurerm_network_security_group.spoke2_data.id
}

# UDR - Spoke 2
resource "azurerm_route_table" "spoke2" {
  name                          = "rt-spoke2-${var.yourname}"
  location                      = azurerm_resource_group.spoke2.location
  resource_group_name           = azurerm_resource_group.spoke2.name
  disable_bgp_route_propagation = true
  tags                          = var.tags

  route {
    name                   = "force-internet-via-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = azurerm_firewall.hub.ip_configuration[0].private_ip_address
  }
}

resource "azurerm_subnet_route_table_association" "spoke2_app" {
  subnet_id      = azurerm_subnet.spoke2_app.id
  route_table_id = azurerm_route_table.spoke2.id
}

resource "azurerm_subnet_route_table_association" "spoke2_data" {
  subnet_id      = azurerm_subnet.spoke2_data.id
  route_table_id = azurerm_route_table.spoke2.id
}
```

#### VNet Peering: Hub to Both Spokes

Peering is bidirectional, so each link needs a resource on both sides. `allow_forwarded_traffic` lets traffic that the firewall forwards cross the peering.

```hcl
# -- VNet Peering: Hub <-> Spoke 1 -------------------------------------
resource "azurerm_virtual_network_peering" "hub_to_spoke1" {
  name                         = "peer-hub-to-spoke1"
  resource_group_name          = azurerm_resource_group.hub.name
  virtual_network_name         = azurerm_virtual_network.hub.name
  remote_virtual_network_id    = azurerm_virtual_network.spoke1.id
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true
  allow_virtual_network_access = true
}

resource "azurerm_virtual_network_peering" "spoke1_to_hub" {
  name                         = "peer-spoke1-to-hub"
  resource_group_name          = azurerm_resource_group.spoke1.name
  virtual_network_name         = azurerm_virtual_network.spoke1.name
  remote_virtual_network_id    = azurerm_virtual_network.hub.id
  allow_forwarded_traffic      = true
  use_remote_gateways          = false
  allow_virtual_network_access = true
}

# -- VNet Peering: Hub <-> Spoke 2 -------------------------------------
resource "azurerm_virtual_network_peering" "hub_to_spoke2" {
  name                         = "peer-hub-to-spoke2"
  resource_group_name          = azurerm_resource_group.hub.name
  virtual_network_name         = azurerm_virtual_network.hub.name
  remote_virtual_network_id    = azurerm_virtual_network.spoke2.id
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true
  allow_virtual_network_access = true
}

resource "azurerm_virtual_network_peering" "spoke2_to_hub" {
  name                         = "peer-spoke2-to-hub"
  resource_group_name          = azurerm_resource_group.spoke2.name
  virtual_network_name         = azurerm_virtual_network.spoke2.name
  remote_virtual_network_id    = azurerm_virtual_network.hub.id
  allow_forwarded_traffic      = true
  use_remote_gateways          = false
  allow_virtual_network_access = true
}
```

#### Microsoft Defender for Cloud: HIPAA Policy Initiative

Defender for Cloud with a HIPAA built-in initiative continuously assesses resources against HIPAA-aligned controls and reports compliance status.

```hcl
# -- Defender for Cloud ------------------------------------------------
resource "azurerm_security_center_subscription_pricing" "defender_servers" {
  tier          = "Standard"
  resource_type = "VirtualMachines"
}

resource "azurerm_security_center_subscription_pricing" "defender_storage" {
  tier          = "Standard"
  resource_type = "StorageAccounts"
}

resource "azurerm_security_center_subscription_pricing" "defender_keyvault" {
  tier          = "Standard"
  resource_type = "KeyVaults"
}

# Assign the HIPAA built-in policy initiative to the subscription
resource "azurerm_subscription_policy_assignment" "hipaa" {
  name                 = "hipaa-hitech"
  display_name         = "HIPAA HITECH"
  policy_definition_id = "/providers/Microsoft.Authorization/policySetDefinitions/a169a624-5599-4385-a696-c8d643089fab"
  subscription_id      = "/subscriptions/${data.azurerm_client_config.current.subscription_id}"
  location             = var.location

  identity {
    type = "SystemAssigned"
  }
}
```

#### NSG Flow Logs: Network Audit Trail

NSG flow logs capture accepted and denied traffic and ship it to the audit storage account.

```hcl
# -- NSG Flow Logs -----------------------------------------------------
# Requires Network Watcher in the same region
resource "azurerm_network_watcher" "main" {
  name                = "nw-hipaa-${var.yourname}"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name
  tags                = var.tags
}

resource "azurerm_network_watcher_flow_log" "spoke1_app" {
  name                      = "flowlog-spoke1-app"
  network_watcher_name      = azurerm_network_watcher.main.name
  resource_group_name       = azurerm_resource_group.hub.name
  network_security_group_id = azurerm_network_security_group.spoke1_app.id
  storage_account_id        = azurerm_storage_account.audit.id
  enabled                   = true
  version                   = 2

  retention_policy {
    enabled = true
    days    = 90
  }

  traffic_analytics {
    enabled               = true
    workspace_id          = azurerm_log_analytics_workspace.hub.workspace_id
    workspace_region      = azurerm_log_analytics_workspace.hub.location
    workspace_resource_id = azurerm_log_analytics_workspace.hub.id
    interval_in_minutes   = 10
  }
}

resource "azurerm_network_watcher_flow_log" "spoke1_data" {
  name                      = "flowlog-spoke1-data"
  network_watcher_name      = azurerm_network_watcher.main.name
  resource_group_name       = azurerm_resource_group.hub.name
  network_security_group_id = azurerm_network_security_group.spoke1_data.id
  storage_account_id        = azurerm_storage_account.audit.id
  enabled                   = true
  version                   = 2

  retention_policy {
    enabled = true
    days    = 90
  }

  traffic_analytics {
    enabled               = true
    workspace_id          = azurerm_log_analytics_workspace.hub.workspace_id
    workspace_region      = azurerm_log_analytics_workspace.hub.location
    workspace_resource_id = azurerm_log_analytics_workspace.hub.id
    interval_in_minutes   = 10
  }
}

resource "azurerm_network_watcher_flow_log" "spoke2_app" {
  name                      = "flowlog-spoke2-app"
  network_watcher_name      = azurerm_network_watcher.main.name
  resource_group_name       = azurerm_resource_group.hub.name
  network_security_group_id = azurerm_network_security_group.spoke2_app.id
  storage_account_id        = azurerm_storage_account.audit.id
  enabled                   = true
  version                   = 2

  retention_policy {
    enabled = true
    days    = 90
  }

  traffic_analytics {
    enabled               = true
    workspace_id          = azurerm_log_analytics_workspace.hub.workspace_id
    workspace_region      = azurerm_log_analytics_workspace.hub.location
    workspace_resource_id = azurerm_log_analytics_workspace.hub.id
    interval_in_minutes   = 10
  }
}
```

---

### Part 5: Write outputs.tf

```hcl
output "hub_vnet_id" {
  value = azurerm_virtual_network.hub.id
}

output "spoke1_vnet_id" {
  value = azurerm_virtual_network.spoke1.id
}

output "spoke2_vnet_id" {
  value = azurerm_virtual_network.spoke2.id
}

output "firewall_private_ip" {
  value       = azurerm_firewall.hub.ip_configuration[0].private_ip_address
  description = "Private IP of the Azure Firewall - UDRs in both spokes point here"
}

output "firewall_public_ip" {
  value = azurerm_public_ip.firewall.ip_address
}

output "bastion_name" {
  value = azurerm_bastion_host.hub.name
}

output "key_vault_uri" {
  value = azurerm_key_vault.hub.vault_uri
}

output "log_analytics_workspace_id" {
  value = azurerm_log_analytics_workspace.hub.id
}

output "hub_resource_group" {
  value = azurerm_resource_group.hub.name
}

output "spoke1_resource_group" {
  value = azurerm_resource_group.spoke1.name
}

output "spoke2_resource_group" {
  value = azurerm_resource_group.spoke2.name
}
```

---

### Part 6: Deploy

```bash
az login
terraform init
terraform plan
terraform apply
```

- Azure Firewall takes **8-12 minutes** to provision. Total apply time is roughly **15-20 minutes**.
- Expect approximately **35-40 resources** to be added across the three resource groups.
- If apply fails partway through, run `terraform apply` again. Terraform picks up where it left off.

> **Always read the plan.** With this many resources, `terraform plan` is your safety net. Confirm the three resource groups, one firewall, one Bastion, and the four peerings appear before you type `yes`.

---

## Verification Checklist

| Check | What to Confirm |
|-------|-----------------|
| Three resource groups | rg-hipaa-hub, rg-hipaa-spoke1, rg-hipaa-spoke2 all visible in the portal |
| Hub VNet subnets | Four subnets: AzureFirewallSubnet, AzureBastionSubnet, GatewaySubnet, shared-services-subnet |
| Azure Firewall running | fw-hipaa-[yourname] shows Running |
| VNet peering active | Hub VNet then Peerings shows both spoke peerings as Connected |
| UDR applied to spokes | Both spoke route tables show a 0.0.0.0/0 route pointing to the firewall private IP |
| NSGs attached | All four spoke subnets have an NSG attached (check Subnet settings) |
| NSG flow logs enabled | The three NSGs listed in the code have flow logs pointing to the audit storage account (see Security Review Notes, item 3) |
| Key Vault locked down | kv-hipaa-[yourname] shows public access restricted (default action Deny) |
| Log Analytics receiving data | Hub resources appear within 5-10 minutes |
| HIPAA policy assigned | Policy then Compliance: HIPAA HITECH initiative shows as assigned |
| Defender enabled | Defender for Cloud then Environment settings shows Standard tier on VMs, Storage, Key Vaults |

---

## Validate Network Isolation

These CLI commands confirm the key security properties without needing any VMs in the spokes.

**Confirm UDRs point at the firewall**

```bash
# Get firewall private IP
terraform output firewall_private_ip

# Check spoke 1 route table
az network route-table show \
  --name rt-spoke1-[yourname] \
  --resource-group rg-hipaa-spoke1-[yourname] \
  --query "routes[].{Name:name, Prefix:addressPrefix, NextHop:nextHopIpAddress}" \
  --output table

# Expected: 0.0.0.0/0 -> [firewall private IP]
```

**Confirm VNet peering is connected**

```bash
az network vnet peering list \
  --resource-group rg-hipaa-hub-[yourname] \
  --vnet-name vnet-hub-[yourname] \
  --query "[].{Name:name, State:peeringState}" \
  --output table

# Expected: both peerings show Connected
```

**Confirm NSGs block direct internet inbound**

```bash
az network nsg show \
  --name nsg-spoke1-app-[yourname] \
  --resource-group rg-hipaa-spoke1-[yourname] \
  --query "securityRules[].{Name:name, Priority:priority, Access:access, Direction:direction, Source:sourceAddressPrefix}" \
  --output table

# Expected: deny-internet-inbound at priority 4000, Access=Deny, Source=Internet
# Expected: deny-spoke2-inbound at priority 3000, Access=Deny
```

**Confirm Key Vault public access is denied by default**

```bash
az keyvault show \
  --name kv-hipaa-[yourname] \
  --query "properties.networkAcls.defaultAction" \
  --output tsv

# Expected: Deny
```

**Confirm the firewall actually has its policy attached** (this catches the gap described in Security Review Notes, item 1)

```bash
az network firewall show \
  --name fw-hipaa-[yourname] \
  --resource-group rg-hipaa-hub-[yourname] \
  --query "firewallPolicy.id" \
  --output tsv

# Expected: a resource ID ending in fwpol-hipaa-[yourname]
# If this prints nothing, the rules are NOT being enforced.
```

**Query firewall logs in Log Analytics**

Open your Log Analytics workspace, click **Logs**, and run:

```kusto
AzureDiagnostics
| where ResourceType == "AZUREFIREWALLS"
| where TimeGenerated > ago(1h)
| project TimeGenerated, msg_s, Protocol_s, SourceIP_s, DestinationIP_s, Action_s
| order by TimeGenerated desc
| take 50
```

---

## Troubleshooting

| Issue | Cause | Resolution |
|-------|-------|------------|
| Azure Firewall fails to create | AzureFirewallSubnet name is wrong or prefix is smaller than /26 | Subnet name must be exactly `AzureFirewallSubnet`, with a prefix of /26 or larger |
| VNet peering fails with RemoteVnetNotFound | Spoke VNet not fully created when peering runs | Add `depends_on = [azurerm_virtual_network.spoke1]` to the peering resource |
| NSG flow logs fail with NetworkWatcherNotFound | Network Watcher not yet created or in the wrong region | Ensure the Network Watcher region matches the NSG region and deploy it first |
| HIPAA policy assignment fails with insufficient privileges | Account lacks Policy Contributor or Owner on the subscription | `az role assignment create --role "Owner" --assignee [your-upn] --scope /subscriptions/[sub-id]` |
| Key Vault purge error on redeploy | Vault is in soft-delete state from a previous destroy | `az keyvault purge --name kv-hipaa-[yourname]`, then re-apply |
| Spoke VMs cannot reach the internet after deploy | UDR is applied but firewall rules do not allow the destination | Add the destination FQDN to the `allow-azure-services` application rule collection |
| `terraform apply` times out on the firewall | Firewall provisioning can take 12+ minutes | Re-run `terraform apply`. It resumes from where it stopped |
| Storage account name rejected | Name exceeds 24 characters or contains invalid characters | Shorten `yourname` to 12 characters or fewer, lowercase letters and digits only |
| Cannot create secrets or keys in Key Vault later | Vault default action is Deny, so your own IP is blocked from the data plane | Add your client IP to `network_acls.ip_rules`, or manage secrets from inside the VNet through a private endpoint |

---

## Security Review Notes

Reviewing this build the way I would review a client's HIPAA network design, here is what I would flag before calling it production-ready. None of these stop the lab from deploying. Every one of them matters for a real ePHI environment.

**1. The firewall policy is not attached to the firewall (high impact)**

*What I see:* `azurerm_firewall.hub` has no `firewall_policy_id`. *Impact:* the Allow and Deny rule collections exist but are never enforced. Spokes would be routed to a firewall with no rules, and the spoke-to-spoke deny exists only at the NSG layer. *Fix:* add this line inside the `azurerm_firewall` resource, then re-apply:

```hcl
  firewall_policy_id = azurerm_firewall_policy.hub.id
```

With a policy attached, the lab's `sku_name` and `sku_tier` stay as written. Verify with the `az network firewall show` command in the validation section.

**2. Several mapped HIPAA controls are not actually deployed (high impact for audits)**

Customer-managed keys, SQL TDE, private endpoints for Key Vault and SQL, and immutable storage appear in the safeguards mapping but have no Terraform in this lab. *Impact:* claiming them in documentation without deploying them is a compliance misstatement. *Fix:* the mapping table in this README marks each one as Partial or Not in this lab's code. To close the gap, add an `azurerm_key_vault_key`, a private endpoint with a `privatelink.vaultcore.azure.net` DNS zone, and an `azurerm_storage_container_immutability_policy` on the audit container.

**3. Only three of the four NSGs have flow logs (medium)**

The code creates flow logs for `spoke1_app`, `spoke1_data`, and `spoke2_app`, but not `spoke2_data`. *Impact:* a blind spot in the network audit trail, and it contradicts the verification checklist wording of four NSGs. *Fix:* add a fourth `azurerm_network_watcher_flow_log` resource for `azurerm_network_security_group.spoke2_data`.

**4. NSG flow logs are on a retirement path (medium, planning item)**

Microsoft has announced the retirement of NSG flow logs in favour of VNet flow logs. Check the current Azure Updates notice and plan a migration for any long-lived environment.

**5. Spoke resources do not ship diagnostics to Log Analytics (medium)**

The lab tree says spokes send diagnostic settings to the hub workspace, but the code only configures diagnostics on the firewall. *Fix:* add `azurerm_monitor_diagnostic_setting` resources for Key Vault and any VMs, databases, or storage you place in the spokes.

**6. Verify the HIPAA initiative ID in your tenant (low)**

The policy set definition GUID is hard-coded. Built-in initiative IDs and names can change, and the display name in the code ("HIPAA HITECH") should match what the portal shows for that GUID. Confirm with `az policy set-definition show --name a169a624-5599-4385-a696-c8d643089fab`.

**7. Retention is the minimum, not the recommendation (low)**

The code comment already notes it: production should retain audit logs for much longer than 90 days. HIPAA documentation retention is commonly interpreted as six years, so confirm the period with your compliance team.

---

## Key Concepts

| Term | Definition |
|------|------------|
| ePHI | Electronic Protected Health Information. Any individually identifiable health data stored or transmitted electronically |
| HIPAA Security Rule | US regulation setting administrative, physical, and technical safeguards for ePHI |
| Hub and spoke | A network topology with shared services in a central hub VNet and isolated workloads in peered spoke VNets |
| VNet peering | A private, low-latency connection between two virtual networks. It is **not transitive**, which is why spokes cannot reach each other through the hub on their own |
| Azure Firewall | A managed, stateful firewall service with FQDN filtering, threat intelligence, and centralised logging |
| Firewall Policy | A reusable rule set that must be **attached** to a firewall to take effect |
| UDR | User Defined Route. Overrides default Azure routing, for example to force 0.0.0.0/0 traffic to a firewall |
| NSG | Network Security Group. Stateful allow and deny rules applied to a subnet or NIC |
| Azure Bastion | A managed jump service that gives RDP and SSH to VMs through the portal without public IPs |
| Log Analytics | The Azure Monitor data store and query engine (KQL) used for centralised logging |
| NSG flow logs | Records of IP traffic allowed or denied by an NSG, used for network auditing |
| Key Vault | A managed store for secrets, keys, and certificates, with RBAC and soft delete |
| Purge protection | Prevents permanent deletion of a vault or its contents during the retention period |
| CMK | Customer-managed key. You control the encryption key rather than relying on a Microsoft-managed key |
| TDE | Transparent Data Encryption. Encrypts database files at rest |
| Defender for Cloud | Cloud security posture management and workload protection, with compliance dashboards |
| BAA | Business Associate Agreement. A contract required when a vendor handles ePHI on your behalf |
| Defense in depth | Layering multiple independent controls (UDR, NSG, firewall) so one failure does not expose the data |

---

## Teardown

Destroy everything when you are done. Azure Firewall bills by the hour.

```bash
terraform destroy
```

`terraform destroy` removes all three resource groups and everything inside them. Because `purge_protection_enabled = true`, the Key Vault stays in a soft-deleted state for its retention period. To redeploy with the same name, purge it first:

```bash
az keyvault purge --name kv-hipaa-[yourname]
```

> **Heads up:** If purge protection is truly enabled on the vault, `az keyvault purge` is refused until the retention period ends. The simplest workaround for a lab is to change `yourname` to a new value on the next deployment.

---

## Lab Completion Checklist

- [ ] Project folder created with `main.tf`, `variables.tf`, `outputs.tf`, `terraform.tfvars`, and `.gitignore`
- [ ] `terraform init` completed successfully
- [ ] `terraform plan` reviewed (approximately 35-40 resources to add)
- [ ] `terraform apply` completed without errors
- [ ] Three resource groups visible in the portal
- [ ] Hub VNet shows four subnets
- [ ] Azure Firewall shows Running
- [ ] Both VNet peerings show Connected
- [ ] Spoke route tables send 0.0.0.0/0 to the firewall private IP
- [ ] NSG deny rules confirmed with the CLI query
- [ ] Key Vault `defaultAction` returns Deny
- [ ] Firewall policy attachment confirmed (or fix from Security Review Notes applied)
- [ ] Firewall logs queried in Log Analytics
- [ ] HIPAA HITECH initiative shows as assigned
- [ ] Defender for Cloud shows Standard tier on VMs, Storage, and Key Vaults
- [ ] `terraform destroy` completed and billing resources removed

---

*Lab authored by **Jair Smith** · Azure Cloud Security Series · Lab 06 of ongoing curriculum*
