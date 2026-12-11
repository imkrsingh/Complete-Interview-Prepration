# RC5. Building Rate Limiting with Redis (INCR + EXPIRE)

**Interview Answer (Simple):**
We can build a fast Fixed-Window rate limiter in Redis using `INCR` and `EXPIRE` keyed by the user's IP or user ID. Each request increments the counter; if it's the first request (`count === 1`), we set a TTL for the window, like 60 seconds. If the count exceeds the limit, we return HTTP 429 Too Many Requests.

**Key Points:**
- **Atomic `INCR`:** Safe under high concurrency—no race conditions when counting requests.
- **Fixed Window:** Simple (`INCR` + `EXPIRE`), though bursts can happen at window boundaries.
- **Sliding Window:** Use a Sorted Set (`ZADD` timestamps + `ZREMRANGEBYSCORE`) for smoother, stricter limits.
- **Lua / Pipeline:** In production, wrap `INCR` + `EXPIRE` in a Lua script so expiry is never missed if the app crashes.

**Example:**
```js
async function isAllowed(ip, limit = 100, windowSec = 60) {
  const key = `rl:${ip}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, windowSec);
  return count <= limit; // false -> return 429 Too Many Requests
}
```

**Hindi Summary:**
Redis me `INCR` aur `EXPIRE` se simple rate limiter banta hai—har request par IP/user ka counter badhao aur limit cross hone par 429 bhejo.
Production me `INCR` aur `EXPIRE` ko Lua script me chalana safer hota hai taaki key bina TTL ke na atke.
