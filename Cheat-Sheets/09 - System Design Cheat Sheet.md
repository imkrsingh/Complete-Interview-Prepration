# ⚡ System Design (HLD + LLD) — Complete Cheat Sheet (24 Q&As)

> Every single question from **System Design (HLD + LLD)** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - System Design Building Blocks

### 1. [SD01. How to Approach Any System Design Interview (4-Step Framework & Capacity Estimation)](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD01%20-%20How%20to%20Approach%20Any%20System%20Design%20Interview%20(4-Step%20Framework%20%26%20Capacity%20Estimation).md)
Never jump straight into drawing databases in a System Design interview. Follow a structured **4-Step Framework** over 45 minutes:
1. **Clarify Requirements (5 min):** Ask about Functional requirements (core features, scope), Non-Functional requirements (latency, consistency vs availability, scale/DAU), and edge cases.
2. **Back-of-the-Envelope Estimation (5 min):** Estimate QPS (Queries Per Second), peak QPS (`2–3x`), storage per year, and bandwidth to pick the right DB and cache.
3. **High-Level Design (15 min):** Draw Client -> CDN -> Load Balancer -> API Gateway -> Services -> Cache -> DB + Queues, and define core API endpoints + DB schema.
4. **Deep Dive & Bottlenecks (15–20 min):** Address single points of failure, sharding, hot keys, race conditions, and trade-offs.

**Hindi Recall:** System Design interview mein seedha diagram mat banayein. 4 steps follow karein: 1) Requirements clear karein, 2) QPS aur Storage estimate karein, 3) High-Level Architecture + APIs/DB banayein, 4) Bottlenecks, Caching aur Scaling deep-dive karein.

### 2. [SD02. Scalability, Vertical vs Horizontal Scaling and Load Balancers (L4 vs L7)](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD02%20-%20Scalability%2C%20Vertical%20vs%20Horizontal%20Scaling%20and%20Load%20Balancers%20(L4%20vs%20L7).md)
**Vertical Scaling (Scale Up)** means upgrading one server with more CPU and RAM—simple, but hits a hardware ceiling and has a single point of failure. **Horizontal Scaling (Scale Out)** means adding more commodity servers behind a **Load Balancer**—requiring **stateless** backend services (storing sessions in Redis, not server RAM). A **Layer 4 Load Balancer (NLB)** routes raw TCP/UDP packets ultra-fast by IP/port, while a **Layer 7 Load Balancer (ALB/Nginx)** inspects HTTP URLs, headers, and cookies for smart routing (`/api/*` vs `/auth/*`) and SSL termination.

**Hindi Recall:** Vertical Scaling matlab ek hi machine ka CPU/RAM badhana (limit hoti hai). Horizontal Scaling matlab Load Balancer ke peeche multiple stateless servers lagana. L4 LB TCP par ultra-fast kaam karta hai, aur L7 LB HTTP URLs/headers dekh kar route karta hai.

### 3. [SD03. CAP Theorem, PACELC and Consistency Models (Strong vs Eventual)](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD03%20-%20CAP%20Theorem%2C%20PACELC%20and%20Consistency%20Models%20(Strong%20vs%20Eventual).md)
The **CAP Theorem** says a distributed database can guarantee at most two of three properties during a network failure: **Consistency (C)** (every read gets the latest write), **Availability (A)** (every request gets a non-error response), and **Partition Tolerance (P)** (keeps working when network links drop). Since network partitions (**P**) always happen in real life, you must choose **CP** (reject writes/reads to stay strictly accurate—like banking/payments) or **AP** (serve slightly stale data rather than failing—like social feeds/likes). **PACELC** extends this: even *without* a partition (**E**), you still trade off **Latency (L)** vs **Consistency (C)**.

**Hindi Recall:** Network partition (`P`) toh real world mein hota hi hai, isliye humein **CP** (Payments/Inventory: data galat nahi hona chahiye) ya **AP** (Social Feed: app down nahi honi chahiye, thoda purana data chalega) mein se ek chunna padta hai.

