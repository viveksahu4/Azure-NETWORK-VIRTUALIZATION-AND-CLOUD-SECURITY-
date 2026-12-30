# Azure Network Virtualization and Cloud Security

[![Platform](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Security](https://img.shields.io/badge/Focus-Network%20Virtualization%20%26%20Cloud%20Security-blue)](#)
[![Certification Alignment](https://img.shields.io/badge/Aligned%20With-Azure%20Security%20Engineer%20Associate-00A4EF)](#references)

Welcome to the **Azure Network Virtualization and Cloud Security** repository!  
This repository serves as a structured guide and practical reference for learning how to design, configure, monitor, and secure cloud infrastructure primarily on **Microsoft Azure** (along with cross-cloud storage security concepts on **AWS S3**).

Whether you are a student, a cloud beginner, or someone preparing for cloud security roles, this README explains everything covered in this course/project—from foundational security principles to hands-on practical experiments.

---

## 📌 What This Repository Is About

Modern cloud environments require defense-in-depth across identity, networking, compute, containers, data, and security operations. This repository documents the complete curriculum and hands-on lab experiments for **Azure Network Virtualization and Cloud Security**, aligned with the **Microsoft Azure Security Engineer Associate** learning path.

By going through the modules and practicals outlined here, a newcomer will learn how to:
- Understand the **Shared Responsibility Model** and real-world cloud threat landscapes.
- Manage **Identities & Access** using Azure Active Directory (Microsoft Entra ID), RBAC, and Multi-Factor Authentication (MFA).
- Build **Segmented, Virtualized Networks** in Azure using Virtual Networks (VNets), Network Security Groups (NSGs), and User-Defined Routes (UDRs).
- Protect workloads at the perimeter and application layer with **Azure Firewall**, **Web Application Firewall (WAF)**, and **DDoS Protection**.
- Secure **Compute, VMs, and Containers** using Azure Bastion, Just-in-Time (JIT) VM access, Azure Kubernetes Service (AKS), Azure Container Instances (ACI), and Azure Container Registry (ACR).
- Manage **Security Operations & Governance** with Azure Key Vault (AKV), Hardware Security Modules (HSM), Azure Blueprints, Certificates, and Backup/Recovery Vaults.
- Implement **Centralized Logging, Threat Detection & SIEM** using Data Collection Rules (DCR), Log Analytics Workspace, Microsoft Defender for Cloud, and Microsoft Sentinel.
- Explore **Emerging Cloud Security Trends** including AI-driven security, edge computing, quantum cryptography, and proactive vulnerability assessments.

---

## 🛡️ Defense-in-Depth Architecture Overview

```mermaid
flowchart TB
    User["Users & Administrators"] --> IAM["Identity & Access (Azure AD / Entra ID, MFA, RBAC)"]
    IAM --> Perimeter["Perimeter Security (DDoS Protection, Azure Firewall, WAF)"]
    Perimeter --> Network["Virtual Network (Azure VNet, NSGs, UDRs, Network Isolation)"]
    Network --> Compute["Compute & Containers (Azure Bastion, JIT VM Access, AKS, ACI, ACR)"]
    Compute --> DataOps["Data & Security Ops (Azure Key Vault, HSM, Certificates, Backup & Recovery Vault)"]
    DataOps --> Monitoring["Monitoring & SIEM (DCR, Log Analytics, Defender for Cloud, Microsoft Sentinel)"]
```

---

## 📚 Course Syllabus (Units I – VI)

### Unit I: Understanding Cloud Security
Builds the theoretical and identity foundation required before securing cloud infrastructure:
- **Cloud Security Overview & Methods:** Core security principles in cloud computing.
- **Shared Responsibility Model:** Understanding what the cloud provider secures vs. what the customer is responsible for across IaaS, PaaS, and SaaS.
- **Common Cloud Security Challenges:** Data breaches, insider threats, misconfigurations, and compliance risks.
- **Identity and Access Management (IAM):** Structure of **Azure Active Directory (AAD / Microsoft Entra ID)**, user and group management, and **Multi-Factor Authentication (MFA)**.
- **Case Studies:** Real-time scenario-based cloud security case studies.

### Unit II: Secure Networking
Focuses on network virtualization and traffic filtering inside Microsoft Azure:
- **Azure Virtual Network (VNet / AVN):** Isolating cloud resources in private virtual networks and subnets.
- **Network Security Groups (NSGs) & Security Groups:** Controlling inbound and outbound network traffic with allow/deny rules.
- **User-Defined Routes (UDRs):** Overriding default Azure routing to force traffic through firewalls or network virtual appliances.
- **Firewall Configuration:** Deploying and configuring **Azure Firewall** for centralized L3–L7 traffic inspection.
- **Web Application Firewall (WAF):** Protecting web applications from common exploits (SQLi, XSS, OWASP Top 10).
- **DDoS Protection Standard:** Mitigating volumetric, protocol, and resource-layer Distributed Denial of Service attacks.

### Unit III: Secure Compute and Storage
Covers locking down virtual machines, container workloads, and storage access:
- **Azure Bastion:** Secure browser-based RDP/SSH access to VMs without exposing public IP addresses.
- **Just-in-Time (JIT) VM Access:** Limiting management port exposure (`22`, `3389`) to time-boxed, approved requests.
- **Azure Kubernetes Service (AKS):** Securing managed Kubernetes clusters, pod/network isolation, and authentication.
- **Azure Container Registry (ACR):** Managing and securing private container images.
- **Network Isolation, Monitoring & Authentication Services:** Locking down compute/storage communication and auditing access.

### Unit IV: Manage Security Operations
Focuses on governance, secrets management, access control, and business continuity:
- **Security Policies & Azure Blueprints:** Enforcing compliant infrastructure standards and repeatable security settings at scale.
- **Deployed Security Infrastructure:** Auditing and maintaining security baselines across subscriptions.
- **Azure Key Vault (AKV) & HSM:** Storing secrets, encryption keys, and managing **Hardware Security Modules (HSM)** and **Certificates**.
- **Role-Based Access Control (RBAC):** Granting least-privilege access to Azure resources.
- **Backup & Recovery Solutions:** Configuring Virtual Machine backups and disaster recovery using **Azure Recovery Services Vault**.

### Unit V: Data Collection Rule (DCR) & Threat Monitoring
Covers observability, telemetry ingestion, and cloud-native security monitoring:
- **Data Collection Rules (DCR):** Defining what telemetry/logs are collected and where they are routed.
- **Log Analytics Workspace & Azure Storage Account:** Centralizing diagnostic logs, metrics, and long-term audit storage.
- **Microsoft Defender for Cloud:** Posture management (CSPM), security recommendations, and workload protection.
- **Microsoft Sentinel:** Cloud-native SIEM/SOAR for threat hunting, alert correlation, and automated incident response.

### Unit VI: Emerging Trends and Best Practices in Cloud Security
Explores next-generation security paradigms and proactive governance:
- **Emerging Technologies:** Artificial Intelligence (AI) in cloud security, edge computing security, and quantum cryptography.
- **Secure Cloud Deployment:** Integrating security checks into deployment workflows.
- **Proactive Security Posture:** Conducting regular security audits, continuous vulnerability assessments, and remediation.

---

## 🧪 List of Practicals / Experiments

| # | Practical Title | Key Objectives & Tasks | Primary Services / Concepts |
| :-: | :--- | :--- | :--- |
| **1** | [**Set Up a Cloud Environment**](./practical-01-cloud-environment.md) | Analyze shared responsibility models and identify cloud security challenges across deployment models. | Cloud Fundamentals, Shared Responsibility |
| **2** | [**Identity and Access Management in Azure**](./practical-02-iam-entra-mfa.md) | Create and manage users, groups, and roles in Azure Active Directory (AAD); enable Multi-Factor Authentication (MFA). | Azure AD (Entra ID), RBAC, MFA |
| **3** | [**Configure Secure Networking in Azure**](./practical-03-vnet-nsg-udr.md) | Set up an Azure Virtual Network (VNet); configure Network Security Groups (NSGs) and User-Defined Routes (UDRs). | Azure VNet, Subnets, NSGs, UDRs |
| **4** | [**Advanced Security with Azure Firewall and WAF**](./practical-04-firewall-waf.md) | Set up Azure Firewall for network-level security and configure Web Application Firewall (WAF) for app-layer defense. | Azure Firewall, Application Gateway / WAF |
| **5** | **Secure Access Management for Azure VMs** | Configure Just-in-Time (JIT) access for Azure Virtual Machines to eliminate standing open management ports. | Microsoft Defender for Cloud, JIT VM Access, Bastion |
| **6** | **Secure Container Orchestration and Instances** | Deploy and secure Azure Kubernetes Service (AKS) and secure Azure Container Instances (ACI). | AKS, ACI, ACR, Network Isolation |
| **7** | **Backup and Recovery Solutions in Azure** | Implement backup policies and disaster recovery strategies for Azure resources. | Recovery Services Vault, Azure Backup |
| **8** | **Secure AWS S3 Storage and Data Transit** | Apply access/encryption security measures to AWS S3 buckets and configure secure data transit protocols (TLS/HTTPS). | AWS S3, Bucket Policies, Encryption in Transit |
| **9** | **Enable DDoS Protection in Azure** | Set up and manage Distributed Denial of Service (DDoS) protection plans for virtual networks. | Azure DDoS Protection Standard |
| **10** | **Cloud Vulnerability Assessment and AI-Driven Security** | Conduct a cloud vulnerability assessment and apply AI-driven security measures to remediate identified risks. | Defender for Cloud, Vulnerability Assessment, AI Security |

---

## 🧰 Core Services & Tools Cheat Sheet

| Category | Technologies Covered |
| :--- | :--- |
| **Identity & Governance** | Azure Active Directory (Microsoft Entra ID), MFA, RBAC, Azure Policy, Azure Blueprints |
| **Network Virtualization** | Azure Virtual Network (VNet), Subnets, NSGs, ASGs, User-Defined Routes (UDRs) |
| **Perimeter & App Defense** | Azure Firewall, Web Application Firewall (WAF), Azure DDoS Protection Standard |
| **Compute & Containers** | Azure Virtual Machines, Azure Bastion, JIT VM Access, AKS, ACI, Azure Container Registry (ACR) |
| **Secrets, Keys & Backup** | Azure Key Vault (AKV), Hardware Security Modules (HSM), Certificates, Recovery Services Vault |
| **Monitoring & SIEM** | Data Collection Rules (DCR), Log Analytics Workspace, Azure Storage, Microsoft Defender for Cloud, Microsoft Sentinel |
| **Multi-Cloud Storage** | AWS S3 Security & Secure Data Transit Protocols |

---

## 🚀 Getting Started (For Newcomers)

If you want to replicate or practice these labs yourself, you will need:

1. **Microsoft Azure Account:** An active Azure subscription (Azure Free Account or Azure for Students works for most labs; note that services like Azure Firewall, DDoS Protection Standard, and AKS incur hourly charges—remember to clean up resource groups after each lab).
2. **AWS Account (for Practical 8):** An AWS Free Tier account to practice S3 bucket security and encryption in transit.
3. **Tools (Optional but Recommended):**
   - [Azure Portal](https://portal.azure.com/) (Web UI)
   - [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (`az`)
   - [kubectl](https://kubernetes.io/docs/tasks/tools/) (for AKS labs)
4. **Foundational Lab Guides (Practical Basics):**
   - [Practical Basics: Creating an Azure Resource Group](./practical-basics.md)
   - [Practical Basics: Creating an Azure Storage Account](./practical-basics-storage-account.md)

---

## 📖 References & Important Documentation

> [!IMPORTANT]
> **Official Microsoft Azure Documentation (Must-Read):**  
> 👉 [https://learn.microsoft.com/en-us/azure/?product=popular](https://learn.microsoft.com/en-us/azure/?product=popular) — Complete official documentation hub for all popular Azure services, tutorials, architecture guides, and reference docs.

1. **Microsoft Azure Security Engineer Associate Documentation** — *Microsoft Certification, Microsoft* ([Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/azure-security-engineer/))
2. [Microsoft Azure Official Documentation (Popular Services Hub)](https://learn.microsoft.com/en-us/azure/?product=popular)
3. [Azure Network Security Documentation](https://learn.microsoft.com/en-us/azure/security/fundamentals/network-overview)
4. [Microsoft Defender for Cloud Documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
5. [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)

---

<p align="center">
  Maintained by <a href="https://github.com/viveksahu4">Vivek Sahu</a>
</p>
