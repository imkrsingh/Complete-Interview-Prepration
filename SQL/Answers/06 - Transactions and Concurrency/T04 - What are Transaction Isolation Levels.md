# T4. What are Transaction Isolation Levels

**Interview Answer (Simple):**
Isolation levels control how much a transaction can see changes made by other concurrent transactions. SQL defines four levels: Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Higher isolation prevents more concurrency bugs like dirty reads or phantom reads, but can reduce concurrency or require retries.

**Key Points:**
- **Read Committed** (PostgreSQL default): Sees only data committed before each query starts.
- **Repeatable Read:** Sees a fixed snapshot from the start of the transaction; blocks non-repeatable reads.
- **Serializable:** Strictest level; transactions behave as if run one after another.
- **Read Uncommitted:** In PostgreSQL, it behaves the same as Read Committed (no dirty reads).

**Example:**
```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1;
-- Even if another session commits a change now,
-- the next SELECT here still sees the same balance.
COMMIT;
```

**Hindi Summary:**
Isolation levels decide karte hain ki ek transaction ko dusre concurrent transactions ke changes kab dikhenge.
PostgreSQL mein default **Read Committed** hota hai, jo sirf committed data dikhata hai.
Zyada strictness chahiye toh **Repeatable Read** ya **Serializable** use kar sakte hain.
