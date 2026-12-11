# IQ8. Find Users Who Ordered in Consecutive Months

**Interview Answer (Simple):**
First, I get distinct `(user_id, order_month)` pairs using `DATE_TRUNC('month', order_date)` so multiple orders in the same month don't confuse the sequence. Then I use `LAG(order_month)` partitioned by `user_id` to see the user's previous order month. If the current month equals the previous month plus `INTERVAL '1 month'`, they ordered in consecutive months.

**Key Points:**
- Deduplicate to one row per user per month before using `LAG()`.
- `LAG(order_month) OVER (PARTITION BY user_id ORDER BY order_month)` gets the prior month.
- Compare `order_month = prev_month + INTERVAL '1 month'` in PostgreSQL.
- For 3+ consecutive months, use `LAG(..., 2)` or the `row_number` islands-and-gaps trick.

**Example:**
```sql
WITH monthly AS (
  SELECT DISTINCT user_id, DATE_TRUNC('month', order_date) AS m FROM orders
),
with_prev AS (
  SELECT user_id, m, LAG(m) OVER (PARTITION BY user_id ORDER BY m) AS prev_m FROM monthly
)
SELECT DISTINCT user_id FROM with_prev WHERE m = prev_m + INTERVAL '1 month';
```

**Hindi Summary:**
Pehle har user ke unique months nikalte hain, phir `LAG()` se pichhla month check karte hain. Agar current month `prev_month + INTERVAL '1 month'` ke barabar hai, toh user ne lagatar months me order kiya hai.
