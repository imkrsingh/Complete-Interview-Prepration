# E7. How do you validate request data?

**Interview Answer (Simple):**
We validate request data using middleware that checks `req.body`, `req.params`, and `req.query` before the controller runs.
Libraries like `Zod`, `Joi`, or `express-validator` let us define clear rules like required fields, valid emails, or minimum password length.
If the input is invalid, we immediately return a `400` or `422` response with clear field errors instead of hitting the database.
We also sanitize inputs by trimming spaces or stripping harmful characters to prevent crashes and injection attacks.

**Key Points:**
- Always validate at the route boundary before running business logic or DB queries.
- Check all input sources: `req.body`, `req.params` (like IDs), and `req.query`.
- Use schema libraries (`Zod`, `Joi`) or `express-validator` for clean rules.
- Return `400` or `422` with helpful messages instead of letting bad data cause a `500`.
- Sanitize inputs (`trim`, `normalizeEmail`) to prevent NoSQL and XSS injection.

**Hindi Summary:**
Request data (`body`, `params`, `query`) ko controller se pehle ek middleware mein validate karna chahiye.
Iske liye `Zod`, `Joi` ya `express-validator` use karte hain aur galat data par `400` ya `422` error return karte hain.
Saath hi inputs ko sanitize (trim, escape) bhi karte hain taaki database safe rahe aur server crash na ho.
