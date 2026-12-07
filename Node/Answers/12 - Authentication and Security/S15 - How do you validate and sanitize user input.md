# S15. How do you validate and sanitize user input?

**Interview Answer (Simple):**
Validation means checking that user input matches the rules we expect, like type, format, and length, and rejecting bad requests with a `400` error.
Sanitization means cleaning the input, such as trimming spaces or escaping unsafe characters, before saving or using it.
In Express, we do both on the server side using libraries like `zod`, `joi`, or `express-validator` across `req.body`, `req.params`, and `req.query`.

**Key Points:**
- Validate first (check types, required fields, email format, min/max length).
- Sanitize to clean data (`trim()`, `normalizeEmail()`, strip extra unknown fields).
- Never trust frontend validation alone — always validate on the backend too.
- Check all inputs: body, query params, URL params, headers, and uploaded files.

**Example:**
```js
const { body } = require('express-validator');
router.post('/register', [
  body('email').isEmail().normalizeEmail(),
  body('name').trim().notEmpty().escape()
], registerController);
```

**Hindi Summary:**
Validation ka matlab hai check karna ki input sahi format aur rules ke mutabik hai ya nahi, warna error return karna.
Sanitization ka matlab hai input ko clean karna, jaise extra spaces hatana ya unsafe characters escape karna.
Backend par `zod`, `joi`, ya `express-validator` se hamesha validate aur sanitize karna chahiye.
