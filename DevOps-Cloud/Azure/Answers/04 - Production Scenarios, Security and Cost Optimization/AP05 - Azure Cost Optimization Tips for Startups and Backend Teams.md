# AP05. Azure Cost Optimization Tips for Startups and Backend Teams

**Interview Answer (Simple):**
Common Azure bill killers are oversized App Service Plans, idle VMs/SQL databases in Dev/Test, high Log Analytics ingestion, and unoptimized Cosmos DB RU/s. You can cut costs by 30–50% using **Azure Reservations / Savings Plans** (1- or 3-year) for steady prod workloads, **Azure SQL Serverless** (auto-pauses dev DBs), **Spot VMs** for batch jobs, **Azure Container Apps** (scales to zero when idle), and **Blob Lifecycle rules** to move old files to Cool/Archive tiers.

**Key Points:**
- **Compute:** Use **Azure Savings Plan for Compute** or **Reserved Instances** for 24/7 production; use **Container Apps** or **Functions** for spiky/idle workloads.
- **Databases:** Use **Azure SQL Serverless** for dev/staging (auto-pauses after 1 hr inactivity); use **Cosmos DB Autoscale** instead of high static provisioned RU/s.
- **Logs & Storage:** Set Log Analytics daily cap and 30-day retention; move old Blob files to Cool/Archive; delete orphaned disks and unattached Public IPs.
- **Azure Advisor & Budgets:** Set monthly budget alerts at 50%, 80%, and 100% in Cost Management.

**Example:**
```text
Quick Azure Bill Wins:
1. Dev/Staging SQL -> Serverless (Auto-pause)
2. Prod Compute    -> 1-Year Azure Savings Plan
3. Old Blobs       -> Lifecycle Rule (Hot -> Cool after 30d -> Archive after 90d)
4. Orphaned Disks  -> Cleanup via Azure Advisor
```

**Hindi Summary:**
Azure cost bachane ke top tarike: Prod compute par Savings Plan/Reservations, Dev SQL par Serverless auto-pause, Blob Storage par Cool/Archive lifecycle rules, aur Log Analytics retention limit set karein.
