# O5. What are Rules vs Triggers in PostgreSQL

**Interview Answer (Simple):**
Both Rules and Triggers react to SQL commands on a table, but they work very differently. A Rule rewrites the SQL query tree *before* execution, replacing or adding queries, whereas a Trigger runs a function *during* execution for each affected row or statement. In modern PostgreSQL, Triggers are almost always preferred because Rules are hard to debug and behave surprisingly with multi-row operations or CTEs.

**Key Points:**
- **Rule (`CREATE RULE`)**: Rewrites the query plan itself; runs once per query, not per row.
- **Trigger (`CREATE TRIGGER`)**: Executes procedural code (`BEFORE`/`AFTER`) per row or per statement.
- Rules are mostly used internally by PostgreSQL to implement Views (`ON SELECT DO INSTEAD`).
- For auditing, validation, or updating other tables, always use Triggers instead of Rules.

**Example:**
```sql
-- Rule example: silently ignore deletes on a table
CREATE RULE prevent_delete AS
ON DELETE TO audit_logs
DO INSTEAD NOTHING;

-- In practice, a BEFORE DELETE trigger is preferred for clarity.
```

**Hindi Summary:**
`Rule` query run hone se pehle hi SQL query ko rewrite kar deta hai, jabki `Trigger` execution ke dauran row-by-row ya statement par function chalata hai.
PostgreSQL internally Views banane ke liye Rules use karta hai, par developers ke liye Rules debug karna mushkil hota hai.
Real projects me hamesha Triggers use karne chahiye, Rules nahi.
