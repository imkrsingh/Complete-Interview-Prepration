# Q5. Common String, Date and Math Functions in PostgreSQL

**Interview Answer (Simple):**
PostgreSQL has built-in functions to format text, work with dates, and do math directly in queries. For strings we commonly use `LOWER`, `UPPER`, `TRIM`, and `CONCAT`; for dates we use `NOW()`, `CURRENT_DATE`, `DATE_TRUNC`, and `AGE`; and for math we use `ROUND`, `CEIL`, `FLOOR`, and `ABS`. Using these in SQL saves us from having to transform simple data in application code.

**Key Points:**
- **String:** `LOWER()`, `UPPER()`, `TRIM()`, `LENGTH()`, `SUBSTRING()`, `SPLIT_PART()`.
- **Date/Time:** `NOW()`, `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP`, `EXTRACT(YEAR FROM col)`, `DATE_TRUNC('month', col)`.
- **Math:** `ROUND(num, 2)`, `TRUNC(num)` (cuts decimals without rounding), `CEIL()`, `FLOOR()`, `ABS()`, `MOD()`.
- **PostgreSQL Tip:** `||` concatenates strings (`first_name || ' ' || last_name`), and `::` casts types quickly (`AVG(price)::INT` or `CAST(price AS INT)`).

**Example:**
```sql
SELECT
  UPPER(TRIM(name)) AS clean_name,
  DATE_TRUNC('month', created_at) AS signup_month,
  ROUND(price * 1.18, 2) AS price_with_tax
FROM orders;
```

**Hindi Summary:**
PostgreSQL mein text clean karne ke liye `LOWER`, `UPPER`, `TRIM` jaise string functions hote hain. Dates ke liye `NOW()`, `DATE_TRUNC`, `EXTRACT` aur numbers ke liye `ROUND`, `CEIL`, `FLOOR`, `ABS` jaise built-in math functions use hote hain.
