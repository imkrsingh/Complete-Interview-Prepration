# M13. What is Sharding?

**Interview Answer (Simple):**
Sharding is how MongoDB scales horizontally by splitting a huge dataset across multiple servers instead of buying one giant machine.
Each server group (called a **shard**) holds only a portion of the data, divided using a field called the **shard key**.
A router named `mongos` sits in front and sends each query directly to the right shard.
While a Replica Set copies the same data for safety, Sharding splits data across machines to handle massive storage and write traffic.

**Key Points:**
- **Shard** = stores a slice of data (each shard is a Replica Set in production).
- **`mongos`** = query router that apps connect to; routes queries to the right shard(s) and merges results.
- **Config Servers** = store cluster metadata telling `mongos` which data lives on which shard.
- **Shard key** matters: choose high cardinality and even writes to avoid a single **hot shard**.
- Queries with the shard key are fast (**targeted**); queries without it hit every shard (**scatter-gather**).

**Hindi Summary:**
Sharding horizontal scaling ka tarika hai jisme bada data alag-alag servers (shards) mein baant diya jaata hai.
`mongos` router shard key ke hisaab se query sahi shard par bhejta hai, jisse storage aur write speed dono scale hoti hain.
Replication safety ke liye data copy karta hai, jabki Sharding scale ke liye data split karta hai.
