# ⚡ Redis & BullMQ — Complete Cheat Sheet (28 Q&As)

> Every single question from **Redis & BullMQ** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Redis Fundamentals and Data Types

### 1. [RF1. What is Redis and why is it so fast](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF01%20-%20What%20is%20Redis%20and%20why%20is%20it%20so%20fast.md)
Redis is an open-source, in-memory key-value data store used for caching, sessions, rate limiting, and queues. It is super fast because it keeps data in RAM instead of reading from disk on every request. It also uses a single-threaded event loop with non-blocking I/O, so there is no lock or context-switching overhead. Most commands take under a millisecond.

**Hindi Recall:** Redis ek in-memory key-value database hai jo data ko disk ke bajaye RAM me rakhta hai.
Single-threaded event loop aur non-blocking I/O ki wajah se isme thread locking nahi hoti, isliye response sub-millisecond me milta hai.

### 2. [RF2. Common Redis Data Types (String, Hash, List, Set, Sorted Set)](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF02%20-%20Common%20Redis%20Data%20Types%20(String%2C%20Hash%2C%20List%2C%20Set%2C%20Sorted%20Set).md)
Redis is not just a plain key-value store; its values can be rich data structures. Strings store text, JSON, or numbers, while Hashes store field-value pairs like a small object. Lists are ordered collections for queues, Sets store unique unordered items, and Sorted Sets store unique items ranked by a numeric score.

**Hindi Recall:** Redis me sirf plain text nahi, balki String, Hash, List, Set aur Sorted Set jaise data types hote hain.
Objects ke liye Hash, queues ke liye List, unique items ke liye Set aur ranking/leaderboard ke liye Sorted Set use hota hai.

### 3. [RF3. What is TTL (Expire) and Eviction Policies (LRU, LFU)](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF03%20-%20What%20is%20TTL%20(Expire)%20and%20Eviction%20Policies%20(LRU%2C%20LFU).md)
TTL (Time To Live) sets an automatic expiry time on a key so Redis deletes it after a given number of seconds. Because RAM is limited, Redis also uses eviction policies when memory hits `maxmemory`. With LRU it removes the least recently used keys, and with LFU it removes the least frequently used keys.

**Hindi Recall:** TTL kisi key ki expiry time set karta hai taaki purana data apne aap delete ho jaye.
Jab RAM full ho jati hai, tab Redis eviction policy (jaise LRU ya LFU) se kam use hone wali keys ko hata kar jagah banata hai.

### 4. [RF4. Redis Persistence (RDB Snapshots vs AOF)](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF04%20-%20Redis%20Persistence%20(RDB%20Snapshots%20vs%20AOF).md)
Even though Redis runs in RAM, it can save data to disk using RDB snapshots or AOF logs so data survives restarts. RDB takes point-in-time snapshots at intervals, which is fast to restart but can lose recent writes. AOF logs every write command, giving better durability with slightly larger files, and production setups often enable both.

**Hindi Recall:** Server restart hone par data na ude, iske liye Redis RDB snapshots aur AOF logs use karta hai.
RDB periodic backup leta hai (fast restart, thoda data loss risk), jabki AOF har write command record karta hai (zyada safe).

### 5. [RF5. Connecting Node.js to Redis (ioredis)](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF05%20-%20Connecting%20Node.js%20to%20Redis%20(ioredis).md)
In Node.js, `ioredis` is a popular, production-ready Redis client that supports promises, async/await, clustering, and automatic reconnection. You create a single shared client instance when your app starts and reuse it across routes and services. Always attach an `error` listener so transient network issues don't crash your Node process.

**Hindi Recall:** Node.js me Redis se connect karne ke liye `ioredis` use karte hain jo async/await, auto-reconnect aur cluster support deta hai.
Poore app me ek hi shared Redis instance banana chahiye aur `error` event handle karna zaroori hai.

