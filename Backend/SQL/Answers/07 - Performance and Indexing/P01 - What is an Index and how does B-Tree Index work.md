# P1. What is an Index and how does B-Tree Index work

**Interview Answer (Simple):**
An index is a separate lookup structure that helps the database find rows fast without scanning the whole table, just like the index at the back of a book. B-Tree is the default index type in PostgreSQL and stores keys in a balanced, sorted tree structure. Because it is sorted, B-Tree works great for equality (`=`), range queries (`<`, `>`, `BETWEEN`), and `ORDER BY`.

**Key Points:**
- Speeds up `SELECT`, `WHERE`, `JOIN`, and `ORDER BY` queries dramatically.
- Slows down `INSERT`, `UPDATE`, and `DELETE` slightly because the index must also be updated.
- B-Tree supports `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `IN`, and prefix `LIKE 'abc%'`.
- Every `PRIMARY KEY` and `UNIQUE` constraint automatically creates a B-Tree index.

**Example:**
```sql
CREATE INDEX idx_users_email ON users (email);

-- Uses the B-Tree index for fast lookup:
SELECT id, name FROM users WHERE email = 'sam@example.com';
```

**Hindi Summary:**
Index ek kitab ke index jaisa hota hai jo database ko bina poori table scan kiye row dhundhne mein madad karta hai.
PostgreSQL mein default **B-Tree** index hota hai jo data ko sorted tree mein rakhta hai.
Yeh `=`, range queries aur sorting ko bahut fast bana deta hai, par writes thode slow hote hain.
