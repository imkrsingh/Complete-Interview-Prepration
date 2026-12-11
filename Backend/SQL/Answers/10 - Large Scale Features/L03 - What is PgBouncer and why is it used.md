# L3. What is PgBouncer and why is it used

**Interview Answer (Simple):**
PostgreSQL creates a separate OS process for every client connection, which uses significant RAM and CPU if thousands of clients connect at once. PgBouncer is a lightweight connection pooler that sits between your application and PostgreSQL. It keeps a small pool of reusable database connections open and shares them across thousands of short-lived app requests.

**Key Points:**
- Solves the "too many connections" problem in microservices, Node.js, or serverless apps.
- **Session pooling**: One server connection per client session (safest, least sharing).
- **Transaction pooling**: Server connection is returned to the pool after each transaction (most popular and scalable).
- **Statement pooling**: Connection returns after each statement (no multi-statement transactions).

**Example:**
```ini
; pgbouncer.ini
[databases]
app_db = host=127.0.0.1 port=5432 dbname=app_db

[pgbouncer]
pool_mode = transaction
max_client_conn = 2000
default_pool_size = 50
```

**Hindi Summary:**
PostgreSQL har connection ke liye ek alag OS process banata hai, isliye zyada connections par RAM aur CPU full ho jata hai.
`PgBouncer` ek connection pooler hai jo app aur DB ke beech baithkar kam DB connections ko thousands of requests me share karta hai.
Zyadatar apps me `transaction` pool mode use hota hai kyunki wo best scalability deta hai.
