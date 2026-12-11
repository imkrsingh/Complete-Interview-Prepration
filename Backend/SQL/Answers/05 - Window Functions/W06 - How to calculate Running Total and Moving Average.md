# W6. How to calculate Running Total and Moving Average

**Interview Answer (Simple):**
You can calculate both a running total and a moving average using window functions with `SUM()` or `AVG()` and an `ORDER BY` inside `OVER()`. For a running total, `SUM(amount) OVER (ORDER BY date)` automatically adds up rows from the start up to the current row. For a moving average—like a 7-day average—you add a window frame such as `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`. You can also add `PARTITION BY` to reset the calculation per user or category.

**Key Points:**
- Running total: `SUM(col) OVER (ORDER BY date_col)` (defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`).
- Moving average: `AVG(col) OVER (ORDER BY date_col ROWS BETWEEN N PRECEDING AND CURRENT ROW)`.
- Use `ROWS` instead of `RANGE` when you want an exact count of rows (especially with duplicate dates).
- Add `PARTITION BY` to restart the running total for each group.

**Example:**
```sql
SELECT sale_date, amount,
  SUM(amount) OVER (ORDER BY sale_date) AS running_total,
  AVG(amount) OVER (ORDER BY sale_date
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_3d
FROM daily_sales;
```

**Hindi Summary:**
Running total nikalne ke liye `SUM(col) OVER (ORDER BY date)` use karte hain, jo shuru se current row tak add karta jaata hai.
Moving average (jaise last 3 din ka average) ke liye `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` frame lagate hain.
Agar har user ya category ka alag running total chahiye, toh `OVER()` mein `PARTITION BY` add kar dete hain.
