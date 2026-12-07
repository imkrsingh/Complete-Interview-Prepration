# DS07. Designing URL Shortener or Rate Limiter in Interview

**Interview Answer (Simple):**
For a URL shortener, I generate a unique 6–7 character Base62 short code from an auto-increment ID or counter, store the mapping in a database, and cache hot URLs in Redis for fast `302` redirects.
For a rate limiter, I use Redis with a sliding window or token bucket algorithm keyed by `userId` or `IP` to allow e.g. 100 requests per minute.
I run the Redis increment and expire atomically (using a Lua script or pipeline) so concurrent requests don't cause race conditions.
When the limit is exceeded, I return HTTP `429 Too Many Requests` with a `Retry-After` header.

**Key Points:**
- URL Shortener: Base62 encoding (`a-zA-Z0-9`), read-heavy (100:1), cache redirects in Redis.
- Rate Limiter: Redis `INCR` + `EXPIRE` (or Lua script) for atomic counting across servers.
- Return `302` (temporary) if you need click analytics, or `301` for permanent caching.
- Always decide fail-open vs fail-closed if Redis goes down.

**Example:**
```text
URL Shortener: POST /shorten -> Base62(id) -> DB + Redis -> GET /:code -> 302 Redirect
Rate Limiter:  REQ -> Redis INCR key (TTL 60s) -> count > 100 ? 429 : next()
```

**Hindi Summary:**
URL Shortener mein unique ID ko Base62 mein convert karke DB + Redis mein rakhte hain taaki redirect super fast ho.
Rate Limiter mein Redis ke atomic `INCR` + `EXPIRE` se request count track karte hain aur limit cross hone par `429` bhejte hain.
