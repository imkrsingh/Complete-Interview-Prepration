# SL03. Clean Architecture, Repository Pattern and Service Layer

**Interview Answer (Simple):**
Putting Express `req/res`, business rules, and Mongoose/SQL queries inside one controller file becomes unmaintainable fast.
- **Layered / Clean Architecture** separates **Controllers** (HTTP parsing & status codes), **Service Layer** (pure business logic, unaware of Express or HTTP), and **Repository Layer** (database queries).
- **Repository Pattern:** Wraps all SQL/MongoDB queries behind methods like `userRepo.findByEmail(email)`—so business logic stays clean, unit-testable with fake repos, and you can swap ORMs/DBs without rewriting business rules.

**Key Points:**
- **Hexagonal (Ports & Adapters) Architecture:** Core domain defines interfaces ("Ports"); Express, PostgreSQL, and Stripe are swappable "Adapters" on the outside.
- **Dependency Direction:** Outer layers (HTTP/DB) depend on inner Domain/Services—never the reverse!

**Example:**
```text
HTTP Route -> Controller (Zod validate + res.json)
                 └──> Service (Pure Business Logic)
                        └──> Repository (PostgreSQL / Mongoose queries)
```

**Hindi Summary:**
Controller mein sirf HTTP `req/res` rakhein, **Service Layer** mein pure business logic, aur **Repository Layer** mein DB queries. Isse code clean rehta hai aur bina DB chalaye unit testing easy ho jaati hai.
