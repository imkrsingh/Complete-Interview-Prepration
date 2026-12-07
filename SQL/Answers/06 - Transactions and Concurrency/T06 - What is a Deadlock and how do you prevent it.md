# T6. What is a Deadlock and how do you prevent it

**Interview Answer (Simple):**
A deadlock happens when two transactions wait for each other to release locks, so neither can move forward. For example, Transaction A locks Row 1 and wants Row 2, while Transaction B locks Row 2 and wants Row 1. PostgreSQL detects this automatically after a short timeout and aborts one transaction so the other can finish.

**Key Points:**
- **Consistent lock order:** Always lock tables and rows in the same order (e.g., sort IDs first).
- **Keep transactions short:** Commit quickly so locks are held for the minimum time.
- **Avoid user interaction inside transactions:** Never wait for API calls or user input while holding locks.
- **Retry on deadlock:** Catch deadlock errors (SQLSTATE `40P01`) in application code and retry.

**Example:**
```sql
-- Safe pattern: always lock smaller account id first
BEGIN;
SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
UPDATE accounts SET balance = balance + 50 WHERE id = 2;
COMMIT;
```

**Hindi Summary:**
Deadlock tab hota hai jab do transactions ek dusre ke lock chhodne ka wait karte reh jaate hain.
PostgreSQL khud deadlock detect karke ek transaction ko rollback kar deta hai.
Isse bachne ke liye hamesha rows ko same order mein lock karein aur transactions chhote rakhein.
