# W4. How do LAG and LEAD work

**Interview Answer (Simple):**
`LAG()` and `LEAD()` are window functions that let you read a value from another row without doing a self-join. `LAG()` looks backward to a previous row (by default, 1 row before), while `LEAD()` looks forward to a following row (by default, 1 row ahead). They are very useful for comparing today's value with yesterday's, or calculating month-over-month growth. You can also pass an offset and a default value when no previous or next row exists.

**Key Points:**
- `LAG(col, offset, default)`: Accesses a value from a previous row in the partition.
- `LEAD(col, offset, default)`: Accesses a value from a next row in the partition.
- `offset` defaults to `1`, and `default` defaults to `NULL`.
- Always requires `ORDER BY` inside `OVER()` to define what "previous" and "next" mean.

**Example:**
```sql
SELECT sale_date, amount,
  LAG(amount, 1, 0) OVER (ORDER BY sale_date) AS prev_day,
  LEAD(amount)      OVER (ORDER BY sale_date) AS next_day
FROM daily_sales;
```

**Hindi Summary:**
`LAG()` aur `LEAD()` bina self-join lagaye pichli ya agli row ki value padhne ke kaam aate hain.
`LAG()` pichli row ki value laata hai aur `LEAD()` agli row ki, jo growth ya difference nikalne mein kaam aata hai.
Agar pichli ya agli row na ho toh by default `NULL` milta hai, jise aap default value se replace kar sakte hain.
