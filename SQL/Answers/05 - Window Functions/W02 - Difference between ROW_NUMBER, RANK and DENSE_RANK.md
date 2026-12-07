# W2. Difference between ROW_NUMBER, RANK and DENSE_RANK

**Interview Answer (Simple):**
All three are ranking window functions that assign a number to each row based on an `ORDER BY` clause, and they only differ when there are ties. `ROW_NUMBER()` gives every row a unique sequential number (1, 2, 3, 4) even if values are equal. `RANK()` gives tied rows the same rank but leaves gaps after ties (1, 2, 2, 4). `DENSE_RANK()` also gives tied rows the same rank, but without any gaps (1, 2, 2, 3).

**Key Points:**
- `ROW_NUMBER()`: Always unique (1, 2, 3, 4) — no ties allowed.
- `RANK()`: Same rank for ties, skips next numbers (1, 2, 2, 4).
- `DENSE_RANK()`: Same rank for ties, no skipped numbers (1, 2, 2, 3).
- Commonly used with `PARTITION BY` to find top-N items per group.

**Example:**
```sql
SELECT name, score,
  ROW_NUMBER() OVER (ORDER BY score DESC) AS rn,
  RANK()       OVER (ORDER BY score DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY score DESC) AS drnk
FROM players;
```

**Hindi Summary:**
Teeno ranking functions hain aur inka farq sirf tab dikhta hai jab values same (tie) hon.
`ROW_NUMBER()` har row ko alag number deta hai (1,2,3,4), `RANK()` tie par same rank dekar agla number skip karta hai (1,2,2,4), aur `DENSE_RANK()` bina gap ke rank deta hai (1,2,2,3).
Top-N per category nikalne ke liye yeh sabse zyada use hote hain.
