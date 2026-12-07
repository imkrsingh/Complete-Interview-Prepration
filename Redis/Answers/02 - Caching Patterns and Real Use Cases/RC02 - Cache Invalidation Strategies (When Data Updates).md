# RC2. Cache Invalidation Strategies (When Data Updates)

**Interview Answer (Simple):**
Cache invalidation means keeping Redis in sync when the underlying database changes so users don't see stale data. The simplest and safest approach is to delete the cache key right after updating the database, then let the next read repopulate it. We also always pair this with a TTL as a safety net.

**Key Points:**
- **Delete on Write (Recommended):** Update DB first, then `DEL` the Redis key—avoids race conditions better than updating cache.
- **Update on Write:** Overwrite the Redis key immediately after DB update (useful for hot keys).
- **TTL Safety Net:** Always set an expiry (`EX`) so stale data eventually expires even if a delete fails.
- **Event-Driven Invalidation:** Publish a DB change event or CDC stream to invalidate keys across services.

**Example:**
```js
async function updateUser(id, data) {
  const updated = await db.users.updateById(id, data);
  await redis.del(`user:${id}`); // Next read will fetch fresh data
  return updated;
}
```

**Hindi Summary:**
Jab DB me data update hota hai, toh purana cache hatane ke liye sabse safe tareeka hai DB update ke baad Redis key `DEL` kar dena.
Saath me hamesha TTL rakhna chahiye taaki agar delete miss bhi ho jaye toh kuch der me purana data expire ho jaye.