### 4. [SD04. Consistent Hashing and Database Sharding Strategies](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD04%20-%20Consistent%20Hashing%20and%20Database%20Sharding%20Strategies.md)
When one database or Redis cache cannot hold all data, we split it across multiple machines (**Sharding / Partitioning**). Using simple `hash(key) % N` fails when you add or remove a server because almost every key remaps—causing a massive cache miss storm. **Consistent Hashing** maps both servers and keys onto a virtual `0`–`2^32` **hash ring** (with **virtual nodes** for even balance), so adding or removing a server only moves `~1/N` of the keys.

**Hindi Recall:** Bade data ko multiple DBs mein baantna **Sharding** kehlata hai. Normal `hash % N` mein server add karne par saare keys shift ho jaate hain, jabki **Consistent Hashing** (ring + virtual nodes) mein sirf `1/N` keys move hote hain.

### 5. [SD05. Caching Strategies, CDN and Rate Limiter Algorithms](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD05%20-%20Caching%20Strategies%2C%20CDN%20and%20Rate%20Limiter%20Algorithms.md)
**Caching** stores hot data in fast memory (Redis) or at network edges (**CDN** for static assets/images) to cut DB load and latency. Common patterns: **Cache-Aside** (app checks Redis -> on miss reads DB and populates Redis), **Write-Through** (write to cache and DB together), and **Write-Back** (write to cache fast, flush to DB async). To protect APIs from abuse, **Rate Limiters** use algorithms like **Token Bucket** (allows short bursts), **Leaky Bucket** (smooth constant outflow), or **Sliding Window Log/Counter** (accurate per-second limits in Redis).

**Hindi Recall:** Caching mein **Cache-Aside** sabse common hai, aur **CDN** static files ko user ke paas cache karta hai. Rate Limiting ke liye **Token Bucket** (burst allow karta hai) aur **Sliding Window** Redis ke saath sabse zyada use hote hain.

### 6. [SD06. Message Queues, Event-Driven Architecture, Idempotency and Saga Pattern](../System-Design/Answers/01%20-%20System%20Design%20Building%20Blocks/SD06%20-%20Message%20Queues%2C%20Event-Driven%20Architecture%2C%20Idempotency%20and%20Saga%20Pattern.md)
**Message Queues** (BullMQ, RabbitMQ, SQS) and **Event Streams** (Kafka) decouple slow work from HTTP APIs, absorb traffic spikes, and let microservices communicate asynchronously. Because networks can retry deliveries (**at-least-once delivery**), consumers must be **Idempotent**—using a unique `idempotencyKey` so processing the same message twice doesn't charge a card twice. For distributed transactions across microservices (Order -> Payment -> Inventory), we use the **Saga Pattern** (a sequence of local transactions with **compensating actions** to roll back if a step fails) instead of slow 2-Phase Commit (2PC).

**Hindi Recall:** Queues/Kafka microservices ko decouple aur traffic spikes absorb karte hain. Duplicate retries se bachne ke liye **Idempotency** zaroori hai, aur microservices mein distributed rollback ke liye **Saga Pattern** (compensating actions) use karte hain.

## 02 - Classic HLD Systems

### 7. [SH01. Design a URL Shortener (TinyURL - Scale, Hashing, Caching)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH01%20-%20Design%20a%20URL%20Shortener%20(TinyURL%20-%20Scale%2C%20Hashing%2C%20Caching).md)
A URL Shortener (`bit.ly` / `tinyurl`) is a **read-heavy** system (often 100:1 reads vs writes).
- **Short Code Generation:** A 7-character **Base62** string (`[a-zA-Z0-9]`) gives $62^7 \approx 3.5$ trillion unique URLs. To avoid hash collisions without DB round-trips, use an auto-incrementing **Snowflake / Range-based ID generator** (e.g., Zookeeper/Redis counter range per server) and Base62-encode that integer ID.
- **Reads (`GET /:code`):** Check **Redis** first (caches top 20% hot URLs); on miss, query sharded PostgreSQL/DynamoDB, populate Redis, and return **`302 Found`** (temporary redirect if you want click analytics) or **`301`** (browser caches permanently).

**Hindi Recall:** URL Shortener ek **read-heavy** system hai. Collision-free short code ke liye unique Counter ID ko **Base62** (7 chars = 3.5 trillion combinations) mein encode karte hain. Reads ke liye Redis cache + `302` redirect (analytics ke liye) aur async Kafka clicks use karte hain.

