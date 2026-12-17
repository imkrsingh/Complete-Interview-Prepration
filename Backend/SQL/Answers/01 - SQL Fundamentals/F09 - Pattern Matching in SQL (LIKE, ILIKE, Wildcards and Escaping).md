# F9. Pattern Matching in SQL (LIKE, ILIKE, Wildcards and Escaping)

**Interview Answer (Simple):**
`LIKE` is used in SQL `WHERE` clauses for pattern matching with wildcards (`%` for zero or more characters, `_` for a single character). In PostgreSQL, `LIKE` is **case-sensitive**, whereas `ILIKE` is **case-insensitive** (a PostgreSQL-specific extension). You can also negate them with `NOT LIKE` and `NOT ILIKE`, or match against multiple patterns using `ILIKE ANY (ARRAY[...])`.

**Key Points:**
- **Wildcards:**
  - `%` matches zero, one, or many characters (e.g., `'M%'` starts with M, `'%b%'` contains b).
  - `_` matches exactly one character (e.g., `'A_i'` matches `'Ali'`, not `'Amit'`).
- **Case Sensitivity (`LIKE` vs `ILIKE`):**
  - `LIKE` is case-sensitive in PostgreSQL (note: in MySQL with default `ci` collation, `LIKE` is case-insensitive).
  - `ILIKE` is PostgreSQL-specific and ignores case (`'m%'` matches `'Mustang'` and `'model'`).
- **Escaping Special Characters:** Use `ESCAPE` when searching for literal `%` or `_` (e.g., `WHERE code LIKE '100\%' ESCAPE '\'`).
- **Index & Performance Impact:**
  - Prefix patterns like `LIKE 'abc%'` can use a standard **B-Tree** index (with `text_pattern_ops` if non-C locale).
  - Leading-wildcard patterns like `LIKE '%abc%'` or `ILIKE '%abc%'` **cannot** use a standard B-Tree index and cause a Sequential Scan; use a **GIN index with `pg_trgm`** (trigram) or `LOWER(col)` expression index for fast searches.

**Example:**
```sql
-- Case-sensitive (matches 'Mustang', not 'mustang')
SELECT * FROM cars WHERE model LIKE 'M%';

-- Case-insensitive (PostgreSQL only)
SELECT * FROM cars WHERE model ILIKE 'm%';

-- Negation & multiple patterns
SELECT * FROM cars WHERE brand NOT LIKE 'B%';
SELECT * FROM cars WHERE brand ILIKE ANY (ARRAY['bmw', 'volvo', 'toyota']);

-- Single-character wildcard & escaping literal '_'
SELECT * FROM users WHERE name LIKE 'R_hul';
SELECT * FROM logs WHERE event_name LIKE 'user\_%' ESCAPE '\';
```

**Hindi Summary:**
`LIKE` pattern matching ke liye use hota hai jisme `%` (kitne bhi characters) aur `_` (sirf ek character) wildcards hote hain. PostgreSQL mein `LIKE` case-sensitive hota hai aur `ILIKE` case-insensitive. Performance ke liye dhyan rakhein: `'abc%'` B-Tree index use kar sakta hai, lekin `'%abc%'` full table scan karta hai (isliye production mein `pg_trgm` GIN index use karte hain).
