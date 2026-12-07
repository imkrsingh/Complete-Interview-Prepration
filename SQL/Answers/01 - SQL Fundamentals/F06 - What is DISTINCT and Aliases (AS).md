# F6. What is DISTINCT and Aliases (AS)

**Interview Answer (Simple):**
`DISTINCT` is used in a `SELECT` query to remove duplicate rows and return only unique values. An Alias, created with the `AS` keyword, gives a temporary, readable nickname to a column or table for that query only. Aliases make long column names, calculated fields, and table joins much cleaner to read.

**Key Points:**
- **DISTINCT:** Applied right after `SELECT` to return unique combinations of the selected columns.
- **Column Alias:** Renames a column in the output (e.g., `COUNT(*) AS total_users`).
- **Table Alias:** Shortens table names in queries, especially useful in joins (e.g., `FROM users AS u`).
- **Temporary Only:** Aliases do not change the actual table or column names in the database.

**Example:**
```sql
SELECT DISTINCT city AS user_city
FROM users AS u
WHERE u.is_active = TRUE;
```

**Hindi Summary:**
`DISTINCT` duplicate values ko hata kar sirf unique values dikhata hai. `AS` (Alias) kisi column ya table ko query ke dauran ek temporary chhota ya readable naam dene ke liye use hota hai, isse actual database change nahi hota.
