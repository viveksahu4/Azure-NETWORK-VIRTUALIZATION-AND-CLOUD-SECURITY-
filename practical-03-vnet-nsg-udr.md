# Practical 03: Configure Secure Networking in Azure — Virtual Networks, NSGs & User-Defined Routes

> **Objective:** Set up an isolated **Azure Virtual Network (VNet)** with segmented subnets, control inbound and outbound traffic using **Network Security Groups (NSGs)**, and override default Azure traffic paths using **User-Defined Routes (UDRs)** in a Route Table.

---

## 1. Core Concepts Overview

```mermaid
flowchart LR
    Internet["Internet / External"] -->|HTTPS 443 Allowed| NSG_FE["NSG: nsg-frontend"]
    NSG_FE --> Subnet_FE["Subnet: frontend-subnet\n(10.0.1.0/24)"]
    Subnet_FE -->|Internal VNet Traffic| Subnet_BE["Subnet: backend-subnet\n(10.0.2.0/24)"]
    Subnet_BE --- RT["Route Table: rt-backend\n(UDR: 0.0.0.0/0 -> Virtual Appliance / None)"]
```

---

### A. Azure Virtual Network (VNet) & Subnets
An **Azure Virtual Network (VNet)** is the fundamental building block for your private network in Azure. It isolates your cloud resources and lets VMs, web apps, and databases communicate securely with each other, the internet, and on-premises networks.

- **Address Space (CIDR):** Uses private IP ranges defined in RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)—for example, `10.0.0.0/16`.
- **Subnets:** Subdivide a VNet into logical tiers (such as `frontend-subnet` and `backend-subnet`) so different security rules and routes can apply to each tier.
- **Azure Subnet Sizing & Reserved IPs:**
  - The smallest supported subnet in Azure is **`/29`** (8 total IP addresses).
  - **Azure reserves 5 IP addresses in every subnet** (the first 4 addresses and the last broadcast address; e.g., `x.x.x.0`, `.1`, `.2`, `.3`, and `.255` in a `/24`). Thus, a `/24` subnet provides **251 usable IPs** out of 256.
- **Regional Scope:** A VNet is bound to a single Azure region (e.g., `East Asia`), though VNets can be connected across regions using **VNet Peering**.

---

### B. Network Security Groups (NSGs)
A **Network Security Group (NSG)** acts as a stateful Layer 3/Layer 4 packet filter that allows or denies network traffic to Azure resources inside a VNet.

- **5-Tuple Evaluation:** Every rule evaluates **Source**, **Source Port**, **Destination**, **Destination Port**, and **Protocol** (`TCP`, `UDP`, `ICMP`, or `Any`).
- **Stateful Inspection:** If an inbound rule allows a request, the return outbound traffic for that same session is automatically allowed (and vice versa).
- **Rule Priority (`100` – `4096`):**
  - Custom rules use priority numbers from **100 to 4096**.
  - **Lower number = higher priority.** Rules are processed from lowest number to highest; **first match wins** and evaluation stops immediately.
- **Default Security Rules (Cannot Be Deleted):** Every new NSG starts with built-in default rules (priorities `65000`–`65500`), which you can override using custom rules with lower numbers (`100`–`4096`):

| Direction | Default Rule Name | Priority | Effect |
| :--- | :--- | :---: | :--- |
| **Inbound** | `AllowVNetInBound` | `65000` | Allows traffic between resources inside the VNet (and peered VNets). |
| **Inbound** | `AllowAzureLoadBalancerInBound` | `65001` | Allows Azure Load Balancer health probes. |
| **Inbound** | `DenyAllInBound` | `65500` | Blocks all other incoming traffic (including Internet). |
| **Outbound** | `AllowVNetOutBound` | `65000` | Allows traffic to other resources inside the VNet. |
| **Outbound** | `AllowInternetOutBound` | `65001` | Allows outbound traffic to the Internet. |
| **Outbound** | `DenyAllOutBound` | `65500` | Blocks all other outbound traffic. |

