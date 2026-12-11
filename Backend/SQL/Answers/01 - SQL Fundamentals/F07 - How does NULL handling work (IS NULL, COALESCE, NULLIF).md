# F7. How does NULL handling work (IS NULL, COALESCE, NULLIF)

**Interview Answer (Simple):**
In SQL, `NULL` means a missing or unknown value—it is not zero and not an empty string. Because `NULL` is unknown, `= NULL` never works; we must use `IS NULL` or `IS NOT NULL` to check for it. We use `COALESCE` to provide a fallback value when something is `NULL`, and `NULLIF` to turn a specific value into `NULL`.

**Key Points:**
- **IS NULL / IS NOT NULL:** The only proper way to check if a column is `NULL` or has a value.
- **COALESCE(a, b, ...):** Returns the first non-NULL value in the list (great for default values).
- **NULLIF(a, b):** Returns `NULL` if `a = b`, otherwise returns `a` (often used to avoid division by zero).
- **NULL in Math:** Any arithmetic with `NULL` (like `10 + NULL`) results in `NULL`.

**Example:**
```sql
SELECT
  name,
  COALESCE(phone, 'Not Provided') AS phone_number,
  total / NULLIF(count, 0) AS average
FROM customers
WHERE deleted_at IS NULL;
```

**Hindi Summary:**
SQL mein `NULL` ka matlab missing ya unknown value hai, zero ya empty string nahi. Isko check karne ke liye `IS NULL` lagate hain, `NULL` ki jagah default value dikhane ke liye `COALESCE` use hota hai, aur `NULLIF` division-by-zero jaise errors se bachne ke kaam aata hai.
