# S1. Users, Roles and Permissions (GRANT and REVOKE)

**Interview Answer (Simple):**
In PostgreSQL, both users and groups are managed as roles. A role that can log in is usually called a user, and a role without login acts like a permission group. We use `GRANT` to give permissions like `SELECT` or `INSERT` on tables, and `REVOKE` to take them away.

**Key Points:**
- `CREATE ROLE` creates a role; adding `LOGIN` (or using `CREATE USER`) lets it connect.
- `GRANT` assigns privileges on databases, schemas, tables, or columns.
- `REVOKE` removes previously granted privileges.
- Group roles let you assign permissions once and add users to that role.

**Example:**
```sql
CREATE ROLE readonly_group;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_group;
CREATE USER app_reader WITH PASSWORD 'strong_pass';
GRANT readonly_group TO app_reader;
REVOKE INSERT, UPDATE ON users FROM app_reader;
```

**Hindi Summary:**
PostgreSQL mein users aur groups dono ko roles bolte hain. `GRANT` se table ya database ki permission dete hain, aur `REVOKE` se permission wapas lete hain.
