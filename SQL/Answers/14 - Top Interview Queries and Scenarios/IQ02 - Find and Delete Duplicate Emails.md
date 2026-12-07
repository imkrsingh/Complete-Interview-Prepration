# IQ2. Find and Delete Duplicate Emails

**Interview Answer (Simple):**
First, I find duplicate emails using `GROUP BY email` with `HAVING COUNT(*) > 1`. To delete duplicates while keeping one row—usually the oldest or lowest `id`—I use `ROW_NUMBER()` partitioned by `email` or a self-join `DELETE`. In PostgreSQL, `DELETE FROM ... USING` or a CTE with `id` makes the cleanup very clean and safe.

**Key Points:**
- Use `GROUP BY` + `HAVING COUNT(*) > 1` to detect duplicates first.
- `ROW_NUMBER() OVER (PARTITION BY email ORDER BY id)` keeps the lowest `id` as row `1`.
- Run a `SELECT` before `DELETE` to verify which rows will be removed.
- Add a `UNIQUE` constraint on `email` afterward to prevent future duplicates.

**Example:**
```sql
DELETE FROM users
WHERE id IN (
  SELECT id FROM (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
  ) t
  WHERE t.rn > 1
);
```

**Hindi Summary:**
Duplicates dhoondhne ke liye `GROUP BY email HAVING COUNT(*) > 1` use karte hain. Delete karne ke liye `ROW_NUMBER()` se har email ka first `id` chhod kar baaki `rn > 1` rows delete kar dete hain.
