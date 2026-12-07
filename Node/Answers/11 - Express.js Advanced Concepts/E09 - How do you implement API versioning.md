# E9. How do you implement API versioning?

**Interview Answer (Simple):**
API versioning lets us update or change an API without breaking older mobile apps or frontend clients.
The simplest and most common approach in Express is URL path versioning, where we mount separate routers under `/api/v1` and `/api/v2`.
Other options include passing the version in a request header (like `Accept-Version`) or as a query parameter (`?version=2`).
We only create a new version for breaking changes like renaming or removing fields, while keeping shared business logic in services.

**Key Points:**
- URL path versioning (`/api/v1/users`, `/api/v2/users`) is clearest and easiest to cache.
- Header or query-param versioning keeps URLs clean but is harder to test and debug.
- Organize route folders by version (`routes/v1`, `routes/v2`) and mount via `app.use`.
- Bump the version only on breaking changes, not when adding optional fields.
- Send deprecation headers (`Sunset`) and monitor traffic before removing old versions.

**Hindi Summary:**
API versioning isliye karte hain taaki naye changes se purane clients ya mobile apps break na hon.
Express mein sabse popular tareeka URL versioning hai (`/api/v1`, `/api/v2`), jahan har version ka alag router mount hota hai.
Naya version sirf breaking changes par banate hain aur purane version ko hatane se pehle deprecation warning dete hain.
