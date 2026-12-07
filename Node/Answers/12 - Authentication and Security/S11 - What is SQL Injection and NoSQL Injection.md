# S11. What is SQL Injection and NoSQL Injection?

**Interview Answer (Simple):**
Injection happens when untrusted user input is treated as part of a database query instead of plain data.
In SQL injection, attackers send special SQL strings like `' OR '1'='1` to bypass login or steal rows when queries are built by string concatenation.
In NoSQL injection, like in MongoDB, attackers send query objects like `{ "$ne": null }` to trick operators; we prevent both by using parameterized queries and strict input validation.

**Key Points:**
- SQL Injection: avoid string concatenation; always use parameterized queries (`?` or `$1`) or an ORM.
- NoSQL Injection: attackers inject MongoDB operators like `$ne`, `$gt`, or `$where` in JSON bodies.
- Validate and cast input types (for example, ensure `email` is a string, not an object).
- Enable Mongoose `sanitizeFilter` or strip keys starting with `$` and `.`.

**Example:**
```js
// Safe SQL: parameterized query
await db.query('SELECT * FROM users WHERE email = ?', [req.body.email]);
// Safe MongoDB: ensure input is a plain string, not an operator object
if (typeof req.body.email !== 'string') return res.sendStatus(400);
const user = await User.findOne({ email: req.body.email });
```

**Hindi Summary:**
Injection tab hota hai jab user ka input database query ka hissa ban jaata hai.
SQL injection mein string jodkar query banane se attack hota hai, jabki NoSQL (MongoDB) mein `$ne` ya `$gt` jaise objects bhejkar bypass kiya jaata hai.
Bachne ke liye SQL mein parameterized queries aur MongoDB mein input type validation ya `sanitizeFilter` use karein.
