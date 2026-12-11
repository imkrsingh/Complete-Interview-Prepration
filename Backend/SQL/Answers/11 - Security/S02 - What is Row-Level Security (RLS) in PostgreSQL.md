# S2. What is Row-Level Security (RLS) in PostgreSQL

**Interview Answer (Simple):**
Row-Level Security, or RLS, restricts which rows a user can see or modify in a table. Even if a user has `SELECT` permission on the table, PostgreSQL checks a policy for each row before returning it. It is very useful in multi-tenant apps so one customer can never read another customer's data.

**Key Points:**
- RLS is off by default; enable it with `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`.
- Policies define `USING` (for reading) and `WITH CHECK` (for writing) rules.
- Table owners and superusers bypass RLS unless `FORCE ROW LEVEL SECURITY` is set.
- Works great with session variables like `current_setting('app.tenant_id')`.

**Example:**
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON orders
USING (tenant_id = current_setting('app.tenant_id')::int);
```

**Hindi Summary:**
Row-Level Security (RLS) table ke andar har row par access control lagata hai. Isse user sirf wahi rows dekh ya edit kar sakta hai jo uski policy se match hoti hain, jaise multi-tenant apps mein apna data.
