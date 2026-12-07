# E11. How do you prevent duplicate API requests or duplicate records?

**Interview Answer (Simple):**
Duplicate issues happen on two sides: repeated client requests (double-clicks or network retries) and race conditions in the database.
To handle duplicate requests, especially for payments or orders, the client sends a unique `Idempotency-Key` header so the server runs it once and returns the saved response on retries.
To prevent duplicate records in the database, we add a unique index (like on `email`) instead of relying on a risky "check then insert" in code.
If two requests arrive at the exact same time, the database blocks the second insert with a conflict error (`409`), or we use an atomic upsert.

**Key Points:**
- Use an `Idempotency-Key` header on POST requests so retries return the original result.
- Disabling submit buttons on the frontend helps UX, but never rely on it alone.
- Add database-level `unique` indexes (or composite unique indexes) as the real guarantee.
- Catch duplicate key errors (MongoDB code `11000`) and return `409 Conflict`.
- Avoid "check then insert" race conditions; use unique constraints, atomic upserts, or transactions.

**Hindi Summary:**
Duplicate requests rokne ke liye client se `Idempotency-Key` header lete hain taaki retry par same action dobara na ho.
Duplicate database records rokne ke liye sirf code mein check karne ke bajaye DB par `unique` index lagate hain aur error `11000` par `409` return karte hain.
Frontend par button disable karna sirf UX hai — asli safety DB unique constraint aur idempotency key se milti hai.