### 8. [SH02. Design a Distributed Rate Limiter (Redis, Algorithms, Edge)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH02%20-%20Design%20a%20Distributed%20Rate%20Limiter%20(Redis%2C%20Algorithms%2C%20Edge).md)
A Distributed Rate Limiter sits in your **API Gateway / Middleware** to block abusive clients (`429 Too Many Requests`) across multiple stateless Node.js servers. Because servers cannot share local memory, we store counters in a centralized, low-latency **Redis** cluster and execute the check-and-increment atomically using a **Redis Lua Script** (so concurrent requests don't cause race conditions).

**Hindi Recall:** Multiple servers par rate limiting ke liye centralized **Redis + atomic Lua Script** use karte hain (taaki race condition na ho). **Token Bucket / Sliding Window** best algorithms hain, aur Redis down hone par site bachane ke liye fail-open rakhte hain.

### 9. [SH03. Design a Real-Time Chat System (WhatsApp - WebSockets, Presence, Delivery)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH03%20-%20Design%20a%20Real-Time%20Chat%20System%20(WhatsApp%20-%20WebSockets%2C%20Presence%2C%20Delivery).md)
A real-time chat system like **WhatsApp** needs persistent bidirectional connections, so we use **WebSockets** instead of HTTP polling.
1. **Connection & Routing:** Each user connects to a **Chat Gateway (WebSocket Server)**, which registers `userId -> serverId` in **Redis**. When Alice sends a message to Bob, Alice's server looks up Bob's server in Redis and forwards the message via **Redis Pub/Sub / Kafka**.
2. **Offline & Delivery Receipts:** If Bob is offline, the message is stored in an inbox/DB and sent via **APNs/FCM Push Notification**; `Sent (✓)`, `Delivered (✓✓)`, and `Read (blue ✓✓)` are tracked via ack events.
3. **Storage:** Store messages in **Cassandra / ScyllaDB / sharded MongoDB** partitioned by `(chatId, messageId/timestamp)` for fast write throughput and chronological reads.

**Hindi Recall:** WhatsApp jaisi chat ke liye **WebSockets** use karte hain aur `userId -> serverId` mapping **Redis** mein rakhte hain. Messages Cassandra/MongoDB mein save hote hain, media S3 Presigned URL se jaata hai, aur presence TTL heartbeats se track hoti hai.

### 10. [SH04. Design a Video Streaming Platform (Netflix - Upload, Transcoding, CDN)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH04%20-%20Design%20a%20Video%20Streaming%20Platform%20(Netflix%20-%20Upload%2C%20Transcoding%2C%20CDN).md)
Video streaming systems like **Netflix / YouTube** separate the **Control Plane** (auth, search, metadata in SQL/NoSQL) from the heavy **Data Plane** (video bytes).
1. **Upload & Transcoding:** Creators upload raw video directly to **S3** (multipart Presigned URLs). An event triggers a distributed **Transcoding Pipeline** (FFmpeg workers) that splits the video into short 2–4 second segments and encodes multiple resolutions (`360p`, `720p`, `1080p`, `4K`) using **HLS / DASH**.
2. **Adaptive Bitrate Streaming (ABR) & CDN:** Video segments are cached on global **CDN Edge Servers (CloudFront / Open Connect)**. The player automatically switches quality based on the user's live internet speed without buffering.

**Hindi Recall:** Netflix/YouTube mein video S3 par upload ho kar **FFmpeg workers** se multiple qualities (`360p/720p/1080p` **HLS/DASH** segments) mein transcode hota hai. Playback ke liye global **CDN** aur **Adaptive Bitrate** use hota hai taaki buffering na ho.

### 11. [SH05. Design a Notification System (Push, Email, SMS, Priority Queues, DLQ)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH05%20-%20Design%20a%20Notification%20System%20(Push%2C%20Email%2C%20SMS%2C%20Priority%20Queues%2C%20DLQ).md)
A scalable Notification System sends millions of **Push (FCM/APNs)**, **Email (SES/SendGrid)**, and **SMS (Twilio)** alerts without slowing down core APIs. Producers publish a notification event to a **Notification Service**, which checks user **preferences & rate limits** (don't spam users at 3 AM), renders the template, and routes the job into **channel-specific queues** (separate Kafka/SQS/BullMQ queues for OTPs vs Marketing). Dedicated **Workers** call third-party providers with **exponential backoff** retries and a **DLQ** for failures.

**Hindi Recall:** Notification System mein **High-Priority (OTP)** aur **Bulk (Marketing)** queues ko alag rakhte hain taaki OTP delay na ho. Deduplication ke liye Redis idempotency, retries ke liye exponential backoff + DLQ, aur multi-provider fallback lagate hain.

### 12. [SH06. Design a News Feed or Instagram (Fan-Out on Write vs Read)](../System-Design/Answers/02%20-%20Classic%20HLD%20Systems/SH06%20-%20Design%20a%20News%20Feed%20or%20Instagram%20(Fan-Out%20on%20Write%20vs%20Read).md)
The core challenge in designing **Instagram / Twitter News Feed** is balancing fast reads with celebrity accounts:
- **Fan-Out on Write (Push Model):** When a normal user posts, background workers immediately push `postId` into every follower's pre-computed **Feed Cache** in Redis (`ZADD`). Reading the home feed is an instant `O(1)` Redis read!
- **Fan-Out on Read (Pull Model):** For **celebrities** with 50M+ followers, pushing to 50M Redis lists on every post would melt the system—so celebrity posts are fetched at read time and merged into the user's cached feed (**Hybrid Approach**).

**Hindi Recall:** News Feed mein **Hybrid Fan-Out** use hota hai: normal users ke posts turant followers ke Redis feed cache mein push (**Fan-Out on Write**) hote hain, jabki celebrities ke posts read time par merge (**Fan-Out on Read**) hote hain.

## 03 - Senior HLD Systems

### 13. [SS01. Design an E-Commerce Flash Sale and Inventory Locking System](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS01%20-%20Design%20an%20E-Commerce%20Flash%20Sale%20and%20Inventory%20Locking%20System.md)
In a Flash Sale (100 iPhones, 100,000 concurrent buyers), naive `SELECT stock -> UPDATE stock` causes **overselling** (stock goes negative) and DB deadlocks.
1. **Virtual Queue / Rate Limiting:** Put a Waiting Room / Rate Limiter at the edge so only manageable traffic enters checkout.
2. **Atomic Inventory Hold:** Decrement stock atomically in **Redis** (`DECRBY` / Lua script returning error if `< 0`) OR use a single atomic SQL update: `UPDATE products SET stock = stock - 1 WHERE id = $1 AND stock > 0 RETURNING stock`.
3. **TTL Reservation:** Hold inventory in Redis for 10 minutes while the user pays; if payment succeeds, persist order in DB; if timeout/fail, release stock back.

**Hindi Recall:** Flash Sale mein overselling rokne ke liye kabhi JS mein check-then-update na karein. **Redis atomic Lua script** ya SQL conditional `UPDATE ... WHERE available >= 1` use karein, aur payment timeout par reservation release karein.

### 14. [SS02. Design a Payment System and Double-Entry Ledger (Idempotency, Outbox)](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS02%20-%20Design%20a%20Payment%20System%20and%20Double-Entry%20Ledger%20(Idempotency%2C%20Outbox).md)
A Payment System (like Stripe/Paytm) requires **100% accuracy** and **zero duplicate charges**.
1. **Idempotency:** Every `/pay` request carries a client-generated `idempotencyKey`. The server stores `(idempotencyKey -> response)` in Redis/PostgreSQL so network retries return the same result without charging twice.
2. **Double-Entry Ledger:** Never just `UPDATE balance = balance - 100`. Store an **append-only ledger** with two balanced rows for every transaction (`DEBIT` user wallet `-100`, `CREDIT` merchant `+100`) inside one ACID PostgreSQL transaction (`SERIALIZABLE` or `SELECT ... FOR UPDATE` in sorted account-ID order to avoid deadlocks).
3. **Outbox + Reconciliation:** Use the **Transactional Outbox** pattern to publish payment events reliably, and run nightly **Reconciliation** jobs against bank/PSP settlement files.

**Hindi Recall:** Payment System mein double charge rokne ke liye **Idempotency Key** lagate hain. Balance update karne ke bajay append-only **Double-Entry Ledger** (`DEBIT` + `CREDIT`) ACID transaction mein likhte hain, aur webhooks/reconciliation se consistency verify karte hain.

### 15. [SS03. Design Ticketmaster or BookMyShow (Seat Locking & Concurrency)](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS03%20-%20Design%20Ticketmaster%20or%20BookMyShow%20(Seat%20Locking%20%26%20Concurrency).md)
In **BookMyShow / Ticketmaster**, thousands of users click the exact same seat (`A12`) during a concert/movie launch.
1. **Read Path:** Seat map availability is cached in Redis/CDN with short TTL or pushed via WebSockets/SSE.
2. **Temporary Seat Lock (10 min):** When User 1 selects `A12` and clicks Checkout, we acquire a **Redis Distributed Lock** (`SET seat:show1:A12 user1 NX EX 600`) AND mark the seat `RESERVED` in PostgreSQL with `reserved_until = NOW() + 10 min`.
3. **Payment & Expiry:** If User 1 pays within 10 minutes, confirm booking (`BOOKED`). If the timer expires or payment fails, the Redis TTL expires automatically and the seat becomes `AVAILABLE` again.

**Hindi Recall:** BookMyShow mein ek seat do logon ko na mile iske liye **Redis Distributed Lock (`SET NX EX 600`)** se 10 minute ka temporary hold lagate hain, aur payment complete hone par PostgreSQL mein atomic update se seat `BOOKED` karte hain.

### 16. [SS04. Design Uber or Ride-Sharing (Geospatial Indexing, Quadtree, H3)](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS04%20-%20Design%20Uber%20or%20Ride-Sharing%20(Geospatial%20Indexing%2C%20Quadtree%2C%20H3).md)
Uber's core challenge is matching a rider with nearby drivers in real time while millions of drivers update their `(lat, lng)` every 3–5 seconds.
1. **Location Ingestion:** Drivers stream GPS coordinates over **WebSockets / gRPC** to a Location Service, which updates **Redis Geo (`GEOADD`)** or an in-memory **H3 Hexagonal Grid / Quadtree / Geohash** index (not disk-heavy SQL on every 3-second ping!).
2. **Matching:** When a rider requests a ride, query the rider's H3 cell + neighboring cells (e.g., 3km radius) to get nearby available drivers, filter by vehicle type/ETA, and dispatch the request one-by-one (with a 15s accept timeout + distributed lock so two riders don't get the same driver).

**Hindi Recall:** Uber mein har 4 second aane wale driver GPS updates ko SQL mein nahi, balki **Redis Geo / H3 Hexagonal Grid / Geohash** mein store karte hain. Ride request aane par nearby cells ke drivers nikal kar distributed lock ke saath offer bhejte hain.

### 17. [SS05. Design Autocomplete or Search Typeahead (Trie, Redis, Debouncing)](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS05%20-%20Design%20Autocomplete%20or%20Search%20Typeahead%20(Trie%2C%20Redis%2C%20Debouncing).md)
Search Autocomplete (like Google or Amazon search bar) must return the **Top 5–10 suggestions** in **< 50ms** on every keystroke.
1. **Frontend Optimization:** Use **Debouncing** (150–250ms) and local browser caching so typing `"iphone"` doesn't fire 6 redundant API calls.
2. **Data Structure (Trie + Pre-computed Top-K):** Store popular search prefixes in an in-memory **Trie** (or **Redis Sorted Sets** per prefix) where each prefix node **already caches its Top-10 most searched queries**—making prefix lookup `O(L)` (length of prefix, ~1ms) instead of scanning millions of child nodes!
3. **Offline Updates:** Log searches to Kafka -> Spark/cron job aggregates hourly/daily counts and rebuilds the Trie/Redis snapshots asynchronously.

**Hindi Recall:** Autocomplete ko <50ms rakhne ke liye frontend par **Debouncing** lagate hain aur backend par **Trie / Redis** ke har prefix node par **Top-10 suggestions pre-compute** karke cache kar dete hain (search counts Kafka se offline update hote hain).

### 18. [SS06. Design a Distributed Job Scheduler or Web Crawler](../System-Design/Answers/03%20-%20Senior%20HLD%20Systems/SS06%20-%20Design%20a%20Distributed%20Job%20Scheduler%20or%20Web%20Crawler.md)
A **Distributed Job Scheduler** (like Cron at scale / BullMQ / Temporal) executes millions of delayed or recurring jobs reliably without running duplicates:
1. **Storage & Partitioning:** Store jobs with `nextRunAt` in a **sharded DB / Redis Sorted Set (ZSET)** scored by timestamp.
2. **Coordinator & Workers:** Lightweight pollers claim due jobs atomically (`ZPOPMIN` / `FOR UPDATE SKIP LOCKED`) and push them to a **Worker Queue (Kafka/SQS/BullMQ)**. Workers execute with **heartbeat/visibility timeout**, retries, and a **DLQ**.

For a **Web Crawler**: maintain a **URL Frontier** (priority + politeness queues so you don't DDoS one domain), a **Bloom Filter / Redis Set** for visited URL deduplication, and distributed fetcher workers.

**Hindi Recall:** Distributed Scheduler mein jobs ko timestamp ke hisaab se Redis ZSET ya PostgreSQL (`FOR UPDATE SKIP LOCKED`) se claim karke Worker Queue mein daalte hain. Web Crawler mein **URL Frontier** (per-domain politeness) aur **Bloom Filter** (duplicate URL check) use hota hai.

## 04 - LLD and Architecture Patterns

### 19. [SL01. SOLID Principles in TypeScript and Node.js (with Examples)](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL01%20-%20SOLID%20Principles%20in%20TypeScript%20and%20Node.js%20(with%20Examples).md)
**SOLID** is a set of 5 OOP/design principles that keep code maintainable and testable as projects grow:
- **S — Single Responsibility:** One class/module should have one reason to change (e.g., separate `UserController`, `UserService`, and `EmailService`).
- **O — Open/Closed:** Open for extension, closed for modification—add a new payment gateway (`Razorpay`) by implementing a `PaymentProvider` interface instead of editing `if/else` chains everywhere.
- **L — Liskov Substitution:** Subtypes must work wherever the base type is expected without breaking behavior.
- **I — Interface Segregation:** Prefer small, focused interfaces over one giant fat interface.
- **D — Dependency Inversion:** High-level business logic (`OrderService`) should depend on abstractions/interfaces (`PaymentGateway`), not concrete classes (`StripeClient`), making unit testing easy with mocks.

**Hindi Recall:** SOLID ke 5 rules: **S** (ek class = ek kaam), **O** (`if/else` badle bina naya feature extend karna), **L** (child class parent ko safely replace kare), **I** (chhote focused interfaces), aur **D** (concrete class ke bajay interface inject karna—testing easy hoti hai).

### 20. [SL02. Essential Design Patterns (Singleton, Factory, Strategy, Observer, Adapter)](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL02%20-%20Essential%20Design%20Patterns%20(Singleton%2C%20Factory%2C%20Strategy%2C%20Observer%2C%20Adapter).md)
In LLD and Node.js/TypeScript interviews, 5 design patterns appear 90% of the time:
- **Singleton:** Ensures only **one** shared instance exists (e.g., PostgreSQL connection pool or Redis client).
- **Factory:** Centralizes object creation logic (`createStorageClient("s3" | "azure")`) so callers don't write `new` everywhere.
- **Strategy:** Swaps algorithms/behaviors at runtime behind a common interface (e.g., `StripeStrategy` vs `RazorpayStrategy`, or discount strategies).
- **Observer (Pub/Sub):** Notifies multiple listeners when an event occurs (Node.js `EventEmitter`, React state subscriptions).
- **Adapter:** Wraps an incompatible third-party API behind your app's clean interface.

**Hindi Recall:** Top 5 Design Patterns: **Singleton** (ek DB/Redis pool instance), **Factory** (object creation hide karna), **Strategy** (runtime par algorithm/payment swap karna), **Observer** (`EventEmitter`/Pub-Sub), aur **Adapter** (third-party SDK ko wrap karna).

### 21. [SL03. Clean Architecture, Repository Pattern and Service Layer](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL03%20-%20Clean%20Architecture%2C%20Repository%20Pattern%20and%20Service%20Layer.md)
Putting Express `req/res`, business rules, and Mongoose/SQL queries inside one controller file becomes unmaintainable fast.
- **Layered / Clean Architecture** separates **Controllers** (HTTP parsing & status codes), **Service Layer** (pure business logic, unaware of Express or HTTP), and **Repository Layer** (database queries).
- **Repository Pattern:** Wraps all SQL/MongoDB queries behind methods like `userRepo.findByEmail(email)`—so business logic stays clean, unit-testable with fake repos, and you can swap ORMs/DBs without rewriting business rules.

**Hindi Recall:** Controller mein sirf HTTP `req/res` rakhein, **Service Layer** mein pure business logic, aur **Repository Layer** mein DB queries. Isse code clean rehta hai aur bina DB chalaye unit testing easy ho jaati hai.

### 22. [SL04. LLD - Design a Parking Lot System (Classes and State)](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL04%20-%20LLD%20-%20Design%20a%20Parking%20Lot%20System%20(Classes%20and%20State).md)
**Parking Lot** is the #1 classic LLD interview question. Start by identifying core entities, relationships, and extensibility:
- **Entities:** `ParkingLot` (Singleton/root) -> has multiple `ParkingFloor`s -> each has `ParkingSpot`s (`COMPACT`, `LARGE`, `BIKE`, `EV`).
- **Vehicles & Tickets:** `Vehicle` (`CAR`, `BIKE`, `TRUCK`), `ParkingTicket` (links `vehicle`, `spot`, `entryTime`, `status`).
- **Extensibility (Patterns):** Use **Strategy Pattern** for `PricingStrategy` (hourly, flat, weekend) and `SpotAllocationStrategy` (nearest to entrance), and **Factory Pattern** for creating Vehicles/Tickets.

**Hindi Recall:** Parking Lot LLD mein `ParkingLot -> ParkingFloor -> ParkingSpot` hierarchy banate hain. Spot allocation aur hourly pricing ke liye **Strategy Pattern** use karte hain, aur multiple entry gates ke liye spot assignment par lock lagate hain.

### 23. [SL05. LLD - Design a Splitwise or Expense Sharing System](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL05%20-%20LLD%20-%20Design%20a%20Splitwise%20or%20Expense%20Sharing%20System.md)
**Splitwise** tests your ability to model balances cleanly and apply **Strategy Pattern** for split types:
- **Entities:** `User`, `Group`, `Expense` (`paidBy`, `amount`, `splits[]`, `splitType`), and a `BalanceSheet` (`Map<userA, Map<userB, amount>>`).
- **Split Strategies:** Implement a `SplitStrategy` interface for **EQUAL** (`amount / n`), **EXACT** (must sum to total), and **PERCENTAGE** (must sum to 100%).
- **Debt Simplification (Bonus!):** Minimize the number of transactions in a group by calculating each user's **net balance** (`totalPaid - totalOwed`), then greedily matching the biggest debtor with the biggest creditor using two heaps/sorted arrays.

**Hindi Recall:** Splitwise LLD mein `EQUAL`, `EXACT` aur `PERCENT` splits ke liye **Strategy Pattern** use karte hain, paise integer cents/paise mein store karte hain, aur **Simplify Debts** ke liye net balances ko greedy heap/two-pointer se settle karte hain.

### 24. [SL06. API Design Trade-offs (REST vs GraphQL vs gRPC vs WebSockets)](../System-Design/Answers/04%20-%20LLD%20and%20Architecture%20Patterns/SL06%20-%20API%20Design%20Trade-offs%20(REST%20vs%20GraphQL%20vs%20gRPC%20vs%20WebSockets).md)
Interviewers expect you to pick the right API protocol for the job instead of using REST everywhere:
- **REST (HTTP + JSON):** Best default for public APIs, CRUD, and HTTP caching (CDN/browser).
- **GraphQL:** Best when complex frontends (React/Mobile) suffer from **over-fetching** or **under-fetching** across deeply nested resources—lets clients ask for exact fields in one request.
- **gRPC (HTTP/2 + Protobuf):** Binary, strongly typed, ultra-fast—best for **internal microservice-to-microservice** communication (not browser-first).
- **WebSockets / SSE:** **SSE** for 1-way live feeds/AI streaming; **WebSockets** for 2-way real-time chat, gaming, and live collaboration.

**Hindi Recall:** Public APIs/caching ke liye **REST**, frontend over-fetching bachane ke liye **GraphQL**, internal fast microservices ke liye **gRPC**, 1-way streaming ke liye **SSE**, aur 2-way real-time chat ke liye **WebSockets** best hote hain.

