# ⚡ Azure — Complete Cheat Sheet (24 Q&As)

> Every single question from **Azure** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Azure Core, Identity and Networking

### 1. [AZ01. What is Azure, Subscriptions, Resource Groups and Regions](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ01%20-%20What%20is%20Azure%2C%20Subscriptions%2C%20Resource%20Groups%20and%20Regions.md)
Microsoft Azure is a cloud platform organized in a clean hierarchy: **Management Groups -> Subscriptions -> Resource Groups -> Resources**. A **Subscription** is your billing and access boundary (for example, separating Dev/Staging from Production), while a **Resource Group** is a logical folder inside a subscription that holds related resources (like your App Service, SQL DB, and Key Vault) so you can manage, tag, or delete them together. **Regions** are geographic data center locations (like Central India or East US), and many Azure regions contain 3 isolated **Availability Zones** for high availability.

**Hindi Recall:** Azure mein resources hierarchy mein hote hain: Subscription (billing/environment boundary) -> Resource Group (ek project ke resources ka logical folder) -> Resources. Region geographic location hai aur Availability Zones high availability dete hain.

### 2. [AZ02. What is Microsoft Entra ID (Azure AD), RBAC and Managed Identities](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ02%20-%20What%20is%20Microsoft%20Entra%20ID%20(Azure%20AD)%2C%20RBAC%20and%20Managed%20Identities.md)
**Microsoft Entra ID** (formerly Azure Active Directory) is Azure's identity and authentication service for users, groups, and applications. **RBAC (Role-Based Access Control)** assigns permissions (like `Reader`, `Contributor`, or `Storage Blob Data Reader`) at a specific scope (Subscription, Resource Group, or Resource). Instead of storing secrets or connection strings in your Node.js app, you enable a **Managed Identity** on App Service, VM, or AKS so Azure automatically provides short-lived tokens to access Key Vault, Storage, or SQL securely.

**Hindi Recall:** Entra ID (purana Azure AD) identity service hai, aur RBAC permissions control karta hai. Production mein secrets hardcode karne ke bajay Managed Identity use karte hain taaki Node.js app bina password ke Key Vault ya Storage access kar sake.

### 3. [AZ03. What is Azure VNet (Subnets, NSG, VNet Peering and NAT Gateway)](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ03%20-%20What%20is%20Azure%20VNet%20(Subnets%2C%20NSG%2C%20VNet%20Peering%20and%20NAT%20Gateway).md)
An **Azure Virtual Network (VNet)** is your private isolated network in Azure, divided into **Subnets** for different tiers (like Application Gateway, Backend Apps, and Private Endpoints for databases). A **Network Security Group (NSG)** acts as a stateful firewall attached to a Subnet or NIC to allow/deny traffic by IP, port, and protocol. For private backend apps that need a fixed outbound IP to call third-party APIs, you attach an **Azure NAT Gateway**, and to connect two VNets privately, you use **VNet Peering**.

**Hindi Recall:** Azure VNet aapka private network hai jo Subnets mein divide hota hai. NSG stateful firewall ki tarah ports/IPs control karta hai, Private Endpoint databases ko public internet se chhupata hai, aur NAT Gateway static outbound IP deta hai.

### 4. [AZ04. What is Azure Blob Storage (Tiers, SAS Tokens and Lifecycle)](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ04%20-%20What%20is%20Azure%20Blob%20Storage%20(Tiers%2C%20SAS%20Tokens%20and%20Lifecycle).md)
**Azure Blob Storage** is Azure's scalable object storage for unstructured data like images, videos, logs, and backups (inside a Storage Account -> Container -> Blob). To optimize costs, it offers **Access Tiers**: **Hot** (frequent access), **Cool** (30+ days), **Cold** (90+ days), and **Archive** (offline, cheapest), managed automatically via **Lifecycle Management** rules. To let clients upload or download private files securely without sharing account keys, your backend generates time-limited **SAS (Shared Access Signature) Tokens**.