- **Association & Evaluation Order:** An NSG can be attached to a **Subnet**, a VM's **Network Interface (NIC)**, or **both**:
  - **Inbound traffic:** Evaluated by **Subnet NSG first**, then **NIC NSG**.
  - **Outbound traffic:** Evaluated by **NIC NSG first**, then **Subnet NSG**.

---

### C. User-Defined Routes (UDRs) & Route Tables
By default, Azure automatically creates **System Routes** so resources inside a VNet can talk to each other and reach the internet. When you need to override those defaults—for example, forcing traffic through a firewall or isolating a backend subnet from the internet—you create a **Route Table** containing **User-Defined Routes (UDRs)**.

- **Route Selection Rule:** Azure uses the **Longest Prefix Match** algorithm across system routes and UDRs. If two routes tie, a **User-Defined Route overrides a System Route**.
- **Subnet Association:** A Route Table can be attached to multiple subnets, while each subnet can have **at most one** Route Table.
- **Next Hop Types Available in UDRs:**

| Next Hop Type | What It Does | Common Use Case |
| :--- | :--- | :--- |
| **Virtual appliance** | Forwards matching traffic to a Network Virtual Appliance (NVA) private IP (such as Azure Firewall or a 3rd-party firewall VM). | Hub-and-spoke centralized traffic inspection. |
| **Virtual network gateway** | Routes traffic to an Azure VPN or ExpressRoute gateway. | Forced tunneling back to an on-premises datacenter. |
| **Virtual network** | Keeps or overrides routing within the VNet address space. | Explicit intra-VNet routing overrides. |
| **Virtual network peering** | Directs traffic toward a peered VNet. | Custom routing across peered VNets. |
| **Internet** | Routes matching traffic directly out to the Internet. | Explicit internet egress override. |
| **None** | **Drops all matching traffic.** | Strict isolation (e.g., blocking `0.0.0.0/0` internet access from a backend subnet). |

---

## 2. Prerequisites

- An active Azure subscription (e.g., **Azure for Students**).
- A Resource Group created beforehand (see [Practical Basics: Creating an Azure Resource Group](./practical-basics.md), e.g., `rg-cloud-security-lab` in **`East Asia`**).

---

## 3. Hands-On Lab: Step-by-Step in Azure Portal

### Part A: Create an Azure Virtual Network with Two Subnets

