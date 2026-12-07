# T5. What are Locks and Row-Level Locking (FOR UPDATE)

**Interview Answer (Simple):**
Locks prevent two transactions from modifying the same data at the exact same time and causing corruption. PostgreSQL uses table-level and row-level locks automatically for writes. When you want to read a row and safely update it later in the same transaction, you use `SELECT ... FOR UPDATE` to lock that row early.

**Key Points:**
- **Row-level locks** only lock the specific rows being updated, so other rows stay free.
- `SELECT ... FOR UPDATE` locks selected rows against other `UPDATE`, `DELETE`, or `FOR UPDATE` queries.
- `FOR UPDATE SKIP LOCKED` is great for job queues so workers skip already-locked rows.
- `FOR UPDATE NOWAIT` fails immediately instead of waiting if the row is already locked.

**Example:**
```sql
BEGIN;
SELECT balance FROM wallets WHERE user_id = 5 FOR UPDATE;
-- Other transactions trying to update user_id = 5 wait here.
UPDATE wallets SET balance = balance - 100 WHERE user_id = 5;
COMMIT;
```

**Hindi Summary:**
Locking ka kaam hai concurrent writes ko control karna taaki data galat na ho.
`SELECT ... FOR UPDATE` use karke hum kisi row ko pehle hi lock kar sakte hain update karne se pehle.
Queue systems mein `SKIP LOCKED` bahut useful hota hai taaki workers ek hi job na utha lein.
