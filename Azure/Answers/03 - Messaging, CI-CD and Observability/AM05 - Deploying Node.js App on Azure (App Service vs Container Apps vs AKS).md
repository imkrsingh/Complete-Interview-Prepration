# AM05. Deploying Node.js App on Azure (App Service vs Container Apps vs AKS)

**Interview Answer (Simple):**
You have three main production paths for Node.js on Azure:
1. **Azure App Service:** Best for standard monolithic or Express APIs—push code via GitHub Actions or Docker, and get built-in SSL, Managed Identity, and zero-downtime Deployment Slots.
2. **Azure Container Apps (ACA):** Best for Dockerized microservices and background workers—serverless scaling (even to zero) with KEDA and no Kubernetes management.
3. **AKS (Azure Kubernetes Service):** Best for large multi-team platforms needing full Kubernetes control, custom Ingress/service mesh, and portability.

**Key Points:**
- **Container Registry (ACR):** Store private Docker images in **Azure Container Registry (ACR)** and pull them using Managed Identity (`AcrPull` role).
- **Port Configuration:** On App Service Linux, set `PORT` or `WEBSITES_PORT` (e.g., `3000`) so Azure's reverse proxy routes traffic properly.
- **Graceful Shutdown:** Handle `SIGTERM` in Node.js to close HTTP servers and DB pools cleanly during slot swaps or scale-in.

**Example:**
```text
Monolith / Express API     -> Azure App Service (+ Deployment Slots)
Docker Microservices       -> Azure Container Apps (ACR + KEDA Autoscale)
Enterprise K8s Platform    -> AKS (Azure Kubernetes Service)
```

**Hindi Summary:**
Standard Node.js API ke liye App Service sabse fast aur easy hai. Docker microservices ke liye Azure Container Apps (ACA) best default hai, aur full Kubernetes control ke liye AKS use karte hain.
