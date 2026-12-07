# Q1. What are Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)

**Interview Answer (Simple):**
Aggregate functions take a set of rows and calculate a single summary value from them. The five most common ones are `COUNT` for counting rows, `SUM` for adding numbers, `AVG` for the average, `MIN` for the smallest value, and `MAX` for the largest value. Except for `COUNT(*)`, these functions automatically ignore `NULL` values.

**Key Points:**
- **COUNT(*) vs COUNT(col):** `COUNT(*)` counts all rows including `NULL`s; `COUNT(col)` counts only non-NULL values.
- **SUM / AVG:** Work on numeric columns and ignore `NULL`s.
- **MIN / MAX:** Work on numbers, strings (alphabetical), and dates.
- **Single Result:** Without `GROUP BY`, an aggregate function returns one single row for the whole table.

**Example:**
```sql
SELECT
  COUNT(*) AS total_orders,
  SUM(amount) AS total_revenue,
  AVG(amount) AS avg_order,
  MIN(amount) AS smallest,
  MAX(amount) AS largest
FROM orders;
```

**Hindi Summary:**
Aggregate functions bahut saari rows ko combine karke ek single summary result dete hain. `COUNT` rows ginta hai, `SUM` total nikalta hai, `AVG` average deta hai, aur `MIN`/`MAX` sabse chhoti ya badi value batate hain (`COUNT(*)` ke alawa sab `NULL` ko ignore karte hain).
