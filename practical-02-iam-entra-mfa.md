# Practical 02: Identity and Access Management (IAM) in Azure — Microsoft Entra ID, RBAC & MFA

> **Objective:** Understand **Microsoft Entra ID** (formerly Azure Active Directory / Azure AD), distinguish between **Azure RBAC roles** and **Microsoft Entra roles**, create users and security groups, assign IAM roles using the principle of least privilege, and configure **Multi-Factor Authentication (MFA)**.

---

## 1. What is Microsoft Entra ID?

**Microsoft Entra ID** (previously called **Azure Active Directory / Azure AD**) is Microsoft's cloud-based **Identity and Access Management (IAM)** service. It acts as the central directory and authentication backbone for the Azure Portal, Microsoft 365, and thousands of SaaS and custom applications.

### Core Building Blocks of Microsoft Entra ID

| Component | Meaning | Beginner Explanation |
| :--- | :--- | :--- |
| **Tenant** | Dedicated directory instance | Your organization's isolated Microsoft Entra ID boundary containing users, groups, domains, and app registrations. |
| **Users** | Human or guest accounts | Identities representing employees, students, or external B2B guests who sign in to access resources. |
| **Groups** | Logical collections of identities | Used to assign permissions to many users at once instead of one by one. |
| **Service Principals & Managed Identities** | Non-human identities | Identities used by apps, scripts, VMs, or Azure services to authenticate securely without hardcoded passwords. |

### Group Types in Microsoft Entra ID
1. **Security Groups:** Used to manage access to Azure resources, applications, and permissions. Can contain users, devices, service principals, and nested groups.
2. **Microsoft 365 Groups:** Used for team collaboration (shared mailbox, calendar, Teams/SharePoint); can contain users only.
- **Membership Types:** **Assigned** (manually add/remove members) or **Dynamic** (automatically add/remove based on user attributes like department or role; requires Entra ID P1/P2).

---

## 2. How Azure IAM / RBAC Works

**Azure Role-Based Access Control (Azure RBAC)** is the authorization system built on Azure Resource Manager (ARM) that controls **who** has access to **Azure resources**, **what** they can do with them, and **where** that access applies.

Every IAM role assignment consists of **3 elements**:

$$\text{Security Principal} + \text{Role Definition} + \text{Scope} = \text{Role Assignment}$$

1. **Security Principal (Who):** A User, Group, Service Principal, or Managed Identity. *(Best practice: assign roles to **Groups**, not individual users.)*
2. **Role Definition (What permissions):** A collection of allowed actions (read, write, delete).
3. **Scope (Where it applies):** Azure RBAC uses a **4-level inheritance hierarchy** (parent permissions automatically flow down to child levels):

```text
Management Group (Highest)
  └─> Subscription
        └─> Resource Group
              └─> Individual Resource (e.g., VM, Storage Account, VNet)
```

---

## 3. Essential Built-In Azure RBAC Roles

| Built-In Role | What It Allows | When to Use |
| :--- | :--- | :--- |
| **Owner** | Full access to all resources, **plus** the ability to assign/manage IAM access for others. | Subscription or Resource Group administrators. |
| **Contributor** | Full access to create and manage all resources, **cannot** grant IAM access to others. | Developers or lab engineers deploying resources. |
| **Reader** | View all resources, **cannot** make any changes. | Auditors, reviewers, or monitoring users. |
| **User Access Administrator** | Manage user access (IAM role assignments) without necessarily creating/editing resources. | Dedicated IAM/security administrators. |
| **Resource-Specific Roles** | e.g., *Virtual Machine Contributor*, *Storage Blob Data Contributor*, *Network Contributor*. | **Least privilege:** Grant access only to the exact service needed. |

---

## 4. Crucial Concept: Azure Roles vs. Microsoft Entra Roles

Beginners often confuse **Azure RBAC roles** with **Microsoft Entra roles**. They are **two completely separate authorization systems**:

| Comparison | Azure Roles (Azure RBAC) | Microsoft Entra Roles |
| :--- | :--- | :--- |
| **Controls Access To** | **Azure resources** (VMs, VNets, Storage Accounts, Firewalls) via Azure Resource Manager. | **Directory objects** (Users, Groups, Domains, Enterprise Apps, Conditional Access) via Microsoft Graph. |
| **Where Configured** | Under a Resource, Resource Group, or Subscription → **Access control (IAM)**. | Under **Microsoft Entra ID** → **Roles and administrators**. |
| **Examples** | `Owner`, `Contributor`, `Reader`, `Network Contributor` | `Global Administrator`, `User Administrator`, `Groups Administrator`, `Security Administrator` |
| **Default Overlap** | **None.** A Subscription `Owner` cannot create Entra ID users unless also given an Entra role. | **None.** A `Global Administrator` cannot manage Azure VMs by default (unless explicitly elevated). |

