# AZ05. What is Azure Front Door (CDN) and Azure DNS

**Interview Answer (Simple):**
**Azure DNS** is a managed DNS hosting service for your domain names (like `api.myapp.com`), supporting A, CNAME, and Alias records. **Azure Front Door** is Azure's global Layer 7 CDN, load balancer, and WAF combined—it terminates SSL at Microsoft's Edge Locations closest to users, caches static assets from Blob Storage, and routes dynamic `/api/*` traffic over Microsoft's fast private backbone to your backend in one or multiple regions with automatic failover.

**Key Points:**
- **Azure Front Door:** Global HTTP/HTTPS entry point with CDN caching, SSL offloading, and **WAF** (bot/SQLi/XSS protection).
- **Multi-Region Failover:** Automatically routes users to a healthy backup region if the primary region goes down.
- **Private Link Integration:** Front Door can connect directly to private origins without exposing them publicly.
- **Azure DNS:** High-availability DNS; note that it does not do domain registration (you still buy the domain from a registrar or App Service Domains).

**Example:**
```text
User -> Azure DNS (myapp.com) -> Azure Front Door (Edge Cache + WAF)
                                   ├── /assets/* -> Blob Storage
                                   └── /api/*    -> App Service / AKS (Primary/Backup Region)
```

**Hindi Summary:**
Azure DNS domain resolution handle karta hai. Azure Front Door global CDN + Layer 7 Load Balancer + WAF hai jo static content Edge par cache karta hai aur multi-region API traffic ko fast route karta hai.
