# O1. What is a View vs Materialized View

**Interview Answer (Simple):**
A regular View is just a saved SQL query—it stores no data of its own and runs the underlying query every time you select from it. A Materialized View actually stores the query result physically on disk, so reading from it is super fast. However, a Materialized View's data can become stale, so you have to refresh it manually or on a schedule.

**Key Points:**
- **View**: Always shows real-time data, takes no extra disk space, and hides complex joins.
- **Materialized View**: Caches results on disk, supports indexes, and makes heavy analytical queries fast.
- Materialized Views are updated using `REFRESH MATERIALIZED VIEW` (add `CONCURRENTLY` to avoid blocking reads).
- Use Views for live data and security; use Materialized Views for dashboards and slow reports.

**Example:**
```sql
CREATE VIEW active_users AS
SELECT id, name FROM users WHERE is_active = true;

CREATE MATERIALIZED VIEW daily_sales AS
SELECT DATE(created_at) AS day, SUM(amount) AS total
FROM orders GROUP BY 1;

REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales;
```

**Hindi Summary:**
Normal `View` ek saved query hai jo har baar run hoti hai, isliye data hamesha fresh milta hai par slow ho sakta hai.
`Materialized View` query ka result disk par save kar leta hai, jisse read bahut fast hota hai par refresh karna padta hai.
Dashboards aur heavy reports ke liye Materialized View best hota hai.
