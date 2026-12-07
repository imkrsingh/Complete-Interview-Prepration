# AC06. What is Azure Cache for Redis and AKS vs Container Apps (ACA)

**Interview Answer (Simple):**
**Azure Cache for Redis** (and Azure Managed Redis) is a managed in-memory cache used by Node.js apps for session storage, API caching, rate limiting, and BullMQ queues—deployable inside a VNet via Private Endpoint. For running Docker containers, **Azure Container Apps (ACA)** is serverless Kubernetes under the hood (scales to zero, built-in Dapr/KEDA, zero K8s cluster management), while **AKS (Azure Kubernetes Service)** gives you full Kubernetes control for large, complex microservices platforms.

**Key Points:**
- **Azure Cache for Redis:** Supports clustering, persistence, geo-replication, and Entra ID auth.
- **Azure Container Apps (ACA):** Best default for Node.js Docker microservices—supports HTTP/queue autoscaling (KEDA) and traffic splitting without managing K8s nodes.
- **AKS:** Managed Kubernetes control plane; choose when you need custom K8s CRDs, Helm charts, GPU pools, or multi-cloud portability.

**Example:**
```text
Simple Docker API / Microservices -> Azure Container Apps (ACA)
Full Kubernetes / Custom Infra    -> AKS (Azure Kubernetes Service)
Fast Cache / Sessions             -> Azure Cache for Redis
```

**Hindi Summary:**
Azure Cache for Redis fast caching aur sessions ke liye managed Redis deta hai. Containers ke liye Azure Container Apps (ACA) serverless aur simple hai (scale-to-zero support ke saath), jabki AKS full Kubernetes control ke liye use hota hai.
