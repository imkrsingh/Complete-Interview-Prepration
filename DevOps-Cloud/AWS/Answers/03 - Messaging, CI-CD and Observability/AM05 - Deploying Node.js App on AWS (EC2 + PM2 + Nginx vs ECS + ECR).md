# AM05. Deploying Node.js App on AWS (EC2 + PM2 + Nginx vs ECS + ECR)

**Interview Answer (Simple):**
For a quick single-server setup, you can deploy Node.js on **EC2** using **PM2** (process manager for clustering and auto-restart) behind **Nginx** (reverse proxy + SSL via Certbot). For scalable production apps, the standard approach is containerizing the Node.js app with Docker, pushing the image to **ECR (Elastic Container Registry)**, and running it on **ECS Fargate** behind an **ALB**—which gives zero-downtime rolling deploys, auto-scaling, and no OS patching.

**Key Points:**
- **EC2 + PM2 + Nginx:** Cheap and fast for small apps/MVPs, but manual scaling and server maintenance.
- **ECS Fargate + ECR + ALB:** Production-grade, serverless containers, automatic health checks, and clean CI/CD rollbacks.
- **Why Nginx/ALB in front of Node.js?** Handles TLS/HTTPS termination, gzip compression, buffering slow clients, and port 80/443 routing.
- **Graceful Shutdown:** Handle `SIGTERM` in Node.js so ECS/PM2 drains active HTTP requests before stopping.

**Example:**
```text
Option A (Simple):   Client -> Nginx (SSL) -> PM2 (Node.js Cluster) on EC2
Option B (Scalable): Client -> ALB (SSL) -> ECS Fargate Tasks (Docker from ECR)
```

**Hindi Summary:**
Chhote projects ke liye EC2 par PM2 + Nginx use karte hain. Scalable production Node.js apps ke liye Docker image ECR mein push karke ECS Fargate + ALB par chalana best rehta hai kyunki scaling aur zero-downtime deploys automatic milte hain.
