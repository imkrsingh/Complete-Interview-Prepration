# SD04. Consistent Hashing and Database Sharding Strategies

**Interview Answer (Simple):**
When one database or Redis cache cannot hold all data, we split it across multiple machines (**Sharding / Partitioning**). Using simple `hash(key) % N` fails when you add or remove a server because almost every key remaps—causing a massive cache miss storm. **Consistent Hashing** maps both servers and keys onto a virtual `0`–`2^32` **hash ring** (with **virtual nodes** for even balance), so adding or removing a server only moves `~1/N` of the keys.

**Key Points:**
- **Sharding Strategies:**
  - **Hash-based:** `hash(userId) % shards` (even distribution, hard range queries).
  - **Range-based:** `userId 1..1M -> Shard 1` (easy range queries, risks hot shards).
  - **Directory/Geo-based:** Lookup table or region-based (`EU` vs `IN`).
- **Shard Key Choice:** Pick a high-cardinality key used in most queries (e.g., `tenantId` or `userId`) to avoid **cross-shard joins** and **hotspots** (celebrity problem).

**Example:**
```text
Simple Modulo (% 3 -> % 4): ~75% keys move!
Consistent Hashing Ring:   Only ~25% (1/N) keys move when adding a 4th node.
```

**Hindi Summary:**
Bade data ko multiple DBs mein baantna **Sharding** kehlata hai. Normal `hash % N` mein server add karne par saare keys shift ho jaate hain, jabki **Consistent Hashing** (ring + virtual nodes) mein sirf `1/N` keys move hote hain.
