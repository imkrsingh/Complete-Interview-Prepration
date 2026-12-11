# A3. What are INTERSECT and EXCEPT in PostgreSQL

**Interview Answer (Simple):**
`INTERSECT` and `EXCEPT` are set operators in PostgreSQL that compare the results of two `SELECT` queries. `INTERSECT` returns only the rows that appear in both queries. `EXCEPT` returns rows from the first query that are not present in the second query. Both remove duplicates by default, though you can add `ALL` to keep them.

**Key Points:**
- `INTERSECT`: Common rows present in both result sets.
- `EXCEPT`: Rows in the first query minus rows in the second query.
- Both queries must have the same column count and compatible types.
- Use `INTERSECT ALL` or `EXCEPT ALL` if you want to preserve duplicate counts.

**Example:**
```sql
SELECT user_id FROM web_users
EXCEPT
SELECT user_id FROM mobile_users;
```

**Hindi Summary:**
`INTERSECT` do queries ke beech ka common data nikalta hai jo dono mein maujood ho.
`EXCEPT` pehli query ke woh records deta hai jo doosri query mein nahi hain.
By default dono duplicates hata dete hain, aur dono queries mein columns same hone chahiye.