### 6. [RF6. Common Redis CLI Commands Cheat Sheet](../Backend/Redis/Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF06%20-%20Common%20Redis%20CLI%20Commands%20Cheat%20Sheet.md)
In daily work and debugging, we use `redis-cli` to inspect keys, check TTLs, and test commands directly. Commands like `GET`, `SET`, `DEL`, and `TTL` handle basic keys, while `SCAN` safely lists keys in production without blocking Redis. Knowing `PING`, `INFO`, and `MONITOR` also helps quickly verify server health and debug live traffic.

**Hindi Recall:** Debugging ke liye `redis-cli` me `PING`, `SET`, `GET`, `TTL` aur `DEL` sabse zyada use hote hain.
Production me keys dekhne ke liye `KEYS *` ke bajaye `SCAN` use karte hain taaki server block na ho.

## 02 - Caching Patterns and Real Use Cases

### 7. [RC1. Cache-Aside Pattern in Node.js (Read-Through vs Write-Through)](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC01%20-%20Cache-Aside%20Pattern%20in%20Node.js%20(Read-Through%20vs%20Write-Through).md)
Cache-Aside (Lazy Loading) is the most common caching pattern in Node.js: the app checks Redis first, and only queries the database on a cache miss, then saves the result in Redis with a TTL. In Read-Through, the cache itself fetches from the DB on a miss. In Write-Through, every write updates both the cache and DB together so the cache stays fresh.

**Hindi Recall:** Cache-Aside me app pehle Redis check karta hai; miss hone par DB se laakar Redis me TTL ke saath save kar deta hai.
Read-Through me cache khud DB se load karta hai, aur Write-Through me write ke time cache aur DB dono ek saath update hote hain.

### 8. [RC2. Cache Invalidation Strategies (When Data Updates)](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC02%20-%20Cache%20Invalidation%20Strategies%20(When%20Data%20Updates).md)
Cache invalidation means keeping Redis in sync when the underlying database changes so users don't see stale data. The simplest and safest approach is to delete the cache key right after updating the database, then let the next read repopulate it. We also always pair this with a TTL as a safety net.

**Hindi Recall:** Jab DB me data update hota hai, toh purana cache hatane ke liye sabse safe tareeka hai DB update ke baad Redis key `DEL` kar dena.
Saath me hamesha TTL rakhna chahiye taaki agar delete miss bhi ho jaye toh kuch der me purana data expire ho jaye.

### 9. [RC3. Cache Stampede (Thundering Herd) and Cache Penetration](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC03%20-%20Cache%20Stampede%20(Thundering%20Herd)%20and%20Cache%20Penetration.md)
A Cache Stampede happens when a hot key expires and thousands of concurrent requests miss the cache at once and slam the database. We prevent it using a short distributed lock so only one request rebuilds the cache, or by refreshing early with jittered TTLs. Cache Penetration happens when requests ask for non-existent IDs repeatedly, which we fix by caching `null` with a short TTL.

**Hindi Recall:** Cache Stampede tab hota hai jab koi popular key expire ho aur saari requests ek saath DB par toot padein—ise lock ya TTL jitter se rokte hain.
Cache Penetration me fake IDs baar-baar DB hit karti hain, jiske liye `"NULL"` ko short TTL ke saath cache kar dete hain.

### 10. [RC4. Using Redis for Session Storage and JWT Blacklisting](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC04%20-%20Using%20Redis%20for%20Session%20Storage%20and%20JWT%20Blacklisting.md)
Redis is ideal for user sessions because it is fast, shared across multiple Node.js servers, and supports automatic expiry via TTL. For JWTs, since tokens are stateless and can't be revoked on their own, we store logged-out or revoked token IDs (`jti`) in a Redis blacklist until the token's remaining expiry time passes.

**Hindi Recall:** Multiple Node servers ke beech user session share karne aur TTL se auto-expire karne ke liye Redis best hai.
JWT stateless hota hai, isliye logout ya password change par token ki `jti` ko bache hue expiry time tak Redis blacklist me daal dete hain.

### 11. [RC5. Building Rate Limiting with Redis (INCR + EXPIRE)](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC05%20-%20Building%20Rate%20Limiting%20with%20Redis%20(INCR%20%2B%20EXPIRE).md)
We can build a fast Fixed-Window rate limiter in Redis using `INCR` and `EXPIRE` keyed by the user's IP or user ID. Each request increments the counter; if it's the first request (`count === 1`), we set a TTL for the window, like 60 seconds. If the count exceeds the limit, we return HTTP 429 Too Many Requests.

