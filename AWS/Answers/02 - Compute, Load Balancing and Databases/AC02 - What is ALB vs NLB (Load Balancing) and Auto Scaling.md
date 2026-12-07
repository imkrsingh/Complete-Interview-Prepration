# AC02. What is ALB vs NLB (Load Balancing) and Auto Scaling

**Interview Answer (Simple):**
An **Application Load Balancer (ALB)** operates at **Layer 7 (HTTP/HTTPS)** and can route traffic based on URL paths (`/api/*`, `/auth/*`), hostnames, or headers, and handles SSL termination. A **Network Load Balancer (NLB)** operates at **Layer 4 (TCP/UDP)** for ultra-low latency, static IPs, and millions of requests per second. **Auto Scaling Groups (ASG)** automatically add or remove EC2 instances based on metrics like CPU usage or ALB request count per target, and replace unhealthy instances automatically.

**Key Points:**
- **ALB (Layer 7):** Best for REST APIs, microservices path routing, WebSockets, and HTTPS termination (ACM).
- **NLB (Layer 4):** Best for ultra-low latency, raw TCP/gRPC, or when you need a static IP for whitelisting.
- **Health Checks:** ALB pings `/health` on your Node.js app; if it fails, traffic stops going to that instance.
- **Auto Scaling:** Target Tracking policy (e.g., keep average CPU at 60% or 1000 requests/target).

**Example:**
```text
Client (HTTPS) -> ALB (Path: /api/*) -> Target Group -> ASG (Min: 2, Max: 10 EC2s)
```

**Hindi Summary:**
ALB Layer 7 (HTTP/HTTPS) par kaam karta hai aur URL path ke hisaab se routing + SSL termination karta hai. NLB Layer 4 (TCP) par ultra-fast traffic ke liye hota hai. Auto Scaling load badhne par naye servers automatically add aur kam hone par remove kar deta hai.
