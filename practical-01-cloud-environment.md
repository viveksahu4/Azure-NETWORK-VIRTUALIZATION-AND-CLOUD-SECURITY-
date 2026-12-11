# Practical 01: Set Up a Cloud Environment — Shared Responsibility & Cloud Security Challenges

> **Objective:** Set up your Microsoft Azure cloud environment, understand cloud service and deployment models, analyze the **Shared Responsibility Model**, and identify key **cloud security challenges** across deployment models.

---

## 1. Cloud Fundamentals: Service & Deployment Models

Before securing cloud workloads, you must understand **what** you are deploying and **where** it runs.

### A. Cloud Service Models (What You Manage)

| Model | Full Form | What You Get | Azure / Microsoft Examples |
| :--- | :--- | :--- | :--- |
| **On-Premises** | Self-Hosted | You own and manage everything from physical hardware to data. | Local datacenter / Windows Server |
| **IaaS** | Infrastructure as a Service | Rent virtualized compute, storage, and networking. | Azure Virtual Machines, Azure Disk Storage, Azure VNet |
| **PaaS** | Platform as a Service | Managed runtime and OS; you deploy your code and data. | Azure App Service, Azure SQL Database, Azure Functions |
| **SaaS** | Software as a Service | Ready-to-use cloud application accessed over the internet. | Microsoft 365, Dynamics 365 |

---

### B. Cloud Deployment Models (Where It Runs)

1. **Public Cloud**
   - **Definition:** Computing resources are owned and operated by a cloud provider (like Microsoft Azure) and shared across multiple tenants over the internet.
   - **Best For:** Rapid scaling, pay-as-you-go cost model, global availability.

2. **Private Cloud**
   - **Definition:** Infrastructure dedicated exclusively to a single organization—either hosted on-premises or in a dedicated private datacenter (e.g., Azure Stack / dedicated VMware solutions).
   - **Best For:** Strict regulatory compliance, full hardware and network control.

3. **Hybrid Cloud**
   - **Definition:** Combines on-premises / private cloud with public cloud resources, connected securely so data and applications can work together.
   - **Best For:** Gradual cloud migration, keeping sensitive workloads on-premises while bursting to Azure.

---

## 2. The Shared Responsibility Model

According to Microsoft Learn ([Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)), cloud security is a partnership divided into two halves:

