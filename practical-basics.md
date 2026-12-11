# Practical Basics: Creating an Azure Resource Group

Before starting any hands-on practical in Microsoft Azure (Virtual Networks, Firewalls, Virtual Machines, AKS, Key Vault, etc.), the first step is to create a **Resource Group**.

A **Resource Group** is a logical container that holds related resources for an Azure solution. Keeping each lab inside a Resource Group makes it easy to manage permissions, monitor costs, and clean up all resources at once after finishing a practical.

---

## Prerequisites

- An active **Microsoft Azure** account (for example, **Azure for Students**, **Free Trial**, or **Pay-As-You-Go**).
- A modern web browser to access the Azure Portal.

---

## Step-by-Step: Create a Resource Group via Azure Portal

### Step 1: Open Azure Portal
1. Open your browser and go to the official Azure Portal:
   👉 **[https://portal.azure.com/](https://portal.azure.com/)**
2. Sign in using your Microsoft / Azure account credentials.

---

### Step 2: Search for the Resource Groups Service
1. Once you are on the Azure Portal home page, click the **Search bar** at the very top (`Search resources, services, and docs`).
2. Type **`Resource groups`**.
3. Under **Services**, click on **Resource groups**.

---

### Step 3: Start Creating a New Resource Group
1. On the **Resource groups** page, click the **`+ Create`** button in the top-left toolbar.
2. This opens the **Create a resource group** wizard on the **Basics** tab.

---

### Step 4: Configure the `Basics` Tab
Fill in the required fields carefully:

1. **Project details**
   - **Subscription:** Click the dropdown and select your active subscription.  
     *Example:* If you are using a student account, select **`Azure for Students`**.
   - **Resource group:** Enter a descriptive name for your resource group.  
     *Example:* `rg-cloud-security-lab` or `rg-practical-01`
     > **Naming Tip:** Names can include letters, numbers, underscores (`_`), hyphens (`-`), parentheses, and periods (`.`), up to 90 characters, and cannot end with a period.

2. **Resource details**
   - **Region:** Choose a geographic region that is available and allowed under your subscription.  
     *Example:* **`East Asia`** (or another region available in your subscription, such as `Central India` or `East US`).
     > **Note:** On **Azure for Students** or restricted subscriptions, only specific regions may be permitted by policy. If a region shows a policy restriction error later, pick another available region like **`East Asia`**.

---

### Step 5: `Tags` Tab *(Optional)*
1. Click **`Next : Tags >`** (or skip directly to **Review + create**).
2. Tags are optional key-value pairs that help organize resources.  
   *Example:*
   - **Name:** `Course` | **Value:** `INT328`
   - **Name:** `Purpose` | **Value:** `Cloud-Security-Lab`

---

### Step 6: Review + Create
1. Click the **`Review + create`** button at the bottom of the screen.
2. Azure runs a quick validation check on your inputs.
3. Wait until you see **`Validation passed`** at the top, and verify your summary:
   - **Subscription:** `Azure for Students` *(your selected subscription)*
   - **Resource group:** `rg-cloud-security-lab` *(your chosen name)*
   - **Region:** `East Asia` *(your chosen region)*

---

### Step 7: Create the Resource Group
1. Click the **`Create`** button at the bottom-left.
2. Wait a few seconds. You will see a notification in the top-right bell icon saying **`Resource group created`**.

---

### Step 8: Verify Your Resource Group
1. Click **`Go to resource group`** in the notification pop-up (or open **Resource groups** again and click on your newly created resource group name).
2. On the **Overview** page, confirm that the **Subscription** and **Location (Region)** match what you selected. You are now ready to deploy Azure resources inside this Resource Group!

---

## Quick Flow Summary

```text
Open https://portal.azure.com/
  └─> Top Search Bar -> Search "Resource groups" -> Select "Resource groups"
        └─> Click "+ Create"
              └─> Basics Tab:
                    • Subscription : Azure for Students (or your active subscription)
                    • Resource group: <your-rg-name> (e.g., rg-cloud-security-lab)
                    • Region       : East Asia (or an available region for your subscription)
                    └─> Click "Review + create" -> Validation passed -> Click "Create"
```

---

## Optional: Create via Azure CLI

If you prefer using the command line (or Azure Cloud Shell), you can create the exact same Resource Group with:

```bash
az group create --name rg-cloud-security-lab --location eastasia
```

---

## Important Lab Tip: Cleaning Up After Your Practical

Some Azure resources (VMs, Azure Firewall, Public IPs, AKS, DDoS Protection) consume subscription credits as long as they remain deployed. Once you finish a practical:

1. Open your **Resource group** in the Azure Portal.
2. Click **`Delete resource group`** from the top toolbar.
3. Type the **exact Resource Group name** to confirm and click **`Delete`**.
4. This removes the Resource Group and **all resources inside it** cleanly so you don't lose credits unexpectedly.
