# D3. Designing Multi-Tenant Database Architecture

**Interview Answer (Simple):**
Multi-tenancy means one SaaS application serves multiple companies (tenants) safely. There are three main patterns: shared database with a `tenant_id` column, separate schemas per tenant, or separate databases per tenant. Most startups start with a shared table + `tenant_id` + PostgreSQL Row-Level Security (RLS) because it is easy to scale and maintain.

**Key Points:**
- **Shared tables (`tenant_id`)**: cheapest and easiest to migrate; enforce isolation with RLS.
- **Schema per tenant**: better logical isolation, but migrations must run on every schema.
- **Database per tenant**: strongest isolation for enterprise/compliance, highest cost.
- Always include `tenant_id` in composite indexes, e.g., `(tenant_id, created_at)`.

**Example:**
```sql
CREATE TABLE projects (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  name TEXT NOT NULL
);

CREATE INDEX idx_projects_tenant ON projects (tenant_id, id);
```

**Hindi Summary:**
Multi-tenant architecture mein ek hi app kai companies ka data handle karta hai. Sabse common tarika shared tables mein `tenant_id` column rakhna aur Row-Level Security (RLS) se har tenant ka data alag rakhna hai.
