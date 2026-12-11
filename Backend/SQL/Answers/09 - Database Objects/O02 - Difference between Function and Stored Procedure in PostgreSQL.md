# O2. Difference between Function and Stored Procedure in PostgreSQL

**Interview Answer (Simple):**
A Function in PostgreSQL always runs inside a single transaction, can return a value or table, and can be called directly inside a `SELECT` statement. A Stored Procedure (added in PostgreSQL 11) is called using `CALL`, does not return a result set directly like a query, and most importantly, can manage transactions itself using `COMMIT` and `ROLLBACK`.

**Key Points:**
- **Function**: Called in `SELECT` / `WHERE`, must return a value (or `VOID`), cannot run `COMMIT` or `ROLLBACK`.
- **Procedure**: Called with `CALL proc_name()`, supports `COMMIT` and `ROLLBACK` inside loops/batches.
- Procedures can pass values back using `INOUT` parameters.
- Use Functions for reusable calculations or queries; use Procedures for batch jobs and multi-step workflows.

**Example:**
```sql
CREATE FUNCTION add_nums(a INT, b INT) RETURNS INT AS $$
  SELECT a + b;
$$ LANGUAGE SQL;

CREATE PROCEDURE cleanup_logs() LANGUAGE plpgsql AS $$
BEGIN
  DELETE FROM logs WHERE created_at < NOW() - INTERVAL '90 days';
  COMMIT;
END; $$;
```

**Hindi Summary:**
`Function` ko `SELECT` query me call kar sakte hain aur ye value return karta hai, par iske andar `COMMIT` ya `ROLLBACK` nahi kar sakte.
`Stored Procedure` ko `CALL` se chalate hain aur ye transaction control (`COMMIT`/`ROLLBACK`) kar sakta hai.
Batch jobs ya multi-step data cleanup ke liye Procedure use karte hain.