**Hindi Recall:** Redis me `INCR` aur `EXPIRE` se simple rate limiter banta hai—har request par IP/user ka counter badhao aur limit cross hone par 429 bhejo.
Production me `INCR` aur `EXPIRE` ko Lua script me chalana safer hota hai taaki key bina TTL ke na atke.

### 12. [RC6. Building Leaderboards with Redis Sorted Sets (ZADD, ZREVRANGE)](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC06%20-%20Building%20Leaderboards%20with%20Redis%20Sorted%20Sets%20(ZADD%2C%20ZREVRANGE).md)
Redis Sorted Sets (`ZSet`) are purpose-built for real-time leaderboards because they keep members automatically sorted by a numeric score in O(log N) time. We use `ZADD` or `ZINCRBY` to update a player's score, `ZREVRANGE` to fetch the top N players, and `ZREVRANK` to find any player's exact rank instantly.

**Hindi Recall:** Real-time leaderboard ke liye Redis Sorted Set best hai kyunki ye scores ke hisaab se data ko automatically sort rakhta hai.
`ZADD`/`ZINCRBY` se score update hota hai, `ZREVRANGE` se top players milte hain aur `ZREVRANK` se kisi user ki rank turant milti hai.

### 13. [RC7. Storing OTPs and Temporary Tokens in Redis](../Backend/Redis/Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC07%20-%20Storing%20OTPs%20and%20Temporary%20Tokens%20in%20Redis.md)
Redis is a great fit for OTPs, password-reset tokens, and email verification codes because they are short-lived and need fast lookup. We store the OTP with a strict TTL (like 5 minutes) and delete it immediately once verified so it cannot be reused. We can also track failed attempts in Redis to block brute-force guessing.

**Hindi Recall:** OTP aur reset tokens ke liye Redis best hai kyunki TTL (`EX 300`) se wo 5 minute baad apne aap expire ho jate hain.
Verify hote hi `DEL` kar dete hain taaki OTP dobara use na ho, aur alag counter se wrong attempts bhi limit kar sakte hain.

## 03 - Pub-Sub, Streams and Queues

### 14. [RP1. Redis Pub-Sub Explained (and Socket.IO Redis Adapter)](../Backend/Redis/Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP01%20-%20Redis%20Pub-Sub%20Explained%20(and%20Socket.IO%20Redis%20Adapter).md)
Redis Pub/Sub is a fire-and-forget messaging pattern where publishers send messages to a channel and all currently connected subscribers receive them in real time. In Node.js, it is commonly used with the Socket.IO Redis Adapter so multiple backend servers can broadcast WebSocket events to users connected on different instances.

**Hindi Recall:** Redis Pub/Sub ek fire-and-forget system hai jisme publisher channel par message bhejta hai aur saare active subscribers ko turant mil jata hai.
Multiple Node servers par Socket.IO events sync karne ke liye Socket.IO Redis Adapter isi Pub/Sub ko use karta hai.

### 15. [RP2. Difference between Redis Pub-Sub and Redis Streams](../Backend/Redis/Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP02%20-%20Difference%20between%20Redis%20Pub-Sub%20and%20Redis%20Streams.md)
Redis Pub/Sub is fire-and-forget: messages aren't stored, every subscriber gets every message, and offline consumers miss them. Redis Streams (`XADD` / `XREADGROUP`) is an append-only log that persists messages, supports consumer groups for load-balancing work across workers, and tracks acknowledgments (`XACK`) so messages aren't lost on crashes.

**Hindi Recall:** Pub/Sub fire-and-forget hai—message store nahi hota aur offline hone par miss ho jata hai.
Redis Streams messages ko persist karta hai, consumer groups se workers me kaam baantta hai aur `XACK` se reliable delivery deta hai.

