# MS4. Shard Key Selection (Hashed vs Ranged)

**Interview Answer (Simple):**
A shard key is the field (or compound fields) MongoDB uses to decide which shard stores each document, and choosing a bad one is hard to fix later. Ranged sharding groups documents with close values together on the same shard, which makes range queries fast, but monotonic keys like timestamps or `ObjectId` can create a write hotspot on one shard. Hashed sharding hashes the key value so writes spread evenly across all shards, though range queries must hit every shard.

**Key Points:**
- Good shard keys have high cardinality (many unique values) and low frequency (no giant single-value bucket).
- Ranged sharding excels at range queries (`$gte`, `$lte`) on the shard key.
- Hashed sharding prevents write hotspots on monotonically increasing fields like `createdAt` or `_id`.
- Always include the shard key in frequent queries to get targeted routing instead of scatter-gather.

**Example:**
```js
// Hashed shard key for even write distribution
sh.shardCollection("analytics.events", { userId: "hashed" });
// Ranged compound shard key for tenant + time queries
sh.shardCollection("saas.logs", { tenantId: 1, createdAt: 1 });
```

**Hindi Summary:**
Shard key decide karti hai ki kaunsa document kis shard par jayega. Ranged sharding range queries ke liye fast hai par increasing keys (`_id`, timestamp) se ek hi shard par write hotspot ban sakta hai; hashed sharding writes ko saare shards par barabar baant deti hai.