**Hindi Recall:** Blob Storage Azure ka object storage hai (AWS S3 jaisa). Cost bachane ke liye Hot/Cool/Archive tiers aur Lifecycle rules use hote hain, aur temporary secure file access/upload ke liye SAS Tokens generate karte hain.

### 5. [AZ05. What is Azure Front Door (CDN) and Azure DNS](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ05%20-%20What%20is%20Azure%20Front%20Door%20(CDN)%20and%20Azure%20DNS.md)
**Azure DNS** is a managed DNS hosting service for your domain names (like `api.myapp.com`), supporting A, CNAME, and Alias records. **Azure Front Door** is Azure's global Layer 7 CDN, load balancer, and WAF combined—it terminates SSL at Microsoft's Edge Locations closest to users, caches static assets from Blob Storage, and routes dynamic `/api/*` traffic over Microsoft's fast private backbone to your backend in one or multiple regions with automatic failover.

**Hindi Recall:** Azure DNS domain resolution handle karta hai. Azure Front Door global CDN + Layer 7 Load Balancer + WAF hai jo static content Edge par cache karta hai aur multi-region API traffic ko fast route karta hai.

### 6. [AZ06. Azure vs AWS Core Services Mapping (Quick Comparison)](../DevOps-Cloud/Azure/Answers/01%20-%20Azure%20Core%2C%20Identity%20and%20Networking/AZ06%20-%20Azure%20vs%20AWS%20Core%20Services%20Mapping%20(Quick%20Comparison).md)
Many backend developers already know AWS and get asked to compare Azure equivalents in interviews. While the cloud concepts are identical, Azure groups resources inside **Resource Groups**, uses **Entra ID** for identity, **App Service** for PaaS web apps, **Blob Storage** for object storage, **Service Bus** for enterprise messaging, and **Key Vault** for secrets. Knowing this 1-to-1 mapping lets you design architectures confidently on either cloud.

**Hindi Recall:** Agar aapko AWS aata hai toh Azure samajhna easy hai: S3 = Blob Storage, IAM = Entra ID + Managed Identity, Lambda = Azure Functions, ECS Fargate = Container Apps, SQS/SNS = Service Bus/Event Grid, aur Secrets Manager = Key Vault.

## 02 - Compute, Load Balancing and Databases

### 7. [AC01. What is Azure App Service vs Virtual Machines (VM) vs VMSS](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC01%20-%20What%20is%20Azure%20App%20Service%20vs%20Virtual%20Machines%20(VM)%20vs%20VMSS.md)
**Azure Virtual Machines (VMs)** give you full IaaS control over the OS (like AWS EC2), meaning you manage OS patches, Nginx, and PM2 yourself, while **VM Scale Sets (VMSS)** auto-scale identical VMs behind a load balancer. **Azure App Service** is a fully managed **PaaS** built specifically for web APIs and Node.js apps—you push your code or Docker container, and Azure handles OS patching, HTTPS, auto-scaling, and zero-downtime **Deployment Slots** out of the box.

**Hindi Recall:** Azure VM full IaaS server hai jahan OS aur PM2/Nginx aapko manage karna padta hai. App Service ek managed PaaS hai Node.js APIs ke liye—jismein SSL, auto-scaling aur Deployment Slots built-in milte hain.

### 8. [AC02. What is Azure Functions (Serverless, Triggers and Cold Starts)](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC02%20-%20What%20is%20Azure%20Functions%20(Serverless%2C%20Triggers%20and%20Cold%20Starts).md)
**Azure Functions** is Azure's serverless compute service (similar to AWS Lambda) where you write small event-driven functions in Node.js/TypeScript and pay only when they execute. It has built-in **Triggers** (HTTP, Timer/Cron, Blob Storage upload, Service Bus queue) and **Bindings** that connect to databases or queues with minimal boilerplate. Like all serverless platforms, the Consumption plan can experience **Cold Starts** after idle periods—which you can eliminate using the **Flex Consumption** or **Premium (EP)** plan.

