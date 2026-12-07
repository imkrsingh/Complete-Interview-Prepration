# RF6. Common Redis CLI Commands Cheat Sheet

**Interview Answer (Simple):**
In daily work and debugging, we use `redis-cli` to inspect keys, check TTLs, and test commands directly. Commands like `GET`, `SET`, `DEL`, and `TTL` handle basic keys, while `SCAN` safely lists keys in production without blocking Redis. Knowing `PING`, `INFO`, and `MONITOR` also helps quickly verify server health and debug live traffic.

**Key Points:**
- **Health & Debug:** `PING` (returns `PONG`), `INFO memory` (memory stats), `DBSIZE` (key count).
- **Strings & Expiry:** `SET key val EX 60`, `GET key`, `DEL key`, `TTL key`.
- **Safe Key Listing:** `SCAN 0 MATCH user:* COUNT 100` (never use `KEYS *` in prod).
- **Hashes & Sets:** `HGETALL user:1`, `SMEMBERS tags`, `ZREVRANGE board 0 9 WITHSCORES`.

**Example:**
```redis
PING
SET session:42 "active" EX 3600
TTL session:42
SCAN 0 MATCH session:* COUNT 50
DEL session:42
```

**Hindi Summary:**
Debugging ke liye `redis-cli` me `PING`, `SET`, `GET`, `TTL` aur `DEL` sabse zyada use hote hain.
Production me keys dekhne ke liye `KEYS *` ke bajaye `SCAN` use karte hain taaki server block na ho.
