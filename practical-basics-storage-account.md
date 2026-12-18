# Practical Basics: Creating an Azure Storage Account

An **Azure Storage Account** provides a unique namespace in Microsoft Azure to store your cloud data objects—including **Blobs (object storage)**, **File Shares**, **Queues**, and **Tables**. In cloud security and monitoring labs (such as Log Analytics archiving, Data Collection Rules, diagnostics, and secure data access), creating a Storage Account is a core foundational task.

This guide explains all **requirements**, **configuration options**, and **step-by-step instructions** to create an Azure Storage Account using the Azure Portal, based on official Microsoft Learn documentation.

---

## 1. Prerequisites & Requirements

Before creating a Storage Account, verify the following requirements:

### A. Subscription, Resource Group & Region
- **Active Azure Subscription:** An active account such as **Azure for Students**, **Free Trial**, or **Pay-As-You-Go**.
- **Resource Group:** An existing Resource Group (see [Practical Basics: Creating an Azure Resource Group](./practical-basics.md)) or permission to create a new one.
- **Supported Region:** Select an Azure region allowed under your subscription (for example, **`East Asia`** or **`East US`**). Note that not all regions support every performance tier or redundancy option.

### B. Strict Naming Rules (Very Important)
Your Storage Account name becomes part of its public DNS endpoint (for example: `https://<storage-account-name>.blob.core.windows.net`). Therefore, it **must** follow these rules:
- **Length:** Between **3 and 24 characters**.
- **Allowed Characters:** **Lowercase letters (`a–z`) and numbers (`0–9`) only**. Uppercase letters, hyphens (`-`), underscores (`_`), spaces, and special characters are **not allowed**.
- **Global Uniqueness:** The name must be **globally unique across all of Azure** (no two users worldwide can use the exact same name).
  - *Good example:* `stcloudseclab001` or `vivekint328storage01`
  - *Invalid examples:* `My-Storage` (uppercase + hyphen), `st` (too short)

### C. Performance Tier & Redundancy Choices
- **Performance:**
  - **Standard (General-purpose v2):** Recommended for most workloads and labs (supports Blobs, Files, Queues, Tables; cost-effective).
  - **Premium:** SSD-backed storage for high-transaction, low-latency workloads (e.g., Premium block blobs or Premium file shares).
- **Redundancy (Data Replication):**
  - **Locally Redundant Storage (LRS):** Replicates data 3 times within a single datacenter in your primary region. **Lowest cost—recommended for student labs.**
  - **Zone-Redundant Storage (ZRS):** Replicates synchronously across 3 availability zones in the primary region.
  - **Geo-Redundant Storage (GRS / RA-GRS):** Replicates locally (LRS) and asynchronously to a paired secondary region.
  - **Geo-Zone-Redundant Storage (GZRS / RA-GZRS):** Combines ZRS in the primary region with replication to a secondary region for maximum durability.

---

## 2. Step-by-Step: Create a Storage Account in Azure Portal

