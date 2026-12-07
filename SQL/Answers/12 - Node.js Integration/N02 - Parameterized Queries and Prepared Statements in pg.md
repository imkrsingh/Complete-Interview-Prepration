# N2. Parameterized Queries and Prepared Statements in pg

**Interview Answer (Simple):**
Parameterized queries in `pg` use placeholders like `$1` and `$2` and pass values in a separate array. This stops SQL injection because PostgreSQL treats the values strictly as data, never as SQL commands. If you add a `name` property to the query object, `pg` also creates a named prepared statement so PostgreSQL can reuse the query plan.

**Key Points:**
- Placeholders are 1-indexed (`$1`, `$2`, `$3`) in PostgreSQL, unlike `?` in MySQL.
- Values are passed in the second argument array: `pool.query(sql, [val1, val2])`.
- Named prepared statements (`name: 'get-user'`) skip repeated parsing on the same connection.
- Keeps code clean and handles escaping of quotes and special characters automatically.

**Example:**
```javascript
const query = {
  name: 'fetch-user-by-id',
  text: 'SELECT id, email FROM users WHERE id = $1 AND active = $2',
  values: [42, true],
};

const { rows } = await pool.query(query);
```

**Hindi Summary:**
`pg` mein `$1, $2` placeholders aur alag values array use karne ko parameterized query kehte hain, jo SQL injection se bachata hai. Agar query ko `name` de dein toh woh prepared statement ban jati hai aur DB plan reuse hota hai.
