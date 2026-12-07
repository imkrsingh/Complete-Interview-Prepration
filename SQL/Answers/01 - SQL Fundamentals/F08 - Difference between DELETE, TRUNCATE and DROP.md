# F8. Difference between DELETE, TRUNCATE and DROP

**Interview Answer (Simple):**
All three remove data, but at very different levels. `DELETE` removes specific rows using a `WHERE` clause and can be rolled back in a transaction. `TRUNCATE` quickly wipes out all rows in a table while keeping the table structure, and `DROP` deletes the entire table—both data and structure—from the database.

**Key Points:**
- **DELETE (DML):** Row-by-row removal, supports `WHERE`, fires triggers, slowest of the three.
- **TRUNCATE (DDL):** Removes all rows at once, resets auto-increment/identity if requested, very fast.
- **DROP (DDL):** Completely removes the table, its data, indexes, and constraints.
- **Rollback in PostgreSQL:** Unlike some databases, PostgreSQL can roll back `DELETE`, `TRUNCATE`, and even `DROP` inside a `BEGIN ... ROLLBACK` block.

**Example:**
```sql
DELETE FROM logs WHERE created_at < '2024-01-01';
TRUNCATE TABLE temp_logs;
DROP TABLE old_logs;
```

**Hindi Summary:**
`DELETE` `WHERE` condition ke hisaab se specific rows hatata hai. `TRUNCATE` poori table ka saara data ek saath saaf kar deta hai par table ka structure rakhta hai, jabki `DROP` poori table aur uska structure dono permanently hata deta hai.
