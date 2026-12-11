# MSC1. Preventing NoSQL Injection ($ne, $gt, express-mongo-sanitize)

**Interview Answer (Simple):**
NoSQL injection happens when an attacker sends JSON objects containing MongoDB operators like `{ "$ne": null }` or `{ "$gt": "" }` instead of plain strings in `req.body` or `req.query`. If your app passes that unvalidated input straight into `findOne()`, it can bypass login checks or leak records. You prevent it by validating input types with Zod or Joi, using Mongoose schema casting, and stripping keys starting with `$` or containing `.` using `express-mongo-sanitize`.

**Key Points:**
- Attackers send `{ "password": { "$ne": "" } }` to match any user when JSON is parsed directly.
- Always validate and enforce primitive types (`String`, `Number`) on user input with Zod/Joi.
- Use `express-mongo-sanitize` middleware to strip `$` and `.` keys from `req.body`, `req.query`, and `req.params`.
- Avoid `$where` and server-side JavaScript execution, which can allow code injection.

**Example:**
```js
import mongoSanitize from "express-mongo-sanitize";

app.use(express.json());
app.use(mongoSanitize()); // removes keys like $ne, $gt from req.body/query/params

// Also cast/validate explicitly before querying
const user = await User.findOne({ email: String(req.body.email) });
```

**Hindi Summary:**
NoSQL injection tab hota hai jab attacker plain string ki jagah `{ "$ne": "" }` jaise MongoDB operators JSON me bhej kar login bypass kar deta hai. Ise rokne ke liye Zod/Joi se input type validate karein aur `express-mongo-sanitize` middleware se `$` aur `.` wale keys hata dein.
