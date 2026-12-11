# N3. How to run PostgreSQL Transactions in Node.js

**Interview Answer (Simple):**
To run a transaction in Node.js with `pg`, you must check out a single dedicated `client` using `pool.connect()`, because `pool.query()` may use different connections for each call. You run `BEGIN`, execute your queries on that same client, and run `COMMIT` if everything succeeds. If any error happens, you run `ROLLBACK` in the `catch` block and always call `client.release()` in `finally`.

**Key Points:**
- Never run `BEGIN`/`COMMIT` directly on `pool.query()`; always use `const client = await pool.connect()`.
- Wrap queries in `try / catch / finally` so connections are never leaked.
- `ROLLBACK` undoes all changes in the transaction if any step fails.
- `client.release()` returns the connection back to the pool.

**Example:**
```javascript
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE accounts SET balance = balance - 100 WHERE id = $1', [1]);
  await client.query('UPDATE accounts SET balance = balance + 100 WHERE id = $1', [2]);
  await client.query('COMMIT');
} catch (err) {
  await client.query('ROLLBACK');
  throw err;
} finally { client.release(); }
```

**Hindi Summary:**
Node.js mein transaction chalane ke liye `pool.connect()` se ek single client lena zaroori hai. `BEGIN` se start karein, sab sahi ho toh `COMMIT` karein, error aane par `ROLLBACK` karein aur `finally` mein `client.release()` karein.
