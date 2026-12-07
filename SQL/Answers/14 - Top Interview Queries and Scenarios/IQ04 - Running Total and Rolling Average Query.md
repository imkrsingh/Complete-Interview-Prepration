# IQ4. Running Total and Rolling Average Query

**Interview Answer (Simple):**
I calculate running totals and rolling averages using window functions with `SUM()` or `AVG()`. For a running total, I order by date in the `OVER()` clause so it accumulates from the first row up to the current row. For a rolling average, like a 7-day average, I add a window frame like `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.

**Key Points:**
- `SUM(amount) OVER (ORDER BY order_date)` computes a cumulative running total.
- `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` creates a 7-row sliding window.
- Use `ROWS` for exact row counts and `RANGE` for date/value intervals.
- Add `PARTITION BY user_id` if you need per-user running totals.

**Example:**
```sql
SELECT order_date,
       amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total,
       ROUND(AVG(amount) OVER (
         ORDER BY order_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ), 2) AS rolling_7d_avg
FROM daily_sales;
```

**Hindi Summary:**
Running total ke liye `SUM() OVER (ORDER BY date)` aur rolling average ke liye `ROWS BETWEEN ... PRECEDING AND CURRENT ROW` frame use karte hain. Yeh bina self-join ke fast aur clean result deta hai.
