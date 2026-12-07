# AM03. What is Azure Monitor, Log Analytics and Application Insights

**Interview Answer (Simple):**
**Azure Monitor** is the umbrella observability platform in Azure. **Log Analytics Workspace** is the central database where logs from VMs, App Service, AKS, and Front Door are stored and queried using **KQL (Kusto Query Language)**. **Application Insights** is Azure's APM (Application Performance Monitoring) tool that you plug into your Node.js app to track live request latency, failed dependencies (SQL/Redis/HTTP), exceptions, and end-to-end distributed traces.

**Key Points:**
- **Application Insights (APM):** Auto-instruments Express/HTTP, PostgreSQL, MongoDB, and Redis calls; shows an **Application Map** of bottlenecks.
- **KQL (Kusto Query Language):** Fast query language in Log Analytics (e.g., filter 500 errors or slow requests > 1s).
- **Action Groups & Alerts:** Send Slack/Teams/Email alerts or trigger webhooks when error rates or CPU spike.

**Example:**
```kusto
requests
| where timestamp > ago(1h) and resultCode >= 500
| summarize errorCount = count() by name, resultCode
| order by errorCount desc
```

**Hindi Summary:**
Azure Monitor poori monitoring suite hai: Log Analytics mein saare logs store hote hain (jahan KQL queries chalate hain), aur Application Insights Node.js app ka APM hai jo slow requests, exceptions aur DB dependency latency dikhata hai.
