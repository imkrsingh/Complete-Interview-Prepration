# RP5. Redis Transactions (MULTI-EXEC) and Pipelining

**Interview Answer (Simple):**
Pipelining sends multiple Redis commands together in one network round-trip instead of waiting for each reply, which dramatically boosts throughput. `MULTI`/`EXEC` is a Redis transaction that queues commands and executes them sequentially without other clients interleaving, though unlike SQL it does not automatically roll back if a command fails mid-way.

**Key Points:**
- **Pipelining = Speed:** Cuts network RTT by batching independent commands in one TCP write.
- **`MULTI` / `EXEC` = Atomicity:** Guarantees no other client's commands run in between your batch.
- **No SQL-style Rollback:** If one command in `EXEC` fails (e.g., wrong type), the remaining commands still run.
- **`WATCH` (Optimistic Locking):** Aborts `EXEC` if a watched key was modified by another client.

**Example:**
```js
// Pipelining (batching for speed)
const pipe = redis.pipeline();
pipe.set('a', 1).incr('visits').get('a');
const results = await pipe.exec(); // [[null, 'OK'], [null, 1], [null, '1']]

// Transaction
await redis.multi().decrby('wallet:1', 50).incrby('wallet:2', 50).exec();
```

**Hindi Summary:**
Pipelining multiple commands ko ek hi network round-trip me bhejkar speed badhata hai.
`MULTI`/`EXEC` commands ko ek saath atomically chalata hai (bina beech me kisi aur client ke aaye), lekin isme SQL jaisa automatic rollback nahi hota.
