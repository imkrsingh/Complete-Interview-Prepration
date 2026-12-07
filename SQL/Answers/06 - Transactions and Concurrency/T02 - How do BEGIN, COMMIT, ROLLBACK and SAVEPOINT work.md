# T2. How do BEGIN, COMMIT, ROLLBACK and SAVEPOINT work

**Interview Answer (Simple):**
`BEGIN` starts a transaction block so multiple SQL statements run as one unit. `COMMIT` saves all changes permanently to the database. `ROLLBACK` cancels all changes since `BEGIN` if something goes wrong, while `SAVEPOINT` lets you undo only part of a transaction back to a named checkpoint.

**Key Points:**
- `BEGIN` (or `START TRANSACTION`) opens a new transaction.
- `COMMIT` makes all changes visible to other sessions and durable.
- `ROLLBACK` undoes every change made in the current transaction.
- `SAVEPOINT name` creates a checkpoint; `ROLLBACK TO name` undoes only up to that point.

**Example:**
```sql
BEGIN;
INSERT INTO orders (id, total) VALUES (10, 200);
SAVEPOINT sp1;
UPDATE inventory SET qty = qty - 1 WHERE item_id = 99;
ROLLBACK TO sp1; -- Undoes inventory update, keeps order insert
COMMIT;
```

**Hindi Summary:**
`BEGIN` se transaction start hota hai aur `COMMIT` se changes permanently save hote hain.
Galti hone par `ROLLBACK` poora transaction undo kar deta hai.
Agar sirf kuch steps undo karne ho toh `SAVEPOINT` bana kar wahan tak rollback kar sakte hain.
