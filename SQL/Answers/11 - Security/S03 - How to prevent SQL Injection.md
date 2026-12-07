# S3. How to prevent SQL Injection

**Interview Answer (Simple):**
SQL injection happens when untrusted user input is concatenated directly into a SQL query string, allowing attackers to change the query logic. The best way to prevent it is using parameterized queries, where SQL code and user data are sent separately. We should also validate inputs and use least-privilege database accounts.

**Key Points:**
- Never build SQL strings with `+` or template literals like `` `SELECT * FROM users WHERE id = ${id}` ``.
- Always use parameterized queries (`$1, $2`) in drivers like `pg` or ORMs.
- Use allowlists for dynamic column names or sort orders (`ORDER BY`).
- Validate input types and lengths before running queries.

**Example:**
```javascript
// Unsafe: string interpolation
// await pool.query(`SELECT * FROM users WHERE email = '${email}'`);

// Safe: parameterized query
const res = await pool.query(
  'SELECT id, name FROM users WHERE email = $1',
  [email]
);
```

**Hindi Summary:**
SQL Injection tab hota hai jab user input ko seedha SQL string mein joda jata hai. Isse bachne ke liye hamesha parameterized queries (`$1, $2`) use karein aur input validate karein.
