# T3. What is MVCC in PostgreSQL

**Interview Answer (Simple):**
MVCC stands for Multi-Version Concurrency Control, which is how PostgreSQL handles multiple users reading and writing at the same time. Instead of overwriting a row in place, PostgreSQL keeps old and new versions of the row. This means readers never block writers, and writers never block readers.

**Key Points:**
- Each transaction sees a consistent snapshot of the database from its start time.
- Updates create a new row version (tuple) and mark the old one as expired.
- Readers read the old version while a writer is updating, so no read locks are needed.
- `VACUUM` later cleans up dead row versions that no transaction needs anymore.

**Example:**
```sql
-- Session 1 updates a row but has not committed yet:
BEGIN;
UPDATE users SET name = 'Ali' WHERE id = 1;

-- Session 2 still reads the old committed name without waiting:
SELECT name FROM users WHERE id = 1;
```

**Hindi Summary:**
MVCC ka matlab hai har row ke multiple versions rakhna taaki concurrent users ek dusre ko block na karein.
Jab koi row update hoti hai toh purana version delete nahi hota, naya version banta hai.
Isse readers aur writers bina ruke saath mein kaam kar paate hain.
