# RP4. Distributed Locks in Redis (SET NX PX and Redlock)

**Interview Answer (Simple):**
A distributed lock ensures that only one server or worker runs a critical section—like charging a payment or preventing double booking—at a time. In single-instance Redis, we acquire a lock atomically using `SET key token NX PX 5000` (`NX` = only if not exists, `PX` = auto-expiry) and release it safely using a Lua script that checks our unique token. For multi-node Redis setups, the Redlock algorithm acquires locks across a majority of independent masters.

**Key Points:**
- **Atomic Acquire (`NX PX`):** Prevents deadlocks by always setting a timeout (`PX`) in the same command.
- **Unique Owner Token:** Store a UUID as the lock value so Worker B never deletes Worker A's lock.
- **Safe Release (Lua):** Check `GET key == token` before `DEL` atomically in a Lua script.
- **Redlock:** Acquires the lock on N/2 + 1 independent Redis nodes for higher fault tolerance.

**Example:**
```js
const token = crypto.randomUUID();
const locked = await redis.set('lock:order:42', token, 'NX', 'PX', 5000);
if (!locked) throw new Error('Resource is busy');
// ... do critical work, then release via Lua checking token ...
```

**Hindi Summary:**
Distributed lock se ensure hota hai ki ek time par sirf ek server hi critical kaam (jaise payment) kare.
`SET NX PX` se timeout ke saath lock lete hain, aur unique token check karke Lua script se safely unlock karte hain; multi-node ke liye Redlock use hota hai.
