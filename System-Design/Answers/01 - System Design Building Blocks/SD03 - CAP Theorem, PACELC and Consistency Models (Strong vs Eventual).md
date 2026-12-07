# SD03. CAP Theorem, PACELC and Consistency Models (Strong vs Eventual)

**Interview Answer (Simple):**
The **CAP Theorem** says a distributed database can guarantee at most two of three properties during a network failure: **Consistency (C)** (every read gets the latest write), **Availability (A)** (every request gets a non-error response), and **Partition Tolerance (P)** (keeps working when network links drop). Since network partitions (**P**) always happen in real life, you must choose **CP** (reject writes/reads to stay strictly accurate—like banking/payments) or **AP** (serve slightly stale data rather than failing—like social feeds/likes). **PACELC** extends this: even *without* a partition (**E**), you still trade off **Latency (L)** vs **Consistency (C)**.

**Key Points:**
- **CP Systems:** PostgreSQL (single primary), MongoDB (majority write/read), ZooKeeper/etcd — best for balances, inventory, bookings.
- **AP Systems:** Cassandra, DynamoDB (default eventual reads), DNS — best for feeds, analytics, shopping carts.
- **Read-Your-Own-Writes Consistency:** Route a user's reads to the Primary DB for 5 seconds right after they update their profile, so they don't see stale replica data.

**Example:**
```text
Network Partition occurs (P):
├── CP (Banking / Inventory) -> Reject stale reads/writes (Consistency first)
└── AP (Instagram Feed)      -> Serve cached/slightly old data (Availability first)
```

**Hindi Summary:**
Network partition (`P`) toh real world mein hota hi hai, isliye humein **CP** (Payments/Inventory: data galat nahi hona chahiye) ya **AP** (Social Feed: app down nahi honi chahiye, thoda purana data chalega) mein se ek chunna padta hai.
