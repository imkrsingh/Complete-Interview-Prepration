# IQ6. Cohort Analysis and Retention Query Basics

**Interview Answer (Simple):**
Cohort analysis groups users by when they signed up or made their first purchase, and then tracks how many return in later months. In SQL, I first find each user's cohort month using `MIN(created_at)` truncated to month. Then I join that with their activity table and calculate the month difference between activity and cohort.

**Key Points:**
- Use `DATE_TRUNC('month', ...)` to group dates into clean monthly cohorts.
- Month 0 is the signup month; Month 1, 2, 3 show returning users.
- Count `DISTINCT user_id` per `(cohort_month, month_number)` to avoid double counting.
- Divide active users by cohort size to get the retention percentage.

**Example:**
```sql
WITH cohorts AS (
  SELECT id AS user_id, DATE_TRUNC('month', created_at) AS cohort_month FROM users
)
SELECT c.cohort_month,
       EXTRACT(MONTH FROM AGE(DATE_TRUNC('month', o.order_date), c.cohort_month)) AS month_num,
       COUNT(DISTINCT o.user_id) AS retained_users
FROM cohorts c
JOIN orders o ON c.user_id = o.user_id
GROUP BY 1, 2 ORDER BY 1, 2;
```

**Hindi Summary:**
Cohort analysis me users ko unke signup month ke hisaab se group karte hain, phir har aage ke month me kitne `DISTINCT` users wapas aaye yeh count karke retention nikalte hain.
