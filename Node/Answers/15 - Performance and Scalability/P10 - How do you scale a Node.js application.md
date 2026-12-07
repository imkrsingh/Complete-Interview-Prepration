# P10. How do you scale a Node.js application?

**Interview Answer (Simple):**
I scale a Node.js app step by step instead of over-engineering early. First, I optimize slow database queries and use PM2 cluster mode so one machine uses all its CPU cores. Next, I make the app stateless by moving user sessions to Redis and file uploads to S3, which lets me scale horizontally by adding more servers behind a load balancer. Finally, I add Redis caching, background queues for heavy jobs, and database read replicas as traffic grows.

**Key Points:**
- Start by optimizing DB queries, caching in Redis, and enabling PM2 cluster mode across all cores.
- Make the app stateless (sessions in Redis, files in S3) so any server can handle any user.
- Scale horizontally with multiple instances behind a load balancer and auto-scaling rules.
- Offload heavy tasks (emails, PDFs, video processing) to queues like BullMQ or RabbitMQ.
- Scale the database using connection pooling, read replicas for reads, and sharding if needed.

**Example:**
```text
Users -> Load Balancer -> Node Instances (PM2 / Docker)
                             |-> Redis (Cache & Sessions)
                             |-> Queue (Background Jobs)
                             |-> DB Primary -> Read Replicas
```

**Hindi Summary:**
Node.js app ko scale karne ke liye pehle queries optimize karo aur PM2 cluster mode se ek machine ke saare cores use karo.
Phir app ko stateless banao (sessions Redis mein, files S3 par) aur load balancer ke peeche multiple servers (horizontal scaling) add karo.
Heavy kaam queues mein offload karo aur database ke liye Redis caching, connection pooling aur read replicas use karo.
