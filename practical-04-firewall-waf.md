# Practical 04: Advanced Security with Azure Firewall and Web Application Firewall (WAF)

> **Objective:** Deploy and configure **Azure Firewall** (with an Azure Firewall Policy and User-Defined Routes) for centralized network-level traffic inspection, and configure **Azure Web Application Firewall (WAF v2)** on **Application Gateway** to protect web applications from Layer 7 attacks such as SQL Injection (SQLi) and Cross-Site Scripting (XSS).

---

## 1. Azure Firewall vs. Azure WAF (Why You Need Both)

Many beginners confuse **Azure Firewall** and **Web Application Firewall (WAF)**. Although both inspect traffic, they protect **different layers** of your cloud architecture:

```mermaid
flowchart LR
    Client["External Users / Internet"] -->|"HTTP/HTTPS Requests\n(Layer 7 App Inspection)"| AppGW["Application Gateway + WAF v2\n(Blocks SQLi, XSS, OWASP Top 10)"]
    AppGW -->|"Filtered Web Traffic"| AppSubnet["Workload / App Subnet"]
    AppSubnet -->|"Outbound Traffic via UDR\n(0.0.0.0/0 -> Firewall)"| AzFW["Azure Firewall\n(L3-L7 Network, FQDN & DNAT Filtering)"]
    AzFW -->|"Allowed Internet / External"| Internet["Internet / External Services"]
```

| Feature | Azure Firewall | Azure Web Application Firewall (WAF) |
| :--- | :--- | :--- |
| **Primary Purpose** | Centralized network perimeter & east-west security across VNets. | Specialized protection for HTTP/HTTPS web applications. |
| **OSI Layer** | Layer 3 – Layer 7 (IP, Port, Protocol, FQDN). | Layer 7 (HTTP headers, query strings, request bodies, cookies). |
| **Protects Against** | Unauthorized outbound/inbound ports, unapproved domains, lateral movement. | **OWASP Top 10** web exploits (SQL Injection, XSS, Remote File Inclusion, bots). |
| **Rule Types** | **DNAT**, **Network**, and **Application (FQDN)** rules via **Firewall Policy**. | **Managed Rule Sets (OWASP CRS / DRS)** + **Custom Rules** (IP, geo, rate limit). |
| **Deployment Target** | Dedicated `AzureFirewallSubnet` (`/26` min) inside a VNet. | Integrated with **Azure Application Gateway (`WAF_v2`)**, Front Door, or CDN. |

---

## 2. Prerequisites & Cost Warning

- An active Azure subscription (e.g., **Azure for Students**).
- A Resource Group created beforehand (e.g., `rg-fw-waf-lab` in **`East Asia`** — see [Practical Basics: Creating an Azure Resource Group](./practical-basics.md)).

> [!WARNING]
> **Student Credit Alert:** Both **Azure Firewall** and **Application Gateway (`WAF_v2`)** incur **hourly charges** as soon as they are deployed. Complete your testing and **delete the Resource Group immediately afterward** so your student credits are not drained.

---

## 3. Part 1: Deploy & Configure Azure Firewall

### Key Architecture Requirements
1. **`AzureFirewallSubnet`:** Azure Firewall requires a dedicated subnet named **exactly** `AzureFirewallSubnet` with a minimum address size of **`/26`** (64 IPs). *(If deploying the **Basic** SKU, an additional **`AzureFirewallManagementSubnet`** of `/26` is also required.)*
2. **Azure Firewall Policy:** The modern, recommended way to manage DNAT, Network, and Application rule collections centrally.
3. **User-Defined Route (UDR):** A Route Table attached to your workload subnet (`Workload-SN`) pointing `0.0.0.0/0` → **`Virtual appliance`** → **Azure Firewall private IP**, forcing all outbound traffic through the firewall.

