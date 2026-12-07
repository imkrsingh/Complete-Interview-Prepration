# N6. Handling PostgreSQL Errors in Node.js (23505, 23503)

**Interview Answer (Simple):**
When a query fails, `pg` throws an error object containing a PostgreSQL SQLSTATE `code`, such as `23505` for unique constraint violations or `23503` for foreign key violations. Instead of returning a generic 500 error, we inspect `err.code` in our `catch` block and return a clean HTTP status like 409 Conflict or 400 Bad Request. We can also check `err.constraint` to know which exact column or rule failed.

**Key Points:**
- `23505` (`unique_violation`): duplicate email, username, or unique key -> return HTTP 409.
- `23503` (`foreign_key_violation`): referenced parent ID does not exist -> return HTTP 400 or 404.
- `23502` (`not_null_violation`): required column was null -> return HTTP 400.
- `22P02` (`invalid_text_representation`): invalid UUID or integer format -> return HTTP 400.

**Example:**
```javascript
try {
  await pool.query('INSERT INTO users (email) VALUES ($1)', [email]);
} catch (err) {
  if (err.code === '23505') return res.status(409).json({ error: 'Email already exists' });
  if (err.code === '23503') return res.status(400).json({ error: 'Invalid reference ID' });
  throw err;
}
```

**Hindi Summary:**
PostgreSQL error mein `err.code` deta hai jaise `23505` (duplicate value) aur `23503` (invalid foreign key). Node.js mein `err.code` check karke user ko 500 ki jagah sahi 409 ya 400 status code bhejna chahiye.
