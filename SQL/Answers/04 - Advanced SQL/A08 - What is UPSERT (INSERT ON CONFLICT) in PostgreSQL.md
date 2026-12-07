# A8. What is UPSERT (INSERT ON CONFLICT) in PostgreSQL

**Interview Answer (Simple):**
UPSERT stands for "update or insert," and in PostgreSQL it is done using `INSERT ... ON CONFLICT`. When you insert a row that violates a unique constraint or primary key, instead of throwing an error, PostgreSQL lets you handle it cleanly. You can either update the existing row with `DO UPDATE` or skip the insert silently with `DO NOTHING`. Inside `DO UPDATE`, the special `EXCLUDED` table holds the new values you tried to insert.

**Key Points:**
- Requires a `UNIQUE` constraint or `PRIMARY KEY` on the conflict column(s).
- `ON CONFLICT DO NOTHING`: Skips conflicting rows without error.
- `ON CONFLICT (col) DO UPDATE SET ...`: Updates the existing row.
- `EXCLUDED.col` refers to the incoming value that caused the conflict.

**Example:**
```sql
INSERT INTO users (id, name)
VALUES (1, 'Amit')
ON CONFLICT (id)
DO UPDATE SET name = EXCLUDED.name;
```

**Hindi Summary:**
UPSERT ka matlab hai "insert karo, aur agar duplicate key mile toh update kar do".
PostgreSQL mein yeh `INSERT ... ON CONFLICT` se hota hai, jisse duplicate error nahi aata.
`DO UPDATE` mein `EXCLUDED` keyword nayi value ko represent karta hai, aur `DO NOTHING` se row skip ho jaati hai.
