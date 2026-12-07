# MS3. What is Sharding and When to Use It

**Interview Answer (Simple):**
Sharding is MongoDB's way of scaling horizontally by splitting a large collection across multiple independent servers (shards). Each shard holds only a portion of the data, and a `mongos` router sits in front of the cluster so your app queries it just like a single database. You should only shard when vertical scaling (bigger RAM/CPU/disk) is no longer enough, such as when data exceeds a single server's storage or write throughput bottlenecks one primary.

**Key Points:**
- A sharded cluster has 3 parts: Shards (replica sets storing data), Config Servers (metadata), and `mongos` (query router).
- Data is divided into chunks based on a shard key and balanced automatically across shards.
- Adds operational complexity, so start with indexing, schema tuning, and replica sets first.
- Queries without the shard key trigger a slow scatter-gather across every shard.

**Example:**
```js
// Enable sharding on a database and shard a collection in mongosh
sh.enableSharding("ecommerce");
sh.shardCollection("ecommerce.orders", { customerId: "hashed" });
```

**Hindi Summary:**
Sharding horizontal scaling ka tarika hai jisme bada data multiple servers (shards) me baant diya jaata hai aur `mongos` router queries ko sahi shard par bhejta hai. Jab ek server ki RAM, disk ya write capacity kam padne lage tab sharding use karte hain, kyunki yeh setup me complexity badhata hai.
