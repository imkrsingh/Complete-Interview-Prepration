# DS03. Redis went down in production - should the app crash

**Interview Answer (Simple):**
No, the app should not crash if Redis is used only as a cache or rate-limit store.
I wrap Redis calls in `try/catch` with short timeouts and fall back gracefully to the primary database.
To protect the database from sudden traffic spikes while Redis is down, I add a circuit breaker and an in-memory fallback cache for hot keys.
However, if Redis holds critical state like active job queues or distributed locks, I log alerts and fail only those specific endpoints safely.

**Key Points:**
- Cache failure should degrade performance, not cause total downtime.
- Always set connect and command timeouts (e.g., 100–300 ms) so requests don't hang.
- Use a circuit breaker to stop retrying a dead Redis instance on every request.
- Monitor cache hit/miss and fallback rates so you know immediately when Redis drops.

**Example:**
```js
async function getUser(id) {
  try {
    const cached = await redis.get(`user:${id}`);
    if (cached) return JSON.parse(cached);
  } catch (err) {
    logger.warn("Redis down, falling back to DB");
  }
  return db.users.findById(id);
}
```

**Hindi Summary:**
Redis sirf cache hai toh uske down hone par app crash nahi honi chahiye, `try/catch` aur short timeout lagake DB pe fallback karo.
Saath mein circuit breaker ya chhota in-memory cache rakho taaki saara load ekdum se database par na gire.
