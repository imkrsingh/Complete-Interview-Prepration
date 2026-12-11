# AP03. Handling High Traffic Spikes in Azure (Autoscale, Redis, Service Bus)

**Interview Answer (Simple):**
To handle a sudden traffic surge (like a sale or viral event) on Azure, protect your backend in layers:
1. **Edge Layer:** Put **Azure Front Door + WAF** in front to cache static content and block bot floods.
2. **Cache Layer:** Cache hot reads and rate-limit counters in **Azure Cache for Redis**.
3. **Compute Layer:** Enable **Autoscale** on App Service / Container Apps (with pre-warmed minimum instances for known events).
4. **Async Layer:** Push heavy operations (invoices, emails, webhooks) into **Azure Service Bus** so HTTP APIs respond in milliseconds.

**Key Points:**
- **Autoscale Rules:** Scale out on CPU > 70%, HTTP Queue Length, or custom Application Insights metrics; set cooldown periods to avoid flapping.
- **Scheduled Scaling:** For planned sales, scale out 15–30 minutes beforehand.
- **Database Protection:** Scale Azure SQL vCores or use **Read Scale-Out**; in Cosmos DB, use **Autoscale RU/s** to handle burst traffic without `429 TooManyRequests` throttling.

**Example:**
```text
10x Spike -> Azure Front Door (WAF + Cache)
               └──> Autoscale App Service / ACA
                      ├── Reads  -> Azure Cache for Redis
                      ├── Writes -> Azure SQL / Cosmos DB (Autoscale RU/s)
                      └── Jobs   -> Azure Service Bus -> Worker Functions
```

**Hindi Summary:**
Traffic spike handle karne ke liye Front Door + WAF (edge par), Azure Cache for Redis (DB load kam karne ke liye), Autoscale (App Service/ACA), aur Service Bus (heavy tasks async karne ke liye) combine karte hain.
