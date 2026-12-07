# S4. Securing PostgreSQL Connections (SSL, Least Privilege)

**Interview Answer (Simple):**
To secure PostgreSQL connections, we encrypt traffic in transit using SSL/TLS so passwords and data cannot be sniffed on the network. We also follow least privilege, meaning the application connects with a restricted role that only has permissions it actually needs. Finally, we restrict which IP addresses can connect using `pg_hba.conf` and firewalls.

**Key Points:**
- Enable SSL in PostgreSQL (`ssl = on`) and require `sslmode=verify-full` in clients.
- Never connect your backend app as the `postgres` superuser.
- Restrict network access in `pg_hba.conf` using `scram-sha-256` authentication.
- Store database credentials in environment variables or a secret manager, not in code.

**Example:**
```javascript
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: { rejectUnauthorized: true }
});
```

**Hindi Summary:**
PostgreSQL connection ko secure karne ke liye SSL encryption on rakhein taaki data safe rahe. App ko kabhi superuser se connect na karein, sirf zaroori permissions wala user dein aur `pg_hba.conf` se IP restrict karein.
