# BS04. Two Users Buying the Last 1 Item in Stock at the Same Time

**Interview Answer (Simple):**
This is a classic race condition, so checking `stock > 0` in application code is not enough because both requests can read `1` at the same time. To solve it, I handle the stock check and deduction atomically inside the database. I either use a single atomic `UPDATE` with `WHERE stock > 0`, or wrap the read-and-update in a DB transaction with `SELECT ... FOR UPDATE` row locking. That way, only one user succeeds and the second user gets an "Out of Stock" response.

**Key Points:**
- Never rely on `if (product.stock > 0)` in JS before updating.
- Use an atomic SQL update (`SET stock = stock - 1 WHERE id = ? AND stock > 0`).
- Or use a DB transaction with row-level lock (`FOR UPDATE`).
- For distributed systems, you can also use a Redis lock or atomic `DECR`.

**Example:**
```sql
BEGIN;
UPDATE products
SET stock = stock - 1
WHERE id = $1 AND stock > 0
RETURNING stock;
-- If 0 rows returned, ROLLBACK and return "Out of Stock"
COMMIT;
```

**Hindi Summary:**
Do log ek saath last item khareedne aayein toh race condition hoti hai.
Isse bachne ke liye DB mein atomic `UPDATE ... WHERE stock > 0` ya `FOR UPDATE` row lock use karte hain.
