# SD02. Scalability, Vertical vs Horizontal Scaling and Load Balancers (L4 vs L7)

**Interview Answer (Simple):**
**Vertical Scaling (Scale Up)** means upgrading one server with more CPU and RAM—simple, but hits a hardware ceiling and has a single point of failure. **Horizontal Scaling (Scale Out)** means adding more commodity servers behind a **Load Balancer**—requiring **stateless** backend services (storing sessions in Redis, not server RAM). A **Layer 4 Load Balancer (NLB)** routes raw TCP/UDP packets ultra-fast by IP/port, while a **Layer 7 Load Balancer (ALB/Nginx)** inspects HTTP URLs, headers, and cookies for smart routing (`/api/*` vs `/auth/*`) and SSL termination.

**Key Points:**
- **Stateless Rule:** Never store user sessions or uploaded files on local server disk if you want Horizontal Scaling.
- **LB Algorithms:** Round Robin, Weighted Round Robin, Least Connections (best for uneven request durations), and IP Hash.
- **Health Checks:** Load Balancer periodically pings `/health` and removes crashed instances automatically.

**Example:**
```text
L7 Load Balancer (SSL + Path Routing)
  ├── /api/orders/* -> Orders Cluster (3 stateless Node.js pods)
  └── /api/users/*  -> Users Cluster (2 stateless Node.js pods)
```

**Hindi Summary:**
Vertical Scaling matlab ek hi machine ka CPU/RAM badhana (limit hoti hai). Horizontal Scaling matlab Load Balancer ke peeche multiple stateless servers lagana. L4 LB TCP par ultra-fast kaam karta hai, aur L7 LB HTTP URLs/headers dekh kar route karta hai.