**Hindi Recall:** Azure Functions serverless compute hai jo HTTP, Timer, Blob ya Service Bus triggers par chalta hai. Consumption plan mein idle hone par Cold Start ho sakta hai, jise Premium ya Flex Consumption plan se avoid karte hain.

### 9. [AC03. What is Azure Load Balancer vs Application Gateway (WAF)](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC03%20-%20What%20is%20Azure%20Load%20Balancer%20vs%20Application%20Gateway%20(WAF).md)
**Azure Load Balancer** works at **Layer 4 (TCP/UDP)** for ultra-low latency traffic distribution and static IPs within a region. **Azure Application Gateway** works at **Layer 7 (HTTP/HTTPS)**—it inspects URLs, headers, and cookies to route traffic (e.g., `/api/*` vs `/admin/*`), terminates SSL certificates, and includes a built-in **WAF (Web Application Firewall)** to block SQL injection, XSS, and bot attacks.

**Hindi Recall:** Azure Load Balancer Layer 4 (TCP/UDP) par fast forwarding karta hai. Application Gateway Layer 7 (HTTP/HTTPS) par URL routing, SSL termination aur WAF security (SQLi/XSS protection) deta hai.

### 10. [AC04. What is Azure API Management (APIM)](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC04%20-%20What%20is%20Azure%20API%20Management%20(APIM).md)
**Azure API Management (APIM)** is a centralized API Gateway and developer portal that sits in front of your microservices (App Service, Azure Functions, AKS, or external APIs). Without changing backend code, APIM enforces **JWT validation**, **rate limiting & quotas**, **IP filtering**, **response caching**, and **request/response transformation** using XML policies—and gives external consumers an interactive Swagger/OpenAPI Developer Portal.

**Hindi Recall:** APIM Azure ka API Gateway hai jo backend code badle bina JWT auth, rate limiting, caching aur API versioning handle karta hai, aur consumers ke liye ek Developer Portal bhi deta hai.

### 11. [AC05. What is Azure SQL Database vs Cosmos DB](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC05%20-%20What%20is%20Azure%20SQL%20Database%20vs%20Cosmos%20DB.md)
**Azure SQL Database** is a fully managed relational database (SQL Server engine) with built-in backups, automated tuning, high availability, and **Read Scale-Out**—best for transactional systems needing strict ACID guarantees, joins, and schemas. **Azure Cosmos DB** is a globally distributed, multi-model **NoSQL** database offering single-digit millisecond reads/writes with **multi-region replication** and **5 tunable consistency levels**, plus a **MongoDB-compatible API** for MERN apps.

**Hindi Recall:** Azure SQL managed relational DB hai (strict schema aur ACID joins ke liye). Cosmos DB globally distributed NoSQL DB hai jo millisecond latency aur multi-region writes deta hai (aur MongoDB API bhi support karta hai).

### 12. [AC06. What is Azure Cache for Redis and AKS vs Container Apps (ACA)](../DevOps-Cloud/Azure/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC06%20-%20What%20is%20Azure%20Cache%20for%20Redis%20and%20AKS%20vs%20Container%20Apps%20(ACA).md)
**Azure Cache for Redis** (and Azure Managed Redis) is a managed in-memory cache used by Node.js apps for session storage, API caching, rate limiting, and BullMQ queues—deployable inside a VNet via Private Endpoint. For running Docker containers, **Azure Container Apps (ACA)** is serverless Kubernetes under the hood (scales to zero, built-in Dapr/KEDA, zero K8s cluster management), while **AKS (Azure Kubernetes Service)** gives you full Kubernetes control for large, complex microservices platforms.

**Hindi Recall:** Azure Cache for Redis fast caching aur sessions ke liye managed Redis deta hai. Containers ke liye Azure Container Apps (ACA) serverless aur simple hai (scale-to-zero support ke saath), jabki AKS full Kubernetes control ke liye use hota hai.

## 03 - Messaging, CI-CD and Observability