### 16. [RP3. Background Job Queues with Redis and BullMQ](../Backend/Redis/Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP03%20-%20Background%20Job%20Queues%20with%20Redis%20and%20BullMQ.md)
In Node.js, we use BullMQ backed by Redis to offload slow tasks—like sending emails, generating PDFs, or processing videos—out of the HTTP request cycle. BullMQ stores jobs in Redis lists/hashes/sorted sets and gives us retries with exponential backoff, delayed jobs, rate limiting, and concurrency control out of the box.

**Hindi Recall:** Email bhejne ya PDF banane jaise heavy kaam HTTP request ke bahar karne ke liye Node.js me BullMQ + Redis use karte hain.
BullMQ hume retries, delayed jobs, cron scheduling aur alag worker processes me scale karne ki facility deta hai.

### 17. [RP4. Distributed Locks in Redis (SET NX PX and Redlock)](../Backend/Redis/Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP04%20-%20Distributed%20Locks%20in%20Redis%20(SET%20NX%20PX%20and%20Redlock).md)
A distributed lock ensures that only one server or worker runs a critical section—like charging a payment or preventing double booking—at a time. In single-instance Redis, we acquire a lock atomically using `SET key token NX PX 5000` (`NX` = only if not exists, `PX` = auto-expiry) and release it safely using a Lua script that checks our unique token. For multi-node Redis setups, the Redlock algorithm acquires locks across a majority of independent masters.

**Hindi Recall:** Distributed lock se ensure hota hai ki ek time par sirf ek server hi critical kaam (jaise payment) kare.
`SET NX PX` se timeout ke saath lock lete hain, aur unique token check karke Lua script se safely unlock karte hain; multi-node ke liye Redlock use hota hai.

### 18. [RP5. Redis Transactions (MULTI-EXEC) and Pipelining](../Backend/Redis/Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP05%20-%20Redis%20Transactions%20(MULTI-EXEC)%20and%20Pipelining.md)
Pipelining sends multiple Redis commands together in one network round-trip instead of waiting for each reply, which dramatically boosts throughput. `MULTI`/`EXEC` is a Redis transaction that queues commands and executes them sequentially without other clients interleaving, though unlike SQL it does not automatically roll back if a command fails mid-way.

**Hindi Recall:** Pipelining multiple commands ko ek hi network round-trip me bhejkar speed badhata hai.
`MULTI`/`EXEC` commands ko ek saath atomically chalata hai (bina beech me kisi aur client ke aaye), lekin isme SQL jaisa automatic rollback nahi hota.

## 04 - Scaling and Production

### 19. [RS1. Redis Replication (Master-Replica)](../Backend/Redis/Answers/04%20-%20Scaling%20and%20Production/RS01%20-%20Redis%20Replication%20(Master-Replica).md)
Redis Replication copies data from one Master (primary) node to one or more Replica nodes so you get read scaling and redundancy. All writes go to the Master, which asynchronously streams changes to Replicas, while Replicas are read-only by default and can serve read traffic. Because replication is asynchronous, a sudden Master crash can lose a tiny amount of un-replicated writes.

**Hindi Recall:** Redis Replication me saare writes Master par hote hain aur wo data asynchronously Replicas par copy hota rehta hai.
Isse read traffic Replicas par baant sakte hain aur backup ready rehta hai, par automatic failover ke liye Sentinel chahiye hota hai.

### 20. [RS2. Redis Sentinel for High Availability](../Backend/Redis/Answers/04%20-%20Scaling%20and%20Production/RS02%20-%20Redis%20Sentinel%20for%20High%20Availability.md)
Redis Sentinel is a monitoring and automatic failover system for Master-Replica Redis setups. Multiple Sentinel processes (usually 3 or more) watch the Master; if a quorum agrees the Master is down, they automatically promote a healthy Replica to be the new Master and notify clients like `ioredis` of the new address.

**Hindi Recall:** Redis Sentinel Master-Replica setup ko monitor karta hai aur Master down hone par automatically ek Replica ko naya Master bana deta hai.
Split-brain se bachne ke liye kam se kam 3 Sentinels chalate hain, aur `ioredis` ko Sentinel list de dete hain.