- **Security *of* the Cloud (Microsoft's Responsibility):** Protecting the global physical datacenters, physical hosts, physical network, and virtualization layer.
- **Security *in* the Cloud (Customer's Responsibility):** Protecting your data, identities, endpoints, configurations, and workloads deployed on Azure.

### Responsibility Matrix

| Responsibility Layer | On-Premises | IaaS | PaaS | SaaS |
| :--- | :---: | :---: | :---: | :---: |
| **Information and Data** | Customer | Customer | Customer | Customer |
| **Devices (Mobile & PCs)** | Customer | Customer | Customer | Customer |
| **Accounts and Identities** | Customer | Customer | Customer | Customer |
| **Identity & Directory Infrastructure** | Customer | Customer | Shared | Shared |
| **Applications** | Customer | Customer | Shared | Microsoft |
| **Network Controls** | Customer | Customer | Shared | Microsoft |
| **Operating System** | Customer | Customer | Microsoft | Microsoft |
| **Physical Hosts** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Network** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Datacenter** | Customer | Microsoft | Microsoft | Microsoft |

### Golden Rules to Remember
1. **Always Customer:** Regardless of IaaS, PaaS, or SaaS, **you are always responsible** for your **Data**, **Endpoints/Devices**, and **Accounts & Identities (IAM)**.
2. **Always Microsoft (in Cloud):** Physical datacenters, physical network cabling, and physical host servers are **always Microsoft's responsibility**.
3. **Shift Left of Burden:** Moving from On-Premises → IaaS → PaaS → SaaS reduces your infrastructure maintenance burden, while Microsoft takes over OS and runtime patching.

---

## 3. Cloud Security Challenges Across Deployment & Service Models

### A. Challenges by Deployment Model

| Deployment Model | Key Security Challenges | How Azure Addresses It |
| :--- | :--- | :--- |
| **Public Cloud** | • **Identity is the new perimeter:** Stolen credentials give direct access to cloud resources.<br>• **Misconfigurations:** Publicly exposed storage containers, overly broad RBAC permissions, exposed keys.<br>• **Multi-tenancy:** Ensuring strict logical isolation between tenants. | • **Microsoft Entra ID** with MFA & Conditional Access<br>• **Azure Policy** & **RBAC** (least privilege)<br>• **Microsoft Defender for Cloud** posture checks |
| **Private Cloud** | • **Physical & Hardware Security:** Full responsibility for datacenter access, hardware lifecycle, and outages.<br>• **Operational Overhead:** Manual OS/hypervisor patching and network segmentation. | • Standardized security baselines & automation<br>• Dedicated physical access controls |
| **Hybrid Cloud** | • **Expanded Attack Surface:** Managing consistent policies across both on-prem and Azure.<br>• **Data in Transit:** Securing traffic flowing between on-prem datacenters and Azure VNets.<br>• **Identity Sync Risks:** Synchronizing legacy on-prem Active Directory with cloud identities. | • **Azure VPN Gateway / ExpressRoute** (encrypted/private connectivity)<br>• **Microsoft Entra Connect** + Conditional Access<br>• Unified visibility via **Defender for Cloud** & **Sentinel** |

---

### B. Challenges by Service Model (Quick Comparison)

- **IaaS Risks:** Unpatched OS vulnerabilities, open management ports (`RDP 3389` / `SSH 22` exposed to `0.0.0.0/0`), missing VM backups.
- **PaaS Risks:** Application code vulnerabilities (OWASP Top 10), overly permissive database firewall rules, hardcoded connection strings.
- **SaaS Risks:** Phishing/credential theft, excessive external file sharing, and unauthorized "Shadow IT" apps.

---

## 4. Hands-On Lab: Set Up & Inspect Your Azure Cloud Environment

### Step 1: Verify Your Azure Subscription & Account
1. Open **[https://portal.azure.com/](https://portal.azure.com/)** and sign in.
2. In the top search bar, type **`Subscriptions`** and select **Subscriptions**.
3. Verify your active subscription (e.g., **`Azure for Students`** or **Free Trial**) and check its **Status** is **`Active`**.

### Step 2: Create a Resource Group for This Lab
Follow the step-by-step instructions in **[Practical Basics: Creating an Azure Resource Group](./practical-basics.md)** to create your first Resource Group (for example: `rg-cloud-security-lab` in region **`East Asia`**).

### Step 3: Inspect Your Security Posture in Microsoft Defender for Cloud
1. In the Azure Portal top search bar, search for **`Microsoft Defender for Cloud`** and open it.
2. Click **Overview** in the left menu to see your subscription's **Secure Score** (your overall security posture percentage) and active **Recommendations** (such as enabling MFA or securing management ports).
3. Notice how **Microsoft Defender for Cloud** continuously monitors *your* side of the **Shared Responsibility Model** ("Security *in* the Cloud").

---

## 5. Practical Observation & Viva Questions

1. **If you deploy an Azure Virtual Machine (IaaS) and forget to apply Windows/Linux security patches, who is responsible if it gets compromised—Microsoft or you?**  
   *Answer:* **You (the customer)**, because OS patching in IaaS is the customer's responsibility.
2. **In Azure SQL Database (PaaS), who manages the physical server and OS patching vs. firewall rules and data encryption?**  
   *Answer:* **Microsoft** manages the physical host and underlying OS; **you** manage database firewall rules, access permissions, and data protection.
3. **Which three areas remain the customer's responsibility in EVERY cloud model (IaaS, PaaS, SaaS)?**  
   *Answer:* **Information & Data**, **Devices/Endpoints**, and **Accounts & Identities**.
4. **What is the biggest security challenge in a Hybrid Cloud compared to a standalone Private Cloud?**  
   *Answer:* Securing cross-environment connectivity (on-prem to Azure), maintaining consistent security policies across both environments, and safely syncing identities between on-prem AD DS and Microsoft Entra ID.

---

## References (Official Microsoft Learn)

- [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
- [Microsoft Azure Documentation Hub](https://learn.microsoft.com/en-us/azure/?product=popular)
- [What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
