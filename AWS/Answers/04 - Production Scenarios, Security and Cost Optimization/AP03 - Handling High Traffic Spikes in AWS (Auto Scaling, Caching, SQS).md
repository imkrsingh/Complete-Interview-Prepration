# AP03. Handling High Traffic Spikes in AWS (Auto Scaling, Caching, SQS)

**Interview Answer (Simple):**
To survive a 10x traffic spike (like a flash sale), you combine **caching at the edge**, **horizontal scaling**, and **async queuing**. First, put **CloudFront** in front to absorb static and cacheable traffic, and **WAF** to block bots. Second, cache hot DB reads in **ElastiCache Redis** so RDS doesn't get overwhelmed. Third, configure **ALB + Auto Scaling (ECS/EC2)** with pre-warmed minimum capacity, and push heavy tasks (emails, invoices, webhooks) into **SQS** so APIs stay fast.

**Key Points:**
- **Edge Protection:** CloudFront + AWS WAF rate-based rules stop bots before they hit your VPC.
- **Database Protection:** ElastiCache Redis for read caching + **RDS Proxy** to prevent connection exhaustion.
- **Queue-Based Load Leveling:** Accept orders fast, push non-critical work to **SQS**, let workers process at a steady pace.
- **Pre-Scale:** For scheduled sales, use **Scheduled Scaling** 30 minutes early instead of waiting for CPU alarms.

**Example:**
```text
Spike (10x) -> CloudFront + WAF -> ALB -> Auto Scaling ECS
                                             ├── Read Cache -> ElastiCache Redis
                                             ├── Write DB   -> RDS Proxy -> RDS
                                             └── Heavy Jobs -> SQS -> Workers
```

**Hindi Summary:**
Traffic spike handle karne ke liye 4 layers lagate hain: CloudFront + WAF (edge par), ElastiCache Redis + RDS Proxy (DB bachane ke liye), Auto Scaling (extra servers), aur SQS (heavy background jobs decouple karne ke liye).
