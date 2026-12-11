# O3. What are Triggers and when to use them

**Interview Answer (Simple):**
A Trigger is a special function that PostgreSQL runs automatically whenever an `INSERT`, `UPDATE`, `DELETE`, or `TRUNCATE` happens on a table. You can set it to run `BEFORE` or `AFTER` the change, either once per row or once per statement. Triggers are commonly used for audit logging, auto-updating timestamps, or enforcing complex business rules.

**Key Points:**
- `BEFORE` triggers can modify `NEW` row values or cancel an operation before it is written.
- `AFTER` triggers are ideal for audit logs or syncing secondary tables after the change succeeds.
- In PostgreSQL, you first create a trigger function (`RETURNS TRIGGER`) and then attach it with `CREATE TRIGGER`.
- Avoid heavy logic or external calls inside triggers because they slow down writes and are harder to debug.

**Example:**
```sql
CREATE FUNCTION set_updated_at() RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END; $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated
BEFORE UPDATE ON users FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

**Hindi Summary:**
Trigger ek automatic action hai jo table par `INSERT`, `UPDATE`, ya `DELETE` hone par khud chal jata hai.
Ye audit logs banane, `updated_at` timestamp set karne, ya complex validation ke kaam aata hai.
Trigger me zyada heavy logic nahi rakhna chahiye kyunki usse write speed slow ho jati hai.
