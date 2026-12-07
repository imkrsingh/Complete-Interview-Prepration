# E2. What is the difference between application-level and router-level middleware?

**Interview Answer (Simple):**
Application-level middleware is attached to the main `app` object, so it can run for every request in the whole application.
Router-level middleware is attached to an `express.Router()` instance, so it only runs for routes inside that router.
We use application-level middleware for global tasks like JSON body parsing, logging, and CORS.
We use router-level middleware for specific feature groups, like requiring login only on admin or profile routes.

**Key Points:**
- Application-level uses `app.use()` or `app.METHOD()` and covers the whole app.
- Router-level uses `router.use()` or `router.METHOD()` and covers only that router.
- Helps keep public routes open while protecting private route groups.
- Global `app` middleware runs first, then matching router middleware runs.
- Router-level middleware makes route modules reusable and easier to test.

**Hindi Summary:**
Application-level middleware `app` par lagta hai aur poori app ke requests par chalta hai, jaise CORS ya `express.json()`.
Router-level middleware `express.Router()` par lagta hai aur sirf usi router ke routes par chalta hai, jaise admin routes par auth.
Main farq scope ka hai — global kaam ke liye `app` aur specific routes ke liye `router` use karte hain.