### Step 1: Open Azure Portal
1. Open your browser and sign in to **[https://portal.azure.com/](https://portal.azure.com/)**.

---

### Step 2: Navigate to Storage Accounts
1. Click the **top search bar** (`Search resources, services, and docs`).
2. Type **`Storage accounts`** and select **Storage accounts** under **Services**.
3. Click **`+ Create`** in the top-left toolbar.

---

### Step 3: Configure the `Basics` Tab
1. **Project details**
   - **Subscription:** Select your active subscription (e.g., **`Azure for Students`**).
   - **Resource group:** Select an existing Resource Group (e.g., `rg-cloud-security-lab`) or click **Create new**.
2. **Instance details**
   - **Storage account name:** Enter a globally unique lowercase alphanumeric name (e.g., `stcloudseclab001`).
   - **Region:** Select an available region (e.g., **`East Asia`**).
   - **Performance:** Choose **`Standard`** (recommended for general-purpose labs).
   - **Redundancy:** Choose **`Locally-redundant storage (LRS)`** for cost-effective lab usage (or `ZRS`/`GRS` for high-availability requirements).

---

### Step 4: Configure the `Advanced` Tab (Security & Access)
Click **`Next : Advanced >`** and review the key security settings:
- **Require secure transfer for REST API operations:** Keep **Checked (Enabled)** so all connections enforce **HTTPS**.
- **Allow enabling anonymous access on individual containers:** Keep **Unchecked (Disabled)** by default to prevent accidental public data exposure.
- **Enable storage account key access:** Keep default unless your security policy enforces Microsoft Entra ID-only authorization.
- **Default access tier:** Select **`Hot`** (frequently accessed data) or **`Cool`** (infrequently accessed data).
- **Hierarchical namespace (Data Lake Storage Gen2):** Leave unchecked for standard storage labs (enable only for big-data directory hierarchies).

---

### Step 5: Configure the `Networking` Tab
Click **`Next : Networking >`** to define network access:
- **Public network access:**
  - **`Enable public access from all networks`:** Accessible over the internet (protected by authentication/keys). Easiest for initial testing.
  - **`Enable public access from selected virtual networks and IP addresses`:** Restricts access to specific Azure VNets/subnets or your IP address (recommended for network security labs).
  - **`Disable public access and use private access`:** Blocks all public traffic; requires a **Private Endpoint** inside a VNet.
- **Network routing preference:** Leave **`Microsoft network routing`** (default) so traffic stays on Microsoft's global backbone.

---

### Step 6: Configure the `Data protection` Tab
Click **`Next : Data protection >`**:
- **Recovery (Soft delete):** Keep **Enable soft delete for blobs**, **containers**, and **file shares** enabled (e.g., `7 days`) to recover accidentally deleted files.
- **Tracking (Optional):** Enable **Blob versioning** or **Blob change feed** if you need audit history of object changes.

---

### Step 7: Configure the `Encryption` Tab
Click **`Next : Encryption >`**:
- **Encryption type:**
  - **`Microsoft-managed keys (MMK)`** *(Default)*: Azure automatically encrypts all data at rest using 256-bit AES encryption.
  - **`Customer-managed keys (CMK)`**: Lets you manage your own keys inside **Azure Key Vault** or **Managed HSM**.
- **Enable infrastructure encryption:** Optional double encryption at the hardware/infrastructure layer.

---

### Step 8: Add `Tags` *(Optional)*
Click **`Next : Tags >`** and optionally add metadata pairs for organization:
- **Name:** `Course` | **Value:** `INT328`
- **Name:** `Environment` | **Value:** `Lab`

---

### Step 9: Review + Create
1. Click **`Review`** (or **`Review + create`**) at the bottom.
2. Wait for Azure validation to display **`Validation passed`**.
3. Double-check your Subscription, Resource Group, Storage Account Name, Region, Performance, and Redundancy.
4. Click **`Create`**.

---

### Step 10: Verify Deployment
1. Wait a few moments until the deployment completes (**`Your deployment is complete`**).
2. Click **`Go to resource`**.
3. On the **Overview** page, confirm the status is **Available** and explore **Data storage → Containers** or **Security + networking → Endpoints** to see your generated Blob/File/Queue/Table URLs.

---

## Quick Flow Summary

```text
Open https://portal.azure.com/
  └─> Search "Storage accounts" -> Click "+ Create"
        └─> Basics     : Subscription, Resource Group, unique lowercase name (3-24 chars), Region, Standard, LRS
        └─> Advanced   : Enforce HTTPS (Secure transfer), disable anonymous public access, Hot tier
        └─> Networking : Public access (All / Selected VNets & IPs / Private Endpoint)
        └─> Data Prot. : Soft delete enabled (7 days)
        └─> Encryption : Microsoft-managed keys (256-bit AES)
        └─> Review + create -> Validation passed -> Click "Create" -> Go to resource
```

---

## Optional: Create via Azure CLI or PowerShell

### Azure CLI
```bash
az storage account create \
  --name stcloudseclab001 \
  --resource-group rg-cloud-security-lab \
  --location eastasia \
  --sku Standard_LRS \
  --kind StorageV2 \
  --allow-blob-public-access false
```

### Azure PowerShell
```powershell
New-AzStorageAccount `
  -ResourceGroupName "rg-cloud-security-lab" `
  -Name "stcloudseclab001" `
  -Location "eastasia" `
  -SkuName "Standard_LRS" `
  -Kind "StorageV2" `
  -AllowBlobPublicAccess $false
```

---

## Lab Cleanup Tip

To avoid ongoing storage or transaction charges after completing your lab:
1. Open the **Storage account** → click **`Delete`** (or delete the parent **Resource group** if you no longer need any resources inside it).
2. Confirm by typing the Storage Account name and clicking **`Delete`**.

---

## Official Documentation References

- [Create an Azure storage account — Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create)
- [Microsoft Azure Documentation Hub](https://learn.microsoft.com/en-us/azure/?product=popular)
