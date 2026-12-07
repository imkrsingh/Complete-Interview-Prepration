# Q4. How does CASE WHEN work in SQL

**Interview Answer (Simple):**
`CASE WHEN` is SQL's version of an `if-else` statement. It checks conditions one by one from top to bottom and returns the result for the first condition that is true. If none of the conditions match, it returns the `ELSE` value, or `NULL` if no `ELSE` is provided.

**Key Points:**
- **Top-Down Evaluation:** Stops at the first `WHEN` condition that evaluates to true.
- **ELSE Clause:** Acts as the default fallback; without it, unmatched rows get `NULL`.
- **Versatile:** Can be used inside `SELECT`, `ORDER BY`, `WHERE`, and even inside `SUM` or `COUNT` for conditional aggregation.
- **Always Close:** Every `CASE` expression must end with the `END` keyword.

**Example:**
```sql
SELECT name, salary,
  CASE
    WHEN salary >= 100000 THEN 'High'
    WHEN salary >= 50000 THEN 'Medium'
    ELSE 'Entry'
  END AS salary_band
FROM employees;
```

**Hindi Summary:**
`CASE WHEN` SQL mein `if-else` ki tarah kaam karta hai. Yeh upar se neeche conditions check karta hai aur pehli true condition ka result deta hai; agar koi match na ho toh `ELSE` wali value (ya `NULL`) milti hai, aur end mein `END` likhna zaroori hota hai.
