# PP03. SQLAlchemy and Django ORM (N+1 Query Problem and Optimization)

**Interview Answer (Simple):**
The **N+1 Query Problem** occurs when your code executes **1 query** to fetch N parent records (e.g., 100 blog posts) and then lazily executes **N additional queries** inside a loop to fetch each parent's related child records (e.g., the author of each post), resulting in 101 database round-trips. In **Django ORM**, you fix this using `select_related()` (SQL `JOIN` for `ForeignKey`/`OneToOneField`) and `prefetch_related()` (separate `IN` query + Python-side join for `ManyToManyField` or reverse `ForeignKey`). In **SQLAlchemy**, you fix it using `joinedload()` (SQL `JOIN`) or `selectinload()` (separate `WHERE id IN (...)` query), plus `only()`/`load_only()` to avoid fetching unused columns.

**Key Points:**
- **Why N+1 Hurts:** Network round-trips and query parsing overhead dominate latency; 1000 rows = 1001 queries instead of 1 or 2.
- **Django ORM Fixes:**
  - `select_related('author')`: Single SQL `INNER/LEFT JOIN` — best for single-valued relations (`ForeignKey`, `OneToOne`).
  - `prefetch_related('tags')`: 2 queries (`SELECT ... WHERE id IN (...)`) — best for multi-valued relations (`ManyToMany`, reverse `ForeignKey`).
- **SQLAlchemy Fixes:**
  - `options(joinedload(Post.author))`: Eager load via `JOIN`.
  - `options(selectinload(Post.tags))`: Eager load via `SELECT ... IN (...)` (avoids Cartesian row explosion with collections).
- **Extra Optimizations:** Use `.only()` / `.defer()` (Django) or `load_only()` (SQLAlchemy), bulk operations (`bulk_create`, `bulk_update`), and proper DB indexes on foreign keys and filter columns.

**Example:**
```python
# Runnable demonstration using Python + sqlite3 showing N+1 vs Eager Join
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.executescript("""
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE posts (id INTEGER PRIMARY KEY, title TEXT, author_id INTEGER);
INSERT INTO authors VALUES (1, 'Alice'), (2, 'Bob');
INSERT INTO posts VALUES (1, 'FastAPI Guide', 1), (2, 'SQLAlchemy Tips', 1), (3, 'Django ORM', 2);
""")

# BAD: N+1 pattern (1 query for posts + 1 query per post for author)
query_count = 0
posts = cur.execute("SELECT id, title, author_id FROM posts").fetchall()
query_count += 1
results_n_plus_1 = []
for pid, title, aid in posts:
    author_name = cur.execute("SELECT name FROM authors WHERE id = ?", (aid,)).fetchone()[0]
    query_count += 1
    results_n_plus_1.append((title, author_name))
print(f"N+1 queries executed: {query_count}, results: {results_n_plus_1}")

# GOOD: select_related / joinedload pattern (1 SQL JOIN query)
query_count = 0
results_joined = cur.execute("""
    SELECT p.title, a.name
    FROM posts p
    JOIN authors a ON p.author_id = a.id
""").fetchall()
query_count += 1
print(f"Optimized queries executed: {query_count}, results: {results_joined}")

# Output:
# N+1 queries executed: 4, results: [('FastAPI Guide', 'Alice'), ('SQLAlchemy Tips', 'Alice'), ('Django ORM', 'Bob')]
# Optimized queries executed: 1, results: [('FastAPI Guide', 'Alice'), ('SQLAlchemy Tips', 'Alice'), ('Django ORM', 'Bob')]
```

**Hindi Summary:**
**N+1 Query Problem** tab hota hai jab aap 1 query se N parent rows laate hain aur phir loop mein har row ke related data ke liye N alag queries chalate hain. Django ORM mein isse **`select_related()`** (ForeignKey ke liye SQL JOIN) aur **`prefetch_related()`** (ManyToMany ke liye `IN` query) se solve karte hain, jabki SQLAlchemy mein **`joinedload()`** aur **`selectinload()`** use karte hain.