### 21. [RS3. Redis Cluster (Sharding with 16384 Hash Slots)](../Backend/Redis/Answers/04%20-%20Scaling%20and%20Production/RS03%20-%20Redis%20Cluster%20(Sharding%20with%2016384%20Hash%20Slots).md)
Redis Cluster lets you scale horizontally when data or write traffic outgrows a single Redis machine. It splits the keyspace into 16,384 hash slots (`CRC16(key) % 16384`) distributed across multiple Master nodes, each with its own Replicas for high availability. Clients like `ioredis` route each key directly to the node owning its slot.

**Hindi Recall:** Jab ek machine ki RAM ya write capacity kam padne lage, tab Redis Cluster use karte hain jo data ko 16,384 hash slots me sharding karke multiple Masters par baantta hai.
Multi-key commands ek hi shard par chalane ke liye `{user:42}` jaise hash tags use karte hain.

### 22. [RS4. Redis Best Practices and Common Pitfalls (KEYS vs SCAN, Big Keys)](../Backend/Redis/Answers/04%20-%20Scaling%20and%20Production/RS04%20-%20Redis%20Best%20Practices%20and%20Common%20Pitfalls%20(KEYS%20vs%20SCAN%2C%20Big%20Keys).md)
Because Redis is single-threaded, any slow command blocks all other clients. Never run `KEYS *` in production—use `SCAN` instead so Redis iterates in small non-blocking batches. Also avoid "Big Keys" (huge strings or million-item hashes/lists), always set TTLs on cache keys, and configure a `maxmemory-policy` so Redis doesn't crash when RAM fills up.

**Hindi Recall:** Redis single-threaded hai, isliye production me kabhi `KEYS *` mat chalao—hamesha non-blocking `SCAN` use karo.
Big keys aur bina TTL wali keys se bacho, aur bade keys delete karne ke liye `DEL` ke bajaye async `UNLINK` use karo.

## 05 - BullMQ (Node.js Job Queues)

### 23. [BM01. What is BullMQ and how does it work internally with Redis](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM01%20-%20What%20is%20BullMQ%20and%20how%20does%20it%20work%20internally%20with%20Redis.md)
**BullMQ** is the modern TypeScript/Node.js message queue and background job processing library built on top of **Redis**. Unlike simple in-memory arrays or `setTimeout`, BullMQ persists jobs in Redis so they survive server restarts and can be processed across multiple worker servers. Internally, BullMQ uses **Redis Lists, Hashes, Sorted Sets, and Streams**, along with **atomic Lua scripts** so two workers never accidentally pick up the exact same job.

**Hindi Recall:** BullMQ Node.js ki sabse popular Redis-based background job queue library hai. Yeh Redis ke Lists, Hashes, Sorted Sets aur atomic Lua scripts use karti hai taaki jobs crash ke baad bhi safe rahein aur do workers same job na uthayein.

### 24. [BM02. Queue vs Worker vs QueueEvents in BullMQ](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM02%20-%20Queue%20vs%20Worker%20vs%20QueueEvents%20in%20BullMQ.md)
BullMQ splits job processing into three clean classes:
- **`Queue` (Producer):** Used by your Express/API server to **add jobs** (`queue.add(...)`), pause/resume queues, or inspect job counts.
- **`Worker` (Consumer):** Runs in your background service (or separate container) to **pull and execute jobs** one by one (or concurrently).
- **`QueueEvents` (Observer):** Listens to global lifecycle events (`completed`, `failed`, `progress`) across all workers using Redis Streams—useful for updating WebSockets or dashboards.

**Hindi Recall:** `Queue` API server se jobs add karne ke liye hota hai, `Worker` background mein unhe execute karta hai, aur `QueueEvents` global events (`completed`, `failed`) sunne ke liye use hota hai. CPU-heavy jobs ke liye Sandboxed Processors use karte hain.

