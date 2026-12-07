# P6. What is Caching?

**Interview Answer (Simple):**
Caching means storing a copy of frequently used data in a fast place like RAM or Redis so the app does not have to fetch it from the database every time. When a request arrives, we check the cache first; if the data is there, we return it in milliseconds. If it is not there, we read it from the database, save it in the cache with an expiry time, and return it. We also delete or update the cache whenever the original data changes so users never see stale data.

**Key Points:**
- Cache-Aside is the most common pattern: check cache first, query DB on miss, then store in cache.
- Always set a TTL (expiry time) so old data clears automatically and memory stays bounded.
- Delete or update the cache key whenever that record is modified in the database.
- Works across layers: browser/CDN for static files, Redis for shared API and session data.
- Avoid caching rapidly changing data or sensitive unencrypted secrets.

**Example:**
```js
const cached = await redis.get(`user:${id}`);
if (cached) return JSON.parse(cached);

const user = await User.findById(id).lean();
await redis.set(`user:${id}`, JSON.stringify(user), 'EX', 300);
return user;
```

**Hindi Summary:**
Caching ka matlab bar-bar padhe jaane wale data ki copy fast memory (jaise Redis ya RAM) mein rakhna hai taaki har baar DB query na karni pade.
Sabse common tareeka Cache-Aside hai: pehle cache check karo, na mile to DB se laake TTL ke saath save karo.
Jab data update ya delete ho, tab cache key bhi delete kar do taaki user ko purana data na dikhe.
