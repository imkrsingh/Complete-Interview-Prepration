# SD01. How to Approach Any System Design Interview (4-Step Framework & Capacity Estimation)

**Interview Answer (Simple):**
Never jump straight into drawing databases in a System Design interview. Follow a structured **4-Step Framework** over 45 minutes:
1. **Clarify Requirements (5 min):** Ask about Functional requirements (core features, scope), Non-Functional requirements (latency, consistency vs availability, scale/DAU), and edge cases.
2. **Back-of-the-Envelope Estimation (5 min):** Estimate QPS (Queries Per Second), peak QPS (`2–3x`), storage per year, and bandwidth to pick the right DB and cache.
3. **High-Level Design (15 min):** Draw Client -> CDN -> Load Balancer -> API Gateway -> Services -> Cache -> DB + Queues, and define core API endpoints + DB schema.
4. **Deep Dive & Bottlenecks (15–20 min):** Address single points of failure, sharding, hot keys, race conditions, and trade-offs.

**Key Points:**
- **Quick Math Cheat Sheet:** `1 Million requests/day ≈ 12 QPS` (`86,400s ≈ 10^5s`); `100M/day ≈ 1,200 QPS`; `1 KB * 1B rows = 1 TB`.
- **Read-Heavy vs Write-Heavy:** Read-heavy (100:1) -> Cache + Read Replicas + CDN; Write-heavy -> Sharding, Kafka/Queues, LSM-tree DBs (Cassandra/DynamoDB).

**Example:**
```text
Step 1: Requirements (Functional + Non-Functional)
Step 2: Scale Math (DAU -> QPS -> Storage/yr)
Step 3: Core APIs + Schema + High-Level Diagram
Step 4: Deep Dive (Bottlenecks, Caching, Sharding, Trade-offs)
```

**Hindi Summary:**
System Design interview mein seedha diagram mat banayein. 4 steps follow karein: 1) Requirements clear karein, 2) QPS aur Storage estimate karein, 3) High-Level Architecture + APIs/DB banayein, 4) Bottlenecks, Caching aur Scaling deep-dive karein.
