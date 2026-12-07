# RS3. Redis Cluster (Sharding with 16384 Hash Slots)

**Interview Answer (Simple):**
Redis Cluster lets you scale horizontally when data or write traffic outgrows a single Redis machine. It splits the keyspace into 16,384 hash slots (`CRC16(key) % 16384`) distributed across multiple Master nodes, each with its own Replicas for high availability. Clients like `ioredis` route each key directly to the node owning its slot.

**Key Points:**
- **16,384 Hash Slots:** Every key maps deterministically to a slot via `CRC16(key) % 16384`.
- **Horizontal Scaling:** Spreads both RAM usage and write throughput across multiple Masters.
- **Hash Tags `{...}`:** Keys like `{user:42}:profile` and `{user:42}:cart` hash to the same slot for multi-key ops.
- **Built-in Failover:** Each Master has Replicas; if a Master fails, the cluster promotes its Replica automatically.

**Example:**
```js
const cluster = new Redis.Cluster([
  { host: '10.0.0.21', port: 6379 },
  { host: '10.0.0.22', port: 6379 },
]);

// Hash tag forces both keys onto the same shard
await cluster.mset('{user:42}:name', 'Harsh', '{user:42}:role', 'dev');
```

**Hindi Summary:**
Jab ek machine ki RAM ya write capacity kam padne lage, tab Redis Cluster use karte hain jo data ko 16,384 hash slots me sharding karke multiple Masters par baantta hai.
Multi-key commands ek hi shard par chalane ke liye `{user:42}` jaise hash tags use karte hain.