---

## 5. Multi-Factor Authentication (MFA) Options in Microsoft Entra ID

**Multi-Factor Authentication (MFA)** requires users to verify their identity using **two or more factors** (e.g., password + Microsoft Authenticator push notification, FIDO2 key, or OTP).

Microsoft Learn documents three ways to enforce MFA depending on your license tier:

| Method | License Required | How It Works |
| :--- | :--- | :--- |
| **Security Defaults** | **Free** (Included in Azure for Students) | One-click tenant-wide baseline protection. Enforces MFA registration for all users, protects admins, and blocks legacy authentication. Cannot exclude specific users. |
| **Conditional Access** | **Microsoft Entra ID P1 or P2** | Modern rule-based MFA policies (e.g., require MFA for specific groups, risky sign-ins, or untrusted networks). |
| **Per-User MFA** *(Legacy)* | Free / Paid | Toggles MFA per individual user (`Disabled` / `Enabled` / `Enforced`). Only available when Security Defaults is turned **off**. |

---

## 6. Hands-On Lab: Users, Groups, IAM Role Assignment & MFA

### Prerequisites
- An active Azure account (e.g., **Azure for Students**).
- Permissions to create users/groups in Microsoft Entra ID (e.g., **Global Administrator** or **User Administrator**) and **Owner** or **User Access Administrator** on your lab Resource Group.
- A Resource Group created beforehand (see [Practical Basics: Creating an Azure Resource Group](./practical-basics.md), e.g., `rg-cloud-security-lab`).

---

