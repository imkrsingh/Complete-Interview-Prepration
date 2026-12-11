# W3. What is NTILE in SQL

**Interview Answer (Simple):**
`NTILE(n)` is a window function that divides an ordered set of rows into `n` roughly equal buckets or groups, and returns the bucket number (from 1 to `n`) for each row. For example, `NTILE(4)` splits data into quartiles (4 groups), and `NTILE(100)` splits it into percentiles. If the total number of rows does not divide evenly by `n`, the extra rows are placed one by one into the earlier buckets.

**Key Points:**
- Syntax: `NTILE(n) OVER (ORDER BY col)`.
- Returns an integer from `1` to `n` representing the bucket number.
- Earlier buckets get one extra row if rows aren't evenly divisible by `n`.
- Great for dividing customers into tiers (top 25%, quartiles, deciles).

**Example:**
```sql
SELECT name, revenue,
  NTILE(4) OVER (ORDER BY revenue DESC) AS quartile
FROM customers;
```

**Hindi Summary:**
`NTILE(n)` ordered rows ko `n` barabar hisson (buckets) mein baant kar har row ko 1 se `n` ke beech bucket number deta hai.
Jaise `NTILE(4)` data ko 4 quartiles mein divide karta hai (top 25%, next 25%, etc.).
Agar rows evenly divide na hon, toh shuru ke buckets mein 1 extra row aa jaati hai.
