# DS05. Database connections maxed out (Too many connections error)

**Interview Answer (Simple):**
First, I check for connection leaks where code opens a new DB client per request or forgets to close/release it in error paths.
Second, I make sure the app uses a properly sized connection pool rather than creating connections on the fly.
If we have many app instances or serverless functions, I put a connection pooler like PgBouncer or RDS Proxy in front of the database.
Finally, I find and kill slow or idle-in-transaction queries that are holding connections open too long.

**Key Points:**
- Never create a new DB connection inside an API route handler; reuse one pool.
- Always release connections in a `finally` block or use pool query helpers.
- Calculate pool size carefully: `(pool_size * app_instances) < DB max_connections`.
- Use PgBouncer (transaction pooling) when scaling microservices or serverless apps.

**Example:**
```js
// Good: single shared pool with max limit and timeouts
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

**Hindi Summary:**
"Too many connections" tab aata hai jab code connections leak kar raha ho ya har server bahut bada pool khol le.
Single shared connection pool use karo, slow/idle queries band karo, aur zyada servers hon toh PgBouncer lagao.
