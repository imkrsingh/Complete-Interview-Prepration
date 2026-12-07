# DS04. Data updated in DB but user still sees old data (Cache Stale)

**Interview Answer (Simple):**
This happens because the database was updated, but the old value is still sitting in Redis.
To fix it, I use the cache-aside pattern and explicitly delete (`DEL`) the cache key right after the database update succeeds.
I also always set a reasonable TTL (time-to-live) as a safety net so stale data eventually expires even if a delete fails.
For high-concurrency updates, deleting the key instead of overwriting it avoids race conditions where an older write overwrites a newer one.

**Key Points:**
- Update the DB first, then delete the cache key (`DEL` is safer than `SET`).
- Always attach a TTL (e.g., 5–15 minutes) to every cache key as a backup.
- For critical data like account balance, bypass cache and read directly from DB.
- If using read replicas, replication lag can also cause stale reads right after a write.

**Example:**
```js
async function updateProfile(userId, data) {
  await db.users.update(userId, data); // 1. Update DB first
  await redis.del(`user:${userId}`);   // 2. Invalidate cache key
}
```

**Hindi Summary:**
Jab DB update ho jaye aur user ko purana data dikhe, iska matlab cache invalidate nahi hua.
Solution simple hai: pehle DB update karo, phir `redis.del()` se cache key delete kar do, aur har key par safety ke liye TTL lagao.
