# Redis Complete Interview Questions (28 Questions)

Beginner to Senior Redis interview preparation for Node.js & Backend Developers.

## Phase 1: Redis Fundamentals and Data Types
1. [RF01 - What is Redis and why is it so fast](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF01%20-%20What%20is%20Redis%20and%20why%20is%20it%20so%20fast.md)
2. [RF02 - Common Redis Data Types (String, Hash, List, Set, Sorted Set)](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF02%20-%20Common%20Redis%20Data%20Types%20%28String%2C%20Hash%2C%20List%2C%20Set%2C%20Sorted%20Set%29.md)
3. [RF03 - What is TTL (Expire) and Eviction Policies (LRU, LFU)](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF03%20-%20What%20is%20TTL%20%28Expire%29%20and%20Eviction%20Policies%20%28LRU%2C%20LFU%29.md)
4. [RF04 - Redis Persistence (RDB Snapshots vs AOF)](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF04%20-%20Redis%20Persistence%20%28RDB%20Snapshots%20vs%20AOF%29.md)
5. [RF05 - Connecting Node.js to Redis (ioredis)](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF05%20-%20Connecting%20Node.js%20to%20Redis%20%28ioredis%29.md)
6. [RF06 - Common Redis CLI Commands Cheat Sheet](./Answers/01%20-%20Redis%20Fundamentals%20and%20Data%20Types/RF06%20-%20Common%20Redis%20CLI%20Commands%20Cheat%20Sheet.md)

## Phase 2: Caching Patterns and Real Use Cases
7. [RC01 - Cache-Aside Pattern in Node.js (Read-Through vs Write-Through)](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC01%20-%20Cache-Aside%20Pattern%20in%20Node.js%20%28Read-Through%20vs%20Write-Through%29.md)
8. [RC02 - Cache Invalidation Strategies (When Data Updates)](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC02%20-%20Cache%20Invalidation%20Strategies%20%28When%20Data%20Updates%29.md)
9. [RC03 - Cache Stampede (Thundering Herd) and Cache Penetration](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC03%20-%20Cache%20Stampede%20%28Thundering%20Herd%29%20and%20Cache%20Penetration.md)
10. [RC04 - Using Redis for Session Storage and JWT Blacklisting](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC04%20-%20Using%20Redis%20for%20Session%20Storage%20and%20JWT%20Blacklisting.md)
11. [RC05 - Building Rate Limiting with Redis (INCR + EXPIRE)](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC05%20-%20Building%20Rate%20Limiting%20with%20Redis%20%28INCR%20%2B%20EXPIRE%29.md)
12. [RC06 - Building Leaderboards with Redis Sorted Sets (ZADD, ZREVRANGE)](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC06%20-%20Building%20Leaderboards%20with%20Redis%20Sorted%20Sets%20%28ZADD%2C%20ZREVRANGE%29.md)
13. [RC07 - Storing OTPs and Temporary Tokens in Redis](./Answers/02%20-%20Caching%20Patterns%20and%20Real%20Use%20Cases/RC07%20-%20Storing%20OTPs%20and%20Temporary%20Tokens%20in%20Redis.md)

## Phase 3: Pub-Sub, Streams and Queues
14. [RP01 - Redis Pub-Sub Explained (and Socket.IO Redis Adapter)](./Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP01%20-%20Redis%20Pub-Sub%20Explained%20%28and%20Socket.IO%20Redis%20Adapter%29.md)
15. [RP02 - Difference between Redis Pub-Sub and Redis Streams](./Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP02%20-%20Difference%20between%20Redis%20Pub-Sub%20and%20Redis%20Streams.md)
16. [RP03 - Background Job Queues with Redis and BullMQ](./Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP03%20-%20Background%20Job%20Queues%20with%20Redis%20and%20BullMQ.md)
17. [RP04 - Distributed Locks in Redis (SET NX PX and Redlock)](./Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP04%20-%20Distributed%20Locks%20in%20Redis%20%28SET%20NX%20PX%20and%20Redlock%29.md)
18. [RP05 - Redis Transactions (MULTI-EXEC) and Pipelining](./Answers/03%20-%20Pub-Sub%2C%20Streams%20and%20Queues/RP05%20-%20Redis%20Transactions%20%28MULTI-EXEC%29%20and%20Pipelining.md)

## Phase 4: Scaling and Production
19. [RS01 - Redis Replication (Master-Replica)](./Answers/04%20-%20Scaling%20and%20Production/RS01%20-%20Redis%20Replication%20%28Master-Replica%29.md)
20. [RS02 - Redis Sentinel for High Availability](./Answers/04%20-%20Scaling%20and%20Production/RS02%20-%20Redis%20Sentinel%20for%20High%20Availability.md)
21. [RS03 - Redis Cluster (Sharding with 16384 Hash Slots)](./Answers/04%20-%20Scaling%20and%20Production/RS03%20-%20Redis%20Cluster%20%28Sharding%20with%2016384%20Hash%20Slots%29.md)
22. [RS04 - Redis Best Practices and Common Pitfalls (KEYS vs SCAN, Big Keys)](./Answers/04%20-%20Scaling%20and%20Production/RS04%20-%20Redis%20Best%20Practices%20and%20Common%20Pitfalls%20%28KEYS%20vs%20SCAN%2C%20Big%20Keys%29.md)

## Phase 5: BullMQ (Node.js Job Queues)
23. [BM01 - What is BullMQ and how does it work internally with Redis](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM01%20-%20What%20is%20BullMQ%20and%20how%20does%20it%20work%20internally%20with%20Redis.md)
24. [BM02 - Queue vs Worker vs QueueEvents in BullMQ](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM02%20-%20Queue%20vs%20Worker%20vs%20QueueEvents%20in%20BullMQ.md)
25. [BM03 - BullMQ Job Lifecycle and Stalled Jobs (lockDuration)](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM03%20-%20BullMQ%20Job%20Lifecycle%20and%20Stalled%20Jobs%20%28lockDuration%29.md)
26. [BM04 - Retries, Exponential Backoff, Rate Limiting and Concurrency](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM04%20-%20Retries%2C%20Exponential%20Backoff%2C%20Rate%20Limiting%20and%20Concurrency.md)
27. [BM05 - FlowProducer (Parent-Child Jobs) and Repeatable Cron Jobs](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM05%20-%20FlowProducer%20%28Parent-Child%20Jobs%29%20and%20Repeatable%20Cron%20Jobs.md)
28. [BM06 - BullMQ vs RabbitMQ vs AWS SQS (When to Use Which)](./Answers/05%20-%20BullMQ%20%28Node.js%20Job%20Queues%29/BM06%20-%20BullMQ%20vs%20RabbitMQ%20vs%20AWS%20SQS%20%28When%20to%20Use%20Which%29.md)
