# AP06. Common Azure Interview Scenarios for Node.js Developers

**Interview Answer (Simple):**
In Node.js + Azure interviews, expect practical troubleshooting scenarios:
- **App Service restarts or sleeps after inactivity:** Enable `Always On` (on Basic+ plan) and check Application Insights / Log Stream for uncaught exceptions or `OOM`.
- **Key Vault / Storage works locally but fails in Azure:** Locally `DefaultAzureCredential` uses your `az login`, but in Azure you forgot to enable **Managed Identity** or assign the RBAC role (`Key Vault Secrets User`).
- **Cosmos DB throws `429 TooManyRequests`:** You hit the provisioned RU/s limit or have a bad partition key causing a **hot partition**—use Autoscale RU/s and choose a high-cardinality partition key.

**Key Points:**
- **App Service Cold Sleep:** Turn on `Always On` so the Node.js process stays warm.
- **Managed Identity RBAC:** RBAC propagation can take 1–5 minutes; always verify both Identity ON + Role Assigned at the right scope.
- **Cosmos DB `429`:** Use the official `@azure/cosmos` SDK (has built-in retry on 429) and fix hot partition keys.
- **VNet Integration:** If App Service needs to reach a Private Endpoint (SQL/Redis), enable **VNet Integration** on the App Service.

**Example:**
```text
Symptom -> Root Cause -> Fix
- Auth fails in prod (works local) -> Missing Managed Identity RBAC -> Assign Role in IAM
- App Service sleeps when idle     -> Always On is OFF               -> Enable Always On
- Cosmos DB 429 errors             -> Low RU/s or Hot Partition      -> Autoscale + better Partition Key
- Cannot reach Private SQL/Redis   -> No VNet Integration            -> Enable Outbound VNet Integration
```

**Hindi Summary:**
Node.js + Azure ke classic interview scenarios: Local pe chale par Azure pe fail ho toh Managed Identity RBAC check karein, App Service idle par sleep kare toh `Always On` enable karein, aur Cosmos DB 429 aaye toh RU/s ya Partition Key fix karein.
