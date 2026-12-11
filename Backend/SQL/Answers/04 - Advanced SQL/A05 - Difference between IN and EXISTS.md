# A5. Difference between IN and EXISTS

**Interview Answer (Simple):**
Both `IN` and `EXISTS` check whether a record matches values from a subquery. `IN` compares a column value against a list of values returned by the subquery, while `EXISTS` simply checks if the subquery returns at least one row and stops immediately. `EXISTS` is usually faster when the subquery table is large, and it handles `NULL` values safely. For `NOT IN`, even a single `NULL` in the subquery makes the whole condition return no rows, whereas `NOT EXISTS` works properly.

**Key Points:**
- `IN`: Evaluates the subquery list and checks for value equality.
- `EXISTS`: Returns true/false as soon as the first matching row is found (short-circuits).
- `NOT IN` fails silently (returns 0 rows) if the subquery contains any `NULL`.
- `NOT EXISTS` is safe with `NULL`s and preferred for large datasets.

**Example:**
```sql
SELECT name FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.id
);
```

**Hindi Summary:**
`IN` subquery se aayi values ki list se value match karta hai, jabki `EXISTS` sirf check karta hai ki kam se kam ek row mili ya nahi.
`EXISTS` pehli match milte hi ruk jaata hai, isliye bade tables par fast hota hai.
`NOT IN` mein agar ek bhi `NULL` aa jaye toh result empty ho jaata hai, isliye `NOT EXISTS` zyada safe hai.