### 25. [BM03. BullMQ Job Lifecycle and Stalled Jobs (lockDuration)](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM03%20-%20BullMQ%20Job%20Lifecycle%20and%20Stalled%20Jobs%20(lockDuration).md)
When you add a job to BullMQ, it enters `waiting` (or `delayed` if scheduled for later), moves to `active` when a Worker picks it up, and finishes in `completed` or `failed`. While a job is `active`, the Worker holds a **lock** in Redis for `lockDuration` (default **30 seconds**) and automatically renews it periodically. If a Worker crashes (`OOM`) or blocks the Node.js Event Loop so long that it misses renewing the lock, BullMQ marks the job as **stalled** and re-queues it for another Worker (up to `maxStalledCount`).

**Hindi Recall:** Job `waiting -> active -> completed/failed` states se guzarta hai. Active job par worker 30s ka lock rakhta hai; agar worker crash ho ya Event Loop block ho jaye, toh job **stalled** ho kar doosre worker ko mil jaata hai. Redis RAM bachane ke liye `removeOnComplete` zaroor lagayein.

### 26. [BM04. Retries, Exponential Backoff, Rate Limiting and Concurrency](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM04%20-%20Retries%2C%20Exponential%20Backoff%2C%20Rate%20Limiting%20and%20Concurrency.md)
BullMQ handles flaky third-party APIs (like Stripe, Twilio, or SMTP) gracefully using **automatic retries** and **exponential backoff**—so instead of hammering a down API every millisecond, it waits 1s, 2s, 4s, 8s before retrying. On the Worker side, **Concurrency** controls how many jobs one Worker runs in parallel (`concurrency: 10`), while **Rate Limiting** (`limiter`) caps total jobs processed across *all* workers per second/minute to respect external API limits.

**Hindi Recall:** External APIs fail hone par BullMQ `attempts` aur `exponential backoff` (2s, 4s, 8s) se safely retry karta hai. `concurrency` ek worker mein parallel jobs control karta hai, jabki `limiter` poore cluster ki rate limit control karta hai.

### 27. [BM05. FlowProducer (Parent-Child Jobs) and Repeatable Cron Jobs](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM05%20-%20FlowProducer%20(Parent-Child%20Jobs)%20and%20Repeatable%20Cron%20Jobs.md)
Sometimes background jobs have dependencies—for example, you must resize 3 images and generate thumbnails *before* sending the final "Album Ready" notification. BullMQ's **`FlowProducer`** lets you define a **Parent-Child job tree**: all child jobs run first (in parallel across workers), and the parent job only starts once every child succeeds. For recurring tasks (like daily billing or cleanup), BullMQ **Job Schedulers** (`upsertJobScheduler` / `repeat`) run cron jobs reliably—guaranteeing only **one** worker runs each tick, unlike `node-cron` across multiple servers.

**Hindi Recall:** `FlowProducer` parent-child workflows ke liye hota hai—pehle saare child jobs complete hote hain, phir parent chalta hai. Multiple servers par `node-cron` duplicate chalta hai, jabki BullMQ Cron Scheduler har scheduled job ko sirf ek baar run karta hai.

### 28. [BM06. BullMQ vs RabbitMQ vs AWS SQS (When to Use Which)](../Backend/Redis/Answers/05%20-%20BullMQ%20(Node.js%20Job%20Queues)/BM06%20-%20BullMQ%20vs%20RabbitMQ%20vs%20AWS%20SQS%20(When%20to%20Use%20Which).md)
All three are message queues, but they fit different architectures:
- **BullMQ (Redis):** Best for **Node.js / TypeScript** teams already using Redis who want rich features out of the box (cron jobs, delayed jobs, rate limiting, parent-child flows, progress tracking, UI dashboards like Bull Board).
- **AWS SQS / Azure Service Bus:** Best for **managed cloud** architectures with zero Redis ops, multi-language microservices, and massive durability.
- **RabbitMQ:** Best for complex **enterprise routing** (topic/header exchanges) and multi-language microservices where you need AMQP protocol guarantees.

**Hindi Recall:** Node.js + Redis stack mein BullMQ best aur fastest hai (cron, delays, flows, rate limiting built-in). Multi-language cloud microservices ke liye AWS SQS / Azure Service Bus, aur complex routing ke liye RabbitMQ use karte hain.

