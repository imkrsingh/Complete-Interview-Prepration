# T1. What is ACID in Databases

**Interview Answer (Simple):**
ACID stands for Atomicity, Consistency, Isolation, and Durability. These four properties make sure database transactions stay reliable even when errors or crashes happen. Atomicity means all-or-nothing, Consistency keeps data valid, Isolation keeps concurrent transactions separate, and Durability saves committed data permanently.

**Key Points:**
- **Atomicity:** Either the full transaction succeeds or everything rolls back.
- **Consistency:** Data always moves from one valid state to another (constraints, rules hold).
- **Isolation:** Concurrent transactions do not interfere with each other's intermediate work.
- **Durability:** Once committed, data survives power loss or server crashes (via WAL).

**Example:**
```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;
-- If step 2 fails, ROLLBACK undoes step 1 (Atomicity).
```

**Hindi Summary:**
ACID ka matlab hai ki database transaction safe aur reliable rahe.
Ya toh poora kaam hoga ya kuch bhi nahi (Atomicity), data valid rahega (Consistency),
do transactions aapas mein takrayenge nahi (Isolation), aur commit ke baad data safe rahega (Durability).
