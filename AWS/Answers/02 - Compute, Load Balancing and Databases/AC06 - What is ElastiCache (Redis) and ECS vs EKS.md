# AC06. What is ElastiCache (Redis) and ECS vs EKS

**Interview Answer (Simple):**
**Amazon ElastiCache** is a managed in-memory caching service supporting **Redis (Valkey)** and **Memcached**, used by Node.js apps for sub-millisecond caching, sessions, rate limiting, and BullMQ queues. For running Docker containers, **ECS (Elastic Container Service)** is AWS's simpler, native container orchestrator (especially with **Fargate** serverless mode), while **EKS (Elastic Kubernetes Service)** is managed Kubernetes—chosen when teams need cloud-agnostic K8s portability or complex multi-service workloads.

**Key Points:**
- **ElastiCache for Redis:** Supports persistence, clustering, replication, and Pub/Sub; deploy inside Private Subnets.
- **ECS + Fargate:** No EC2 servers to patch or manage; fastest way for Node.js teams to run Docker in production.
- **EKS:** Full Kubernetes control plane managed by AWS; steeper learning curve and base control-plane cost (~$73/month).

**Example:**
```text
Node.js App (ECS Fargate) ──> ElastiCache Redis (Cache / Rate Limit)
                          ──> RDS PostgreSQL (Primary Data)
```

**Hindi Summary:**
ElastiCache managed Redis deta hai fast caching aur sessions ke liye. Containers chalane ke liye ECS (especially Fargate) simple aur AWS-native hai, jabki EKS managed Kubernetes hai jo complex ya multi-cloud setups ke liye use hota hai.
