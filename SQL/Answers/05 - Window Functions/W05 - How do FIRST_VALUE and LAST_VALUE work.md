# W5. How do FIRST_VALUE and LAST_VALUE work

**Interview Answer (Simple):**
`FIRST_VALUE()` returns the first value in an ordered window frame, and `LAST_VALUE()` returns the last value in that frame. `FIRST_VALUE()` works as expected out of the box, but `LAST_VALUE()` has a famous gotcha: by default, SQL's window frame ends at the `CURRENT ROW`, not the end of the partition. So without specifying `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, `LAST_VALUE()` just returns the current row's value.

**Key Points:**
- `FIRST_VALUE(col) OVER (ORDER BY ...)`: Gets the first value in the frame.
- `LAST_VALUE(col) OVER (ORDER BY ...)`: Defaults to frame ending at `CURRENT ROW`.
- Add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` for the true last value.
- Alternatively, reverse the `ORDER BY` and use `FIRST_VALUE()`.

**Example:**
```sql
SELECT name, dept_id, salary,
  FIRST_VALUE(name) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS highest_paid,
  LAST_VALUE(name)  OVER (PARTITION BY dept_id ORDER BY salary DESC
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS lowest_paid
FROM employees;
```

**Hindi Summary:**
`FIRST_VALUE()` window ki pehli value deta hai aur `LAST_VALUE()` aakhri value deta hai.
`LAST_VALUE()` mein ek common trap hota hai: default frame `CURRENT ROW` tak hi hota hai, isliye woh current row ki value de deta hai.
Asli last value ke liye `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` likhna zaroori hai.
