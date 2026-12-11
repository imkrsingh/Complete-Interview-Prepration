# N1. How to connect Node.js to PostgreSQL (pg library & Pool)

**Interview Answer (Simple):**
In Node.js, the standard library for PostgreSQL is `pg` (node-postgres). Instead of opening and closing a new `Client` for every request, we use a `Pool`, which keeps a set of reusable database connections ready. This makes our API much faster and prevents overloading PostgreSQL with too many connections.

**Key Points:**
- Install with `npm install pg` and configure using `DATABASE_URL` or host/user/password options.
- `Pool` automatically manages acquiring, reusing, and releasing connections.
- Use `pool.query()` for single queries; it handles checkout and release for you.
- Call `pool.end()` during graceful server shutdown.

**Example:**
```javascript
import { Pool } from 'pg';

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
});

const { rows } = await pool.query('SELECT NOW()');
console.log(rows[0]);
```

**Hindi Summary:**
Node.js mein PostgreSQL se connect karne ke liye `pg` library use hoti hai. Production mein `Client` ki jagah `Pool` use karte hain kyunki yeh connections ko reuse karta hai aur performance fast rakhta hai.
