# PP09. Python Database Connectivity (DB-API, Cursors, Transactions and SQL Injection)

**Interview Answer (Simple):**
Python standardizes relational database access through **PEP 249 (DB-API 2.0)**, which libraries like `sqlite3`, `psycopg` (PostgreSQL), and `pymysql` implement. You open a **`Connection`** to the database, create a **`Cursor`** to execute SQL statements and fetch results (`fetchone`, `fetchall`, `fetchmany`), and manage **transactions** explicitly with `commit()` and `rollback()` (or a `with conn:` context manager). To prevent **SQL injection**, you must **never** format user input into SQL strings with f-strings or `+`; instead, always use **parameterized queries** (`?` in `sqlite3`, `%s` in `psycopg`/`pymysql`) so the database driver treats user values strictly as data, not executable SQL.

**Key Points:**
- **DB-API 2.0 (PEP 249):** Defines a consistent interface across drivers: `connect()`, `Connection` (`cursor()`, `commit()`, `rollback()`, `close()`), and `Cursor` (`execute()`, `executemany()`, `fetchone()`, `fetchall()`).
- **Transactions (ACID):** DB-API disables autocommit by default—writes stay in an open transaction until `conn.commit()` persists them or `conn.rollback()` undoes them on error.
- **SQL Injection Prevention:** Always pass parameters as a tuple/dict (`cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))`)—never `f"... WHERE id = {user_id}"`.
- **Resource & Connection Management:** Always close cursors and connections (using `with` / context managers), and in production web apps use **connection pooling** (e.g., SQLAlchemy pool or `psycopg_pool`) rather than opening a new TCP/DB connection per request.
- **N+1 & Batching:** Use `executemany()` for bulk inserts and `fetchmany(size)` or server-side cursors when streaming large result sets to avoid exhausting memory.

**Example:**
```python
import sqlite3

# 1. Connect and manage transactions safely with context manager
conn = sqlite3.connect(":memory:")
try:
    with conn:  # Automatically commits on success, rolls back on exception
        cur = conn.cursor()
        cur.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT)")

        # 2. Bulk insert using executemany + parameterized placeholders (?)
        cur.executemany(
            "INSERT INTO users (email) VALUES (?)",
            [("alice@example.com",), ("bob@example.com",)],
        )

        # 3. Safe parameterized query (prevents SQL injection)
        user_input = "alice@example.com' OR '1'='1"
        cur.execute("SELECT id, email FROM users WHERE email = ?", (user_input,))
        print(cur.fetchone())  # None (treated safely as literal string)

        cur.execute("SELECT id, email FROM users WHERE email = ?", ("alice@example.com",))
        print(cur.fetchone())  # (1, 'alice@example.com')
finally:
    conn.close()
```

**Hindi Summary:**
Python mein database connectivity **PEP 249 (DB-API 2.0)** standard follow karti hai (`sqlite3`, `psycopg`, `pymysql`). `Connection` se `Cursor` banakar SQL queries run karte hain aur `commit()` / `rollback()` se transactions manage karte hain. **SQL injection** se bachne ke liye kabhi bhi f-string ya string concatenation se query nahi banani chahiye—hamesha **parameterized queries** (`?` ya `%s`) use karni chahiye.