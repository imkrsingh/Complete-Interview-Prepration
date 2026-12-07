# A2. Difference between UNION and UNION ALL

**Interview Answer (Simple):**
Both `UNION` and `UNION ALL` combine the results of two or more `SELECT` queries vertically into one result set. The main difference is that `UNION` removes duplicate rows, while `UNION ALL` keeps every row including duplicates. Because `UNION` has to sort or hash rows to remove duplicates, `UNION ALL` is much faster. Always use `UNION ALL` unless you specifically need unique rows.

**Key Points:**
- Both queries must have the same number of columns and compatible data types.
- `UNION`: Removes duplicates (extra sorting/hashing cost).
- `UNION ALL`: Keeps all rows, including duplicates (faster).
- Column names in the final output come from the first `SELECT` query.

**Example:**
```sql
SELECT email FROM customers
UNION ALL
SELECT email FROM leads;
```

**Hindi Summary:**
`UNION` aur `UNION ALL` dono do queries ke results ko upar-neeche combine karte hain.
`UNION` duplicate rows hata deta hai isliye thoda slow hota hai, jabki `UNION ALL` saari rows rakhta hai aur fast hota hai.
Agar duplicates ki problem nahi hai, toh hamesha `UNION ALL` use karna chahiye.
