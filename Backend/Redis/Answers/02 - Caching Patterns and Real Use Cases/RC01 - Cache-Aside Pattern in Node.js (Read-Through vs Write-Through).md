# RC1. Cache-Aside Pattern in Node.js (Read-Through vs Write-Through)

**Interview Answer (Simple):**
Cache-Aside (Lazy Loading) is the most common caching pattern in Node.js: the app checks Redis first, and only queries the database on a cache miss, then saves the result in Redis with a TTL. In Read-Through, the cache itself fetches from the DB on a miss. In Write-Through, every write updates both the cache and DB together so the cache stays fresh.

**Key Points:**
- **Cache-Aside:** App manages cache; only requested data gets cached, keeping RAM usage lean.
- **Read-Through:** App talks only to the cache layer; cache loads from DB on miss.
- **Write-Through:** Writes go to cache and DB synchronously—fresh data, but slower writes.
- **Write-Behind (Write-Back):** Writes to cache first and flushes to DB asynchronously (riskier on crash).

**Example:**
```js
async function getUser(id) {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached); // Cache hit

  const user = await db.users.findById(id); // Cache miss
  if (user) await redis.set(`user:${id}`, JSON.stringify(user), 'EX', 300);
  return user;
}
```

**Hindi Summary:**
Cache-Aside me app pehle Redis check karta hai; miss hone par DB se laakar Redis me TTL ke saath save kar deta hai.
Read-Through me cache khud DB se load karta hai, aur Write-Through me write ke time cache aur DB dono ek saath update hote hain.