### Step 1: Open Microsoft Entra ID in Azure Portal
1. Sign in to **[https://portal.azure.com/](https://portal.azure.com/)** (or **[https://entra.microsoft.com/](https://entra.microsoft.com/)**).
2. In the Azure Portal top search bar, search for **`Microsoft Entra ID`** and select it.
3. On the **Overview** page, inspect your **Tenant ID**, **Primary domain** (e.g., `<yourname>.onmicrosoft.com`), and **License** tier.

---

### Step 2: Create a New User
1. In the left menu of **Microsoft Entra ID**, go to **Manage → Users → All users**.
2. Click **`+ New user`** → **`Create new user`**.
3. On the **Basics** tab, enter:
   - **User principal name:** e.g., `labuser1` *(select your tenant domain from the dropdown)*.
   - **Display name:** e.g., `Lab User One`.
   - **Password:** Leave **Auto-generate password** checked (or uncheck to set a custom password—copy the password safely).
   - **Account enabled:** Keep checked.
4. Click **`Review + create`**, then click **`Create`**.

---

### Step 3: Create a Security Group and Add the User
1. In **Microsoft Entra ID**, go to **Manage → Groups → All groups**.
2. Click **`+ New group`**.
3. Fill in the details:
   - **Group type:** **`Security`**
   - **Group name:** e.g., `Cloud-Security-Readers`
   - **Group description:** `Group with read-only access to the lab resource group`
   - **Membership type:** **`Assigned`**
4. Under **Members**, click **`No members selected`**, search for **`Lab User One`**, check it, and click **`Select`**.
5. Click **`Create`**.

---

### Step 4: Assign an Azure IAM Role (RBAC) on a Resource Group
Now grant the **`Reader`** role to your Security Group on your lab Resource Group (`rg-cloud-security-lab`):

1. In the Azure Portal top search bar, search for **`Resource groups`** and open **`rg-cloud-security-lab`**.
2. In the left navigation menu of the Resource Group, click **`Access control (IAM)`**.
3. Click **`+ Add`** → **`Add role assignment`**.
4. On the **`Role`** tab:
   - Under **Job function roles**, search for and select **`Reader`** (or **`Contributor`** if you want the group to deploy resources).
   - Click **`Next`**.
5. On the **`Members`** tab:
   - Under **Assign access to**, keep **`User, group, or service principal`** selected.
   - Click **`+ Select members`**.
   - Search for **`Cloud-Security-Readers`**, select the group, and click **`Select`**.
6. *(Optional)* On the **`Conditions`** tab, leave default (or configure conditions if supported by the role).
7. Click **`Review + assign`**, review the summary, and click **`Review + assign`** again to finalize.

---

### Step 5: Verify Role Assignment & Least Privilege
1. Stay on **`Access control (IAM)`** of your Resource Group and open the **`Role assignments`** tab to confirm **`Cloud-Security-Readers`** appears with the **`Reader`** role.
2. You can also click **`Check access`** (on the `Access control (IAM)` overview) → search for **`Lab User One`** → verify that the user inherits the **`Reader`** role through the **`Cloud-Security-Readers`** group!
3. *(Optional Test)* Sign in to `https://portal.azure.com/` in an Incognito/InPrivate window as `labuser1@<yourdomain>.onmicrosoft.com`:
   - Confirm the user can **view** resources inside `rg-cloud-security-lab` (`Reader`).
   - Confirm the user is **blocked** from creating or deleting resources (demonstrating **Least Privilege**).

---

### Step 6: Enable Multi-Factor Authentication (MFA)

#### Option A: Enable Security Defaults *(Recommended for Azure for Students / Entra ID Free)*
1. Go to **Microsoft Entra ID** → **Manage → Properties**.
2. Scroll down and click **`Manage security defaults`**.
3. Set **Security defaults** to **`Enabled`** and click **`Save`**.
   > *Result:* All users in the tenant (including admins and `labuser1`) will be prompted to register MFA (e.g., Microsoft Authenticator) on sign-in.

#### Option B: Create a Conditional Access MFA Policy *(Requires Microsoft Entra ID P1 or P2)*
1. Go to **Microsoft Entra ID** → **Protection → Conditional Access** (or **Security → Conditional Access**).
2. Click **`+ Create new policy`**.
3. Configure:
   - **Name:** `Require-MFA-Cloud-Security-Group`
   - **Users:** Include → Select users and groups → select **`Cloud-Security-Readers`**.
   - **Target resources:** Select **`All resources (formerly 'All cloud apps')`**.
   - **Grant:** Select **Grant access** → check **`Require multifactor authentication`** → click **`Select`**.
4. Set **Enable policy** to **`Report-only`** (to test) or **`On`**, then click **`Create`**.

#### Option C: Per-User MFA *(Legacy Fallback if Security Defaults Is Off)*
1. Go to **Microsoft Entra ID** → **Manage → Users → All users** → click **`Per-user MFA`** in the top toolbar.
2. Select **`Lab User One`** and click **`Enable`** (or **`Enforce`**).

---

## 7. Optional: Quick Azure CLI Commands

```bash
# 1. Create a Security Group
az ad group create --display-name "Cloud-Security-Readers" --mail-nickname "CloudSecurityReaders"

# 2. Assign the Reader RBAC role to the group at Resource Group scope
az role assignment create \
  --assignee "<group-object-id>" \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/rg-cloud-security-lab"
```

---

## 8. Lab Cleanup

1. Delete the test user (`Lab User One`) and test group (`Cloud-Security-Readers`) from **Microsoft Entra ID** if you no longer need them.
2. Keep **Security defaults** enabled on your personal/student tenant for ongoing account security.

---

## 9. Practical Observation & Viva Questions

1. **What are the three components of an Azure RBAC role assignment?**  
   *Answer:* **Security Principal** (who), **Role Definition** (what permissions), and **Scope** (where it applies).
2. **What is the difference between `Owner` and `Contributor` in Azure RBAC?**  
   *Answer:* Both can create and manage all resources, but **Owner** can also manage access (`IAM` role assignments) for others, whereas **Contributor** cannot.
3. **Does a Microsoft Entra `Global Administrator` automatically have access to all Azure VMs and subscriptions?**  
   *Answer:* **No.** Microsoft Entra roles manage directory objects (users/groups/apps), while Azure RBAC manages Azure resources. They are separate authorization systems by default.
4. **Why should RBAC roles be assigned to Security Groups instead of individual users?**  
   *Answer:* Assigning roles to groups simplifies administration, enforces consistent least-privilege access, and makes onboarding/offboarding users much cleaner and less error-prone.

---

## Official Documentation References (Microsoft Learn)

- [What is Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
- [What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal)
- [Azure roles, Microsoft Entra roles, and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)
- [Configure security defaults for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
