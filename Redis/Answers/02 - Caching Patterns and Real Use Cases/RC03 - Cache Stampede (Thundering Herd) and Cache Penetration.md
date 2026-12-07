# RC3. Cache Stampede (Thundering Herd) and Cache Penetration

**Interview Answer (Simple):**
A Cache Stampede happens when a hot key expires and thousands of concurrent requests miss the cache at once and slam the database. We prevent it using a short distributed lock so only one request rebuilds the cache, or by refreshing early with jittered TTLs. Cache Penetration happens when requests ask for non-existent IDs repeatedly, which we fix by caching `null` with a short TTL.

**Key Points:**
- **Stampede (Thundering Herd):** Many requests hit DB simultaneously when a popular key expires.
- **Mutex / Lock Fix:** Only the request that acquires `SET lock:key 1 NX EX 5` queries the DB; others wait or retry.
- **TTL Jitter:** Add small random seconds to TTLs so keys don't all expire at the exact same second.
- **Penetration Fix:** Cache `"null"` for missing IDs (e.g., 60s) or use a Bloom Filter before querying DB.

**Example:**
```js
const val = await redis.get(key);
if (val === 'NULL') return null; // Prevent cache penetration
if (!val && await redis.set(`lock:${key}`, '1', 'NX', 'EX', 5)) {
  const data = await db.find(id);
  await redis.set(key, data ? JSON.stringify(data) : 'NULL', 'EX', 60);
}
```

**Hindi Summary:**
Cache Stampede tab hota hai jab koi popular key expire ho aur saari requests ek saath DB par toot padein—ise lock ya TTL jitter se rokte hain.
Cache Penetration me fake IDs baar-baar DB hit karti hain, jiske liye `"NULL"` ko short TTL ke saath cache kar dete hain.