### 13. [AM01. Difference between Azure Service Bus, Event Grid and Event Hubs](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM01%20-%20Difference%20between%20Azure%20Service%20Bus%2C%20Event%20Grid%20and%20Event%20Hubs.md)
Azure has three main messaging services for different jobs:
- **Azure Service Bus** is an enterprise message broker (**Queues** and **Topics/Subscriptions**) used for reliable business commands like order processing, payments, and FIFO workflows.
- **Azure Event Grid** is a lightweight serverless **event router** for reactive events (like "Blob uploaded" or "User created") that pushes notifications to Functions or webhooks.
- **Azure Event Hubs** is a **high-throughput big-data streaming** platform (similar to Apache Kafka) for millions of telemetry/log events per second.

**Hindi Recall:** Service Bus reliable business queues/topics (orders, payments) ke liye hai. Event Grid reactive event routing (file upload, DB event) ke liye hai. Event Hubs Kafka jaisa high-volume streaming platform hai logs aur telemetry ke liye.

### 14. [AM02. What is Dead Letter Queue (DLQ) in Azure Service Bus](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM02%20-%20What%20is%20Dead%20Letter%20Queue%20(DLQ)%20in%20Azure%20Service%20Bus.md)
In Azure Service Bus, every Queue and Topic Subscription automatically comes with a built-in **Dead Letter Queue (DLQ)** (`<queue>/$deadletterqueue`). When a message fails processing repeatedly—exceeding `MaxDeliveryCount` (default 10)—or expires via TTL, Service Bus automatically moves it to the DLQ instead of deleting it or blocking healthy messages. Engineers can then inspect the `DeadLetterReason`, fix the bug, and replay the message.

**Hindi Recall:** Service Bus mein har queue ke saath ek built-in Dead Letter Queue (DLQ) milti hai. Agar koi message baar-baar fail ho (`MaxDeliveryCount` exceed kare), toh woh DLQ mein chala jaata hai taaki baaki queue block na ho aur baad mein debug/replay kiya ja sake.

### 15. [AM03. What is Azure Monitor, Log Analytics and Application Insights](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM03%20-%20What%20is%20Azure%20Monitor%2C%20Log%20Analytics%20and%20Application%20Insights.md)
**Azure Monitor** is the umbrella observability platform in Azure. **Log Analytics Workspace** is the central database where logs from VMs, App Service, AKS, and Front Door are stored and queried using **KQL (Kusto Query Language)**. **Application Insights** is Azure's APM (Application Performance Monitoring) tool that you plug into your Node.js app to track live request latency, failed dependencies (SQL/Redis/HTTP), exceptions, and end-to-end distributed traces.

**Hindi Recall:** Azure Monitor poori monitoring suite hai: Log Analytics mein saare logs store hote hain (jahan KQL queries chalate hain), aur Application Insights Node.js app ka APM hai jo slow requests, exceptions aur DB dependency latency dikhata hai.

### 16. [AM04. What is Azure Key Vault (Secrets, Keys and Certificates)](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM04%20-%20What%20is%20Azure%20Key%20Vault%20(Secrets%2C%20Keys%20and%20Certificates).md)
**Azure Key Vault** is a secure cloud vault for storing **Secrets** (DB connection strings, JWT keys, API tokens), **Cryptographic Keys** (for encryption), and **SSL/TLS Certificates** (with auto-renewal). Instead of putting secrets in `.env` files or App Settings, your Node.js app uses a **Managed Identity** with RBAC (`Key Vault Secrets User`) to read secrets securely—or App Service can reference Key Vault secrets directly using `@Microsoft.KeyVault(...)` syntax.

**Hindi Recall:** Azure Key Vault secrets, encryption keys aur SSL certificates ko safely store karta hai. App Service ya AKS Managed Identity ke through bina password ke Key Vault se secrets read kar sakte hain.

