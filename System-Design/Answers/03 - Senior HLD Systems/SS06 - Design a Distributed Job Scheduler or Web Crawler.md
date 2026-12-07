# SS06. Design a Distributed Job Scheduler or Web Crawler

**Interview Answer (Simple):**
A **Distributed Job Scheduler** (like Cron at scale / BullMQ / Temporal) executes millions of delayed or recurring jobs reliably without running duplicates:
1. **Storage & Partitioning:** Store jobs with `nextRunAt` in a **sharded DB / Redis Sorted Set (ZSET)** scored by timestamp.
2. **Coordinator & Workers:** Lightweight pollers claim due jobs atomically (`ZPOPMIN` / `FOR UPDATE SKIP LOCKED`) and push them to a **Worker Queue (Kafka/SQS/BullMQ)**. Workers execute with **heartbeat/visibility timeout**, retries, and a **DLQ**.

For a **Web Crawler**: maintain a **URL Frontier** (priority + politeness queues so you don't DDoS one domain), a **Bloom Filter / Redis Set** for visited URL deduplication, and distributed fetcher workers.

**Key Points:**
- **`FOR UPDATE SKIP LOCKED` (PostgreSQL):** Lets multiple scheduler pollers pick different due jobs without blocking each other.
- **Politeness in Crawling:** Enforce per-domain rate limits (e.g., max 1 req/sec per host) and respect `robots.txt`.
- **Idempotency:** Always pass `jobId` + `scheduledTime` so if a worker crashes and retries, side effects aren't duplicated.

**Example:**
```sql
-- PostgreSQL safe multi-worker job claim
SELECT id, payload FROM jobs
WHERE status = 'PENDING' AND run_at <= NOW()
ORDER BY run_at ASC
FOR UPDATE SKIP LOCKED
LIMIT 50;
```

**Hindi Summary:**
Distributed Scheduler mein jobs ko timestamp ke hisaab se Redis ZSET ya PostgreSQL (`FOR UPDATE SKIP LOCKED`) se claim karke Worker Queue mein daalte hain. Web Crawler mein **URL Frontier** (per-domain politeness) aur **Bloom Filter** (duplicate URL check) use hota hai.