1. Sign in to **[https://portal.azure.com/](https://portal.azure.com/)**.
2. Search for **`Virtual networks`** in the top search bar, select **Virtual networks**, and click **`+ Create`**.
3. On the **`Basics`** tab:
   - **Subscription:** Select your active subscription (e.g., `Azure for Students`).
   - **Resource group:** Select `rg-cloud-security-lab`.
   - **Virtual network name:** Enter `vnet-cloud-security`.
   - **Region:** Select **`East Asia`** (same region as your lab resources).
4. Click **`Next`** until you reach the **`IP addresses`** tab:
   - Under **IPv4 address space**, set or verify **`10.0.0.0/16`**.
   - Remove the `default` subnet if present (or edit it), then add two clean subnets using **`+ Add a subnet`**:
     1. **Frontend Subnet:**
        - **Name:** `frontend-subnet`
        - **Starting address / Size:** `10.0.1.0` / **`/24`** (`10.0.1.0/24` — 251 usable IPs)
        - Click **`Add`**.
     2. **Backend Subnet:**
        - **Name:** `backend-subnet`
        - **Starting address / Size:** `10.0.2.0` / **`/24`** (`10.0.2.0/24` — 251 usable IPs)
        - Click **`Add`**.
5. *(Optional)* Review the **`Security`** tab (keep Azure Bastion, Firewall, and DDoS Protection Standard disabled for now to avoid extra charges).
6. Click **`Review + create`** → wait for **`Validation passed`** → click **`Create`**.

---

### Part B: Create & Configure a Network Security Group (NSG)

Now create an NSG to permit only HTTPS (`443`) inbound traffic to the frontend subnet while blocking insecure HTTP (`80`) or direct SSH/RDP from the internet:

1. Search for **`Network security groups`** in the top search bar and click **`+ Create`**.
2. On the **`Basics`** tab:
   - **Subscription:** Select your subscription.
   - **Resource group:** `rg-cloud-security-lab`
   - **Name:** `nsg-frontend`
   - **Region:** `East Asia`
3. Click **`Review + create`** → click **`Create`**, then click **`Go to resource`**.
4. **Add Custom Inbound Rule (Allow HTTPS from Internet):**
   - In the left menu under **Settings**, select **`Inbound security rules`** → click **`+ Add`**.
   - **Source:** `Any` (or `Internet`)
   - **Source port ranges:** `*`
   - **Destination:** `Any`
   - **Service:** `HTTPS` *(auto-fills Destination port `443` and Protocol `TCP`)*
   - **Action:** `Allow`
   - **Priority:** `100`
   - **Name:** `Allow-HTTPS-Inbound`
   - Click **`Add`**.
5. **Add Custom Inbound Rule (Explicitly Deny HTTP):**
   - Click **`+ Add`** again:
   - **Source:** `Any` | **Destination:** `Any` | **Service:** `HTTP` (port `80`, TCP)
   - **Action:** `Deny` | **Priority:** `110` | **Name:** `Deny-HTTP-Inbound`
   - Click **`Add`**.
6. **Associate the NSG with `frontend-subnet`:**
   - In the left menu under **Settings**, select **`Subnets`** → click **`+ Associate`**.
   - **Virtual network:** Select `vnet-cloud-security`.
   - **Subnet:** Select `frontend-subnet`.
   - Click **`OK`**.

*(Notice: Best practice is attaching NSGs at the **Subnet** level for consistent tier-wide filtering.)*

---

### Part C: Create a Route Table & User-Defined Route (UDR)

Now isolate `backend-subnet` so that outbound internet traffic (`0.0.0.0/0`) is explicitly dropped (`Next hop: None`)—or routed through a firewall NVA in production:

1. Search for **`Route tables`** in the top search bar and click **`+ Create`**.
2. On the **`Basics`** tab:
   - **Subscription:** Select your subscription.
   - **Resource group:** `rg-cloud-security-lab`
   - **Region:** `East Asia`
   - **Name:** `rt-backend-isolation`
   - **Propagate gateway routes:** `Yes` (default)
3. Click **`Review + create`** → click **`Create`**, then click **`Go to resource`**.
4. **Add a User-Defined Route (UDR):**
   - In the left menu under **Settings**, select **`Routes`** → click **`+ Add`**.
   - **Route name:** `Drop-Direct-Internet`
   - **Destination type:** `IP Addresses`
   - **Destination IP addresses/CIDR ranges:** `0.0.0.0/0`
   - **Next hop type:** **`None`** *(drops all direct internet-bound traffic; in a firewall lab, you would choose **`Virtual appliance`** and enter the firewall's private IP).*
   - Click **`Add`**.
5. **Associate the Route Table with `backend-subnet`:**
   - In the left menu under **Settings**, select **`Subnets`** → click **`+ Associate`**.
   - **Virtual network:** Select `vnet-cloud-security`.
   - **Subnet:** Select `backend-subnet`.
   - Click **`OK`**.

---

### Part D: Verify Configuration & Effective Rules/Routes

1. Open **`vnet-cloud-security`** → **Settings → Subnets**:
   - Confirm **`frontend-subnet`** shows `nsg-frontend` attached.
   - Confirm **`backend-subnet`** shows `rt-backend-isolation` attached.
2. *(If you deploy a test VM in either subnet)* Open the VM's **Networking → Network settings** (or **Network Interface → Help → Effective security rules / Effective routes**) to verify:
   - **`Allow-HTTPS-Inbound` (Priority 100)** and **`Deny-HTTP-Inbound` (Priority 110)** override the default `DenyAllInBound` (`65500`) / allow behavior.
   - **`0.0.0.0/0` → `None`** (Source: `User`) overrides Azure's default `0.0.0.0/0` → `Internet` system route.

---

## 4. Optional: Quick Azure CLI Commands

```bash
# 1. Create VNet with frontend-subnet
az network vnet create \
  --resource-group rg-cloud-security-lab \
  --name vnet-cloud-security \
  --address-prefix 10.0.0.0/16 \
  --subnet-name frontend-subnet \
  --subnet-prefix 10.0.1.0/24 \
  --location eastasia

# 2. Add backend-subnet
az network vnet subnet create \
  --resource-group rg-cloud-security-lab \
  --vnet-name vnet-cloud-security \
  --name backend-subnet \
  --address-prefix 10.0.2.0/24

# 3. Create NSG, add HTTPS rule, and associate with frontend-subnet
az network nsg create --resource-group rg-cloud-security-lab --name nsg-frontend --location eastasia
az network nsg rule create \
  --resource-group rg-cloud-security-lab \
  --nsg-name nsg-frontend \
  --name Allow-HTTPS-Inbound \
  --priority 100 \
  --destination-port-ranges 443 \
  --protocol Tcp \
  --access Allow
az network vnet subnet update \
  --resource-group rg-cloud-security-lab \
  --vnet-name vnet-cloud-security \
  --name frontend-subnet \
  --network-security-group nsg-frontend

# 4. Create Route Table, add UDR, and associate with backend-subnet
az network route-table create --resource-group rg-cloud-security-lab --name rt-backend-isolation --location eastasia
az network route-table route create \
  --resource-group rg-cloud-security-lab \
  --route-table-name rt-backend-isolation \
  --name Drop-Direct-Internet \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type None
az network vnet subnet update \
  --resource-group rg-cloud-security-lab \
  --vnet-name vnet-cloud-security \
  --name backend-subnet \
  --route-table rt-backend-isolation
```

---

## 5. Lab Cleanup

VNets, NSGs, and Route Tables have no hourly compute cost on their own, but if you deployed test VMs or Public IPs inside the Resource Group, delete the test resources (or delete `rg-cloud-security-lab`) once you finish verifying the lab.

---

## 6. Practical Observation & Viva Questions

1. **How many IP addresses does Azure reserve in every subnet, and what is the smallest supported subnet size?**  
   *Answer:* Azure reserves **5 IP addresses** in each subnet, and the smallest allowed subnet size is **`/29`** (8 IPs total, 3 usable).
2. **If an NSG has Rule A (`Priority 100`, Allow TCP 443) and Rule B (`Priority 200`, Deny TCP 443), what happens to HTTPS traffic?**  
   *Answer:* Traffic is **Allowed**. NSGs evaluate rules from lowest priority number to highest, and processing stops at the first matching rule.
3. **When an NSG is attached to both a Subnet and a VM's NIC, in what order are rules evaluated for inbound vs. outbound traffic?**  
   *Answer:* **Inbound:** Subnet NSG first, then NIC NSG. **Outbound:** NIC NSG first, then Subnet NSG.
4. **How do User-Defined Routes (UDRs) override Azure's default routing, and what happens if `Next hop type` is set to `None` for `0.0.0.0/0`?**  
   *Answer:* Azure picks routes by **Longest Prefix Match**, and UDRs override system routes on matching prefixes. Setting `0.0.0.0/0` to **`None`** drops all direct outbound internet traffic from that subnet.

---

## Official Documentation References (Microsoft Learn)

- [Quickstart: Create an Azure Virtual Network using the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-network/quick-create-portal)
- [Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Virtual network traffic routing (User-Defined Routes overview)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