### Step 1: Create the VNet and Subnets
1. Sign in to **[https://portal.azure.com/](https://portal.azure.com/)**.
2. Search for **`Virtual networks`** → click **`+ Create`**.
3. On **`Basics`**:
   - **Resource group:** `rg-fw-waf-lab`
   - **Virtual network name:** `vnet-fw-lab`
   - **Region:** `East Asia`
4. On **`IP addresses`**:
   - **IPv4 address space:** `10.0.0.0/16`
   - Add two subnets:
     - **`AzureFirewallSubnet`** → `10.0.1.0/26` *(name must match exactly)*
     - **`Workload-SN`** → `10.0.2.0/24`
5. Click **`Review + create`** → **`Create`**.

### Step 2: Deploy Azure Firewall & Firewall Policy
1. Search for **`Firewalls`** in the Azure Portal top search bar → click **`+ Create`**.
2. On **`Basics`**:
   - **Resource group:** `rg-fw-waf-lab`
   - **Name:** `fw-cloud-security`
   - **Region:** `East Asia`
   - **Firewall SKU:** **`Standard`** *(recommended for standard labs; supports Threat Intelligence and FQDN rules without needing a separate management subnet)*
   - **Firewall management:** Select **`Use a Firewall Policy to manage this firewall`** → click **`Add new`** → Name: `fw-policy-lab`, Policy tier: `Standard` → **`OK`**.
   - **Choose a virtual network:** Select **Use existing** → **`vnet-fw-lab`**.
   - **Public IP address:** Click **`Add new`** → Name: `pip-fw-lab` → **`OK`**.
3. Click **`Review + create`** → **`Create`** *(deployment takes ~5–10 minutes)*.
4. Once deployed, open `fw-cloud-security` → **Overview** and note its **Firewall private IP** (for example, `10.0.1.4`).

### Step 3: Route Workload Traffic Through the Firewall (UDR)
1. Search for **`Route tables`** → click **`+ Create`**:
   - **Resource group:** `rg-fw-waf-lab`, **Region:** `East Asia`, **Name:** `rt-workload-to-fw` → **`Create`**.
2. Open `rt-workload-to-fw` → **Settings → Routes** → click **`+ Add`**:
   - **Route name:** `Default-to-Firewall`
   - **Destination type:** `IP Addresses`
   - **Destination IP addresses/CIDR ranges:** `0.0.0.0/0`
   - **Next hop type:** **`Virtual appliance`**
   - **Next hop address:** Enter your Azure Firewall's private IP (e.g., `10.0.1.4`).
   - Click **`Add`**.
3. Go to **Settings → Subnets** → click **`+ Associate`** → select `vnet-fw-lab` and **`Workload-SN`** → **`OK`**.

### Step 4: Configure Firewall Policy Rules (`fw-policy-lab`)
Open **`fw-policy-lab`** (under **Firewall Policies**) and configure the three core rule types under **Settings → Rule collections**:

1. **Application Rule (Filter Outbound HTTP/HTTPS by Domain/FQDN):**
   - Click **`+ Add a rule collection`**:
   - **Name:** `App-Rule-Collection-01` | **Rule collection type:** **`Application`** | **Priority:** `200` | **Action:** **`Allow`**
   - Add a rule:
     - **Name:** `Allow-Microsoft-Learn`
     - **Source type:** `IP Address` | **Source:** `10.0.2.0/24`
     - **Protocol:** `Http, Https`
     - **Destination type:** `FQDN` | **Destination:** `learn.microsoft.com`
   - Click **`Add`**.

2. **Network Rule (Layer 3/4 IP, Port & Protocol Filtering):**
   - Click **`+ Add a rule collection`**:
   - **Name:** `Net-Rule-Collection-01` | **Rule collection type:** **`Network`** | **Priority:** `200` | **Action:** **`Allow`**
   - Add a rule (e.g., allowing outbound DNS):
     - **Name:** `Allow-DNS`
     - **Source:** `10.0.2.0/24`
     - **Protocol:** `UDP`
     - **Destination Ports:** `53`
     - **Destination Addresses:** `209.244.0.3, 209.244.0.4` *(or your configured DNS servers)*
   - Click **`Add`**.

3. **DNAT Rule *(Optional — Inbound Port Forwarding)*:**
   - **Rule collection type:** **`DNAT`** | **Priority:** `100`
   - Translates traffic arriving at the **Firewall Public IP** (e.g., port `80` or `3389`) to a **private backend VM IP** inside `Workload-SN` (`10.0.2.x`).

### Step 5: Verify Azure Firewall Behavior
From a test VM inside `Workload-SN`:
- Accessing `https://learn.microsoft.com` **succeeds** (matched by `Allow-Microsoft-Learn`).
- Accessing any unlisted domain (e.g., `https://example.com`) is **blocked** by Azure Firewall's default deny behavior with an explicit HTTP/HTTPS denial message.

---

## 4. Part 2: Deploy & Configure Azure WAF (v2) on Application Gateway

### Key WAF Concepts
- **Operational Modes:**
  - **Detection Mode:** Inspects and logs rule matches without blocking requests (used for initial testing and tuning false positives).
  - **Prevention Mode:** Actively blocks malicious requests (returns **`403 Forbidden`** / `403 Unauthorized`) and logs the event.
- **Rule Evaluation Order:** **Custom Rules** execute **before** **Managed Rule Sets (OWASP CRS / Microsoft DRS)**.

### Step 1: Create a Dedicated WAF Policy
1. Search for **`Web Application Firewall policies (WAF)`** in the Azure Portal → click **`+ Create`**.
2. On **`Basics`**:
   - **Policy for:** **`Regional WAF (Application Gateway)`**
   - **Subscription & Resource group:** `rg-fw-waf-lab`
   - **Policy name:** `waf-policy-lab`
   - **Location:** `East Asia`
   - **Policy state:** `Enabled`
   - **Policy mode:** **`Prevention`** *(actively blocks attacks; use `Detection` during tuning)*
3. Click **`Next : Policy settings`** → review settings (e.g., request body inspection, max request body size).
4. Click **`Next : Managed rules`** → verify the default **OWASP Core Rule Set (CRS)** / **Microsoft Default Rule Set** is enabled (covers SQL Injection, XSS, Command Injection, etc.).
5. Click **`Next : Custom rules`** → click **`+ Add custom rule`** (optional example):
   - **Custom rule name:** `Block-Test-Query`
   - **Priority:** `10`
   - **Rule type:** `Match rule`
   - **Condition:** Match variable `QueryString`, Operator `Contains`, Match value `attacktest`
   - **Action:** **`Deny traffic`** → **`Add`**.
6. Click **`Review + create`** → **`Create`**.

### Step 2: Deploy Application Gateway (`WAF v2`) & Attach the Policy
1. Add a dedicated subnet in `vnet-fw-lab` (e.g., **`AppGwSubnet`** with range `10.0.3.0/24` — Application Gateway v2 requires its own empty subnet).
2. Search for **`Application gateways`** → click **`+ Create`**.
3. On **`Basics`**:
   - **Resource group:** `rg-fw-waf-lab` | **Name:** `appgw-waf-lab` | **Region:** `East Asia`
   - **Tier:** **`WAF V2`**
   - **Firewall status:** `Enabled` | **WAF policy:** Select **`waf-policy-lab`**.
   - **Virtual network:** `vnet-fw-lab` | **Subnet:** `AppGwSubnet`.
4. On **`Frontends`**: Create/select a Standard **Public IP** (e.g., `pip-appgw-waf`).
5. On **`Backends`**: Add a **Backend pool** pointing to your test web server (e.g., an Azure VM running IIS/Nginx or an App Service).
6. On **`Configuration`**: Add a **Routing rule** connecting:
   - **Listener** (Frontend Public IP, Port `80` HTTP) → **Backend target** (your backend pool + HTTP Backend settings).
7. Click **`Review + create`** → **`Create`**.

### Step 3: Verify WAF Protection
Once `appgw-waf-lab` is deployed, test its Public IP in a browser:
1. **Normal request:** `http://<appgw-public-ip>/` → Returns **`200 OK`** (allowed by WAF).
2. **Simulated SQL Injection / Custom attack test:**
   - `http://<appgw-public-ip>/?id=1%27%20OR%20%271%27%3D%271` (triggers OWASP SQLi rule) or `http://<appgw-public-ip>/?test=attacktest` (triggers custom rule).
   - In **Prevention** mode, Application Gateway blocks the request and returns **`403 Forbidden`**.

---

## 5. Optional: Quick Azure CLI Commands

```bash
# 1. Create a WAF Policy in Prevention mode
az network application-gateway waf-policy create \
  --name waf-policy-lab \
  --resource-group rg-fw-waf-lab \
  --location eastasia \
  --type Microsoft_DefaultRuleSet \
  --version 2.1

# 2. Switch WAF Policy mode to Prevention
az network application-gateway waf-policy policy-setting update \
  --policy-name waf-policy-lab \
  --resource-group rg-fw-waf-lab \
  --mode Prevention \
  --state Enabled
```

---

## 6. Lab Cleanup (Important!)

Because **Azure Firewall** and **Application Gateway (`WAF_v2`)** accrue continuous hourly charges, delete the entire lab Resource Group as soon as you complete verification:
1. Open **`Resource groups`** → **`rg-fw-waf-lab`**.
2. Click **`Delete resource group`**, type `rg-fw-waf-lab`, and click **`Delete`**.

---

## 7. Practical Observation & Viva Questions

1. **What exact subnet name and minimum CIDR size does Azure Firewall require?**  
   *Answer:* **`AzureFirewallSubnet`** with a minimum size of **`/26`** (plus **`AzureFirewallManagementSubnet`** `/26` if using the Basic SKU).
2. **What are the three rule collection types in an Azure Firewall Policy?**  
   *Answer:* **DNAT rules** (inbound translation to private IPs), **Network rules** (L3/L4 IP, port, protocol), and **Application rules** (L7 outbound FQDN/HTTP/HTTPS filtering).
3. **What is the difference between WAF `Detection` mode and `Prevention` mode?**  
   *Answer:* **Detection mode** only logs rule matches without blocking traffic (used for tuning), whereas **Prevention mode** actively blocks malicious requests (`403 Forbidden`) and logs them.
4. **Which executes first in an Azure WAF Policy: Custom Rules or OWASP Managed Rules?**  
   *Answer:* **Custom Rules** are evaluated **before** Managed Rule Sets.

---

## Official Documentation References (Microsoft Learn)

- [Tutorial: Deploy and configure Azure Firewall and policy using the Azure portal](https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal)
- [What is Azure Web Application Firewall on Azure Application Gateway?](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview)
- [Create Web Application Firewall policies for Application Gateway](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/create-waf-policy-ag)
