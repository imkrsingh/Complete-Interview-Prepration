# AZ01. What is Azure, Subscriptions, Resource Groups and Regions

**Interview Answer (Simple):**
Microsoft Azure is a cloud platform organized in a clean hierarchy: **Management Groups -> Subscriptions -> Resource Groups -> Resources**. A **Subscription** is your billing and access boundary (for example, separating Dev/Staging from Production), while a **Resource Group** is a logical folder inside a subscription that holds related resources (like your App Service, SQL DB, and Key Vault) so you can manage, tag, or delete them together. **Regions** are geographic data center locations (like Central India or East US), and many Azure regions contain 3 isolated **Availability Zones** for high availability.

**Key Points:**
- **Tenant (Entra ID):** Your organization's identity boundary.
- **Subscription:** Billing, quota, and environment isolation (Dev vs Prod).
- **Resource Group (RG):** Logical container for resources sharing the same lifecycle; deleting an RG deletes everything inside it.
- **Availability Zones:** Physically separate data centers inside a Region for 99.99% uptime SLAs.

**Example:**
```text
Entra ID Tenant (Company)
└── Prod Subscription
    └── rg-ecommerce-prod (Central India)
        ├── app-backend-api (App Service)
        ├── sql-orders-db (Azure SQL)
        └── kv-prod-secrets (Key Vault)
```

**Hindi Summary:**
Azure mein resources hierarchy mein hote hain: Subscription (billing/environment boundary) -> Resource Group (ek project ke resources ka logical folder) -> Resources. Region geographic location hai aur Availability Zones high availability dete hain.
