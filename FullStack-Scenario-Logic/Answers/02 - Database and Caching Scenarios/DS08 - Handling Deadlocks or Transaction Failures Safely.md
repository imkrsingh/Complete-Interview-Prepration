# DS08. Handling Deadlocks or Transaction Failures Safely

**Interview Answer (Simple):**
A deadlock happens when two transactions wait on each other's locks, so the database aborts one of them to break the cycle.
To prevent deadlocks, I keep transactions as short as possible and always lock rows or tables in the same consistent order across the codebase.
When a deadlock or serialization failure still happens, I catch that specific error code and retry the whole transaction with exponential backoff and jitter.
I also make sure the operation is idempotent (using an idempotency key or unique constraint) so retries never double-charge or duplicate data.

**Key Points:**
- Lock resources in a consistent order (e.g., always lock lower `account_id` first).
- Never make external HTTP calls or slow work inside a database transaction.
- Retry only transient errors (deadlock/serialization), not constraint or syntax errors.
- Limit retries (e.g., max 3 attempts) with small random jitter to avoid retry storms.

**Example:**
```js
for (let attempt = 1; attempt <= 3; attempt++) {
  try {
    return await db.transaction(tx => transferMoney(tx, fromId, toId, amount));
  } catch (err) {
    if (err.code !== "40P01" || attempt === 3) throw err; // 40P01 = PG deadlock
    await sleep(50 * attempt + Math.random() * 50);
  }
}
```

**Hindi Summary:**
Deadlock tab hota hai jab do transactions ek dusre ke lock ka wait karti hain.
Isse bachne ke liye transactions chhoti rakho, locks hamesha same order mein lo, aur deadlock error aane par backoff ke saath retry karo.
