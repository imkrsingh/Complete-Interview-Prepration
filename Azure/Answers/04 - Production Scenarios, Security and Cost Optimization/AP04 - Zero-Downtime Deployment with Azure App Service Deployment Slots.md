# AP04. Zero-Downtime Deployment with Azure App Service Deployment Slots

**Interview Answer (Simple):**
**Deployment Slots** in Azure App Service (available on Standard/Premium tiers) let you run a **Staging** slot alongside your **Production** slot under the same App Service Plan. Your CI/CD pipeline deploys the new Node.js build to the `staging` slot, runs smoke tests and warms up the app, and then performs a **Slot Swap**. Azure swaps the virtual IPs instantaneously—giving **zero downtime** and an instant 1-click swap-back if production errors spike.

**Key Points:**
- **Warm-Up Before Swap:** Azure hits the staging slot's root/health URL and waits for a `200 OK` before swapping traffic—preventing cold-start latency for live users.
- **Slot Settings:** Mark environment variables like `NODE_ENV` or DB connection strings as **"Deployment slot setting"** (sticky) if staging and prod use different databases.
- **Container Apps Equivalent:** Azure Container Apps supports **Revisions & Traffic Splitting** (e.g., 90% v1, 10% v2 canary).

**Example:**
```text
CI/CD -> Deploy v2 to [Staging Slot] -> Smoke Test & Warm-up OK
      -> az webapp deployment slot swap (Staging <-> Production) -> 0s Downtime!
```

**Hindi Summary:**
App Service Deployment Slots se aap naya code pehle `staging` slot par deploy aur warm-up karte hain, phir instant **Swap** karte hain. Isse zero downtime milta hai aur bug aane par 1 click mein wapas purane slot par swap kar sakte hain.