### 17. [AM05. Deploying Node.js App on Azure (App Service vs Container Apps vs AKS)](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM05%20-%20Deploying%20Node.js%20App%20on%20Azure%20(App%20Service%20vs%20Container%20Apps%20vs%20AKS).md)
You have three main production paths for Node.js on Azure:
1. **Azure App Service:** Best for standard monolithic or Express APIs—push code via GitHub Actions or Docker, and get built-in SSL, Managed Identity, and zero-downtime Deployment Slots.
2. **Azure Container Apps (ACA):** Best for Dockerized microservices and background workers—serverless scaling (even to zero) with KEDA and no Kubernetes management.
3. **AKS (Azure Kubernetes Service):** Best for large multi-team platforms needing full Kubernetes control, custom Ingress/service mesh, and portability.

**Hindi Recall:** Standard Node.js API ke liye App Service sabse fast aur easy hai. Docker microservices ke liye Azure Container Apps (ACA) best default hai, aur full Kubernetes control ke liye AKS use karte hain.

### 18. [AM06. CI-CD on Azure (Azure DevOps Pipelines and GitHub Actions with OIDC)](../DevOps-Cloud/Azure/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM06%20-%20CI-CD%20on%20Azure%20(Azure%20DevOps%20Pipelines%20and%20GitHub%20Actions%20with%20OIDC).md)
You can automate deployments to Azure using either **GitHub Actions** or **Azure DevOps Pipelines (`azure-pipelines.yml`)**. The modern security best practice in both is **OIDC / Workload Identity Federation**—where the pipeline authenticates to Microsoft Entra ID using short-lived tokens instead of storing long-lived Client Secrets. On merge to `main`, the pipeline runs tests, builds and pushes a Docker image to **ACR**, and deploys to **App Service (staging slot)** or **Container Apps**.

**Hindi Recall:** Azure par CI/CD ke liye GitHub Actions ya Azure DevOps Pipelines use karte hain. Security ke liye static secret keys ke bajay OIDC (Workload Identity Federation) se login karke ACR/App Service par deploy karte hain.

## 04 - Production Scenarios, Security and Cost Optimization

### 19. [AP01. Debugging 502 or 504 Timeout on Azure App Service and Application Gateway](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP01%20-%20Debugging%20502%20or%20504%20Timeout%20on%20Azure%20App%20Service%20and%20Application%20Gateway.md)
A **502 Bad Gateway** on Azure App Service or Application Gateway usually means your Node.js app crashed on startup, is listening on the wrong `PORT`, or closed a keep-alive TCP socket before the gateway did. A **504 Gateway Timeout** means the request reached your app, but took longer than the gateway timeout (230s on App Service, default 20–30s on Application Gateway)—most often due to slow DB queries, missing NSG/Private Endpoint access, or an Event Loop freeze.

**Hindi Recall:** App Service par 502 aksar galat `PORT`, startup crash ya keep-alive socket mismatch se aata hai. 504 tab aata hai jab request gateway timeout (App Service par 230s) cross kar jaye—long jobs ko Service Bus par offload karein.

### 20. [AP02. Securing Azure Blob Storage and Uploading Files via SAS Tokens](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP02%20-%20Securing%20Azure%20Blob%20Storage%20and%20Uploading%20Files%20via%20SAS%20Tokens.md)
Never expose Storage Account Keys to clients or enable anonymous public access on production Blob containers. Instead, disable **Allow Blob Anonymous Access**, serve private assets through **Azure Front Door** (using Private Link / Managed Identity), and use **User Delegation SAS Tokens** for direct browser uploads. Your Node.js backend authenticates the user, generates a short-lived SAS URL (e.g., 2 minutes, write-only for one specific blob path), and the frontend uploads directly to Azure Blob Storage.

**Hindi Recall:** Blob Storage ko private rakhein aur kabhi Storage Account Key frontend par na bhejein. Direct upload ke liye Node.js backend se short-lived User Delegation SAS Token generate karke browser se direct Blob Storage par PUT karwayein.

