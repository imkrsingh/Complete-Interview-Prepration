# DS02. Choosing between MongoDB and PostgreSQL for a new project

**Interview Answer (Simple):**
I start by looking at the data structure and consistency needs of the project.
If the data is structured, has many relationships (joins), and needs strict ACID transactions like payments or orders, I choose PostgreSQL.
If the data schema changes frequently, is deeply nested (like product catalogs or logs), and needs fast horizontal scaling, I choose MongoDB.
In many real apps, PostgreSQL with `JSONB` gives the best of both worlds unless we specifically need MongoDB's sharding.

**Key Points:**
- PostgreSQL: best for relational data, complex joins, and strong ACID guarantees.
- MongoDB: best for flexible schemas, nested documents, and high write throughput.
- PostgreSQL `JSONB` handles semi-structured fields without losing SQL power.
- Never choose a DB just for hype; match it to query patterns and team familiarity.

**Example:**
```text
Orders / Payments / Users  --> PostgreSQL (ACID + Joins + Foreign Keys)
Product Catalog / CMS      --> MongoDB (Flexible schema per category)
Hybrid (mostly structured) --> PostgreSQL + JSONB column for extra attributes
```

**Hindi Summary:**
Agar data structured hai, joins aur strict transactions chahiye (jaise payments/orders), toh PostgreSQL best hai.
Agar schema baar-baar change hota hai aur nested documents store karne hain (jaise catalog/logs), toh MongoDB choose karo.
