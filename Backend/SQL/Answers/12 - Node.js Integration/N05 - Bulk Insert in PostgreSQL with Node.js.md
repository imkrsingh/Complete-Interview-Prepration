# N5. Bulk Insert in PostgreSQL with Node.js

**Interview Answer (Simple):**
Running one `INSERT` query per item in a loop is very slow because of network round-trips. In PostgreSQL with Node.js, the cleanest way to bulk insert is using `UNNEST` with array parameters, which inserts thousands of rows in a single query. For massive imports of millions of rows, PostgreSQL's `COPY` command is even faster.

**Key Points:**
- Never run `await pool.query('INSERT ...')` inside a `for` loop for large batches.
- `INSERT INTO t (a, b) SELECT * FROM UNNEST($1::text[], $2::int[])` is safe and parameterized.
- Wrap large batches in chunks (e.g., 1,000 rows per query) inside a transaction.
- Use `pg-copy-streams` with `COPY FROM STDIN` for huge CSV or ETL loads.

**Example:**
```javascript
const names = ['Alice', 'Bob', 'Charlie'];
const ages = [25, 30, 28];

await pool.query(
  'INSERT INTO users (name, age) SELECT * FROM UNNEST($1::text[], $2::int[])',
  [names, ages]
);
```

**Hindi Summary:**
Loop mein ek-ek karke `INSERT` chalana bahut slow hota hai. Node.js mein ek saath bulk insert karne ke liye `UNNEST` ke saath arrays pass karte hain, ya bahut bade data ke liye `COPY` command use karte hain.