### 21. [AP03. Handling High Traffic Spikes in Azure (Autoscale, Redis, Service Bus)](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP03%20-%20Handling%20High%20Traffic%20Spikes%20in%20Azure%20(Autoscale%2C%20Redis%2C%20Service%20Bus).md)
To handle a sudden traffic surge (like a sale or viral event) on Azure, protect your backend in layers:
1. **Edge Layer:** Put **Azure Front Door + WAF** in front to cache static content and block bot floods.
2. **Cache Layer:** Cache hot reads and rate-limit counters in **Azure Cache for Redis**.
3. **Compute Layer:** Enable **Autoscale** on App Service / Container Apps (with pre-warmed minimum instances for known events).
4. **Async Layer:** Push heavy operations (invoices, emails, webhooks) into **Azure Service Bus** so HTTP APIs respond in milliseconds.

**Hindi Recall:** Traffic spike handle karne ke liye Front Door + WAF (edge par), Azure Cache for Redis (DB load kam karne ke liye), Autoscale (App Service/ACA), aur Service Bus (heavy tasks async karne ke liye) combine karte hain.

### 22. [AP04. Zero-Downtime Deployment with Azure App Service Deployment Slots](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP04%20-%20Zero-Downtime%20Deployment%20with%20Azure%20App%20Service%20Deployment%20Slots.md)
**Deployment Slots** in Azure App Service (available on Standard/Premium tiers) let you run a **Staging** slot alongside your **Production** slot under the same App Service Plan. Your CI/CD pipeline deploys the new Node.js build to the `staging` slot, runs smoke tests and warms up the app, and then performs a **Slot Swap**. Azure swaps the virtual IPs instantaneously—giving **zero downtime** and an instant 1-click swap-back if production errors spike.

**Hindi Recall:** App Service Deployment Slots se aap naya code pehle `staging` slot par deploy aur warm-up karte hain, phir instant **Swap** karte hain. Isse zero downtime milta hai aur bug aane par 1 click mein wapas purane slot par swap kar sakte hain.

### 23. [AP05. Azure Cost Optimization Tips for Startups and Backend Teams](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP05%20-%20Azure%20Cost%20Optimization%20Tips%20for%20Startups%20and%20Backend%20Teams.md)
Common Azure bill killers are oversized App Service Plans, idle VMs/SQL databases in Dev/Test, high Log Analytics ingestion, and unoptimized Cosmos DB RU/s. You can cut costs by 30–50% using **Azure Reservations / Savings Plans** (1- or 3-year) for steady prod workloads, **Azure SQL Serverless** (auto-pauses dev DBs), **Spot VMs** for batch jobs, **Azure Container Apps** (scales to zero when idle), and **Blob Lifecycle rules** to move old files to Cool/Archive tiers.

**Hindi Recall:** Azure cost bachane ke top tarike: Prod compute par Savings Plan/Reservations, Dev SQL par Serverless auto-pause, Blob Storage par Cool/Archive lifecycle rules, aur Log Analytics retention limit set karein.

### 24. [AP06. Common Azure Interview Scenarios for Node.js Developers](../DevOps-Cloud/Azure/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP06%20-%20Common%20Azure%20Interview%20Scenarios%20for%20Node.js%20Developers.md)
In Node.js + Azure interviews, expect practical troubleshooting scenarios:
- **App Service restarts or sleeps after inactivity:** Enable `Always On` (on Basic+ plan) and check Application Insights / Log Stream for uncaught exceptions or `OOM`.
- **Key Vault / Storage works locally but fails in Azure:** Locally `DefaultAzureCredential` uses your `az login`, but in Azure you forgot to enable **Managed Identity** or assign the RBAC role (`Key Vault Secrets User`).
- **Cosmos DB throws `429 TooManyRequests`:** You hit the provisioned RU/s limit or have a bad partition key causing a **hot partition**—use Autoscale RU/s and choose a high-cardinality partition key.

**Hindi Recall:** Node.js + Azure ke classic interview scenarios: Local pe chale par Azure pe fail ho toh Managed Identity RBAC check karein, App Service idle par sleep kare toh `Always On` enable karein, aur Cosmos DB 429 aaye toh RU/s ya Partition Key fix karein.

