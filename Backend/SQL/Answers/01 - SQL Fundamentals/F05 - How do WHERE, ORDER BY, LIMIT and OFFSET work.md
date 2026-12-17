# F5. How do WHERE, ORDER BY, LIMIT and OFFSET work

**Interview Answer (Simple):**
These four clauses help us filter, sort, and paginate query results. `WHERE` filters which rows we want, and `ORDER BY` sorts them in ascending or descending order. `LIMIT` restricts how many rows come back, while `OFFSET` skips a set number of rows—together they are commonly used for pagination.

**Key Points:**
- **WHERE:** Filters rows based on conditions like `=`, `<>` / `!=`, `>`, `<`, `AND`, `OR`, `IN`, `BETWEEN`, `LIKE`, or `ILIKE`.
- **ORDER BY:** Sorts results by one or more columns using `ASC` (default) or `DESC`.
- **LIMIT:** Caps the maximum number of rows returned by the query.
- **OFFSET:** Skips the first N rows before starting to return results (e.g., page 2).

**Example:**
```sql
SELECT id, name, salary
FROM employees
WHERE department = 'Engineering'
ORDER BY salary DESC
LIMIT 5 OFFSET 5;
```

**Hindi Summary:**
`WHERE` rows ko filter karta hai, `ORDER BY` unhe sort karta hai (`ASC` ya `DESC`), `LIMIT` batata hai kitni rows chahiye, aur `OFFSET` shuru ki kuch rows skip karta hai. Pagination banane ke liye `LIMIT` aur `OFFSET` saath mein use hote hain.
