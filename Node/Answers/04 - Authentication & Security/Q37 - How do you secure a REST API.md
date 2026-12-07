# Q37. How do you secure a REST API?

**Interview Answer (Simple):**
To secure a REST API, we treat every incoming request as untrusted until it is checked. We enforce HTTPS, verify identity using JWT or OAuth, and check both roles and ownership so users can only view or edit their own data. We validate every input to block database attacks, apply rate limiting to stop spam requests, and cap payload sizes. Finally, we strip sensitive fields like passwords from responses and hide internal errors.

**Key Points:**
- **HTTPS & security headers:** Always use TLS/HTTPS with `helmet()` and strict `cors()` origins.
- **Auth + ownership check:** Don't just verify login—check `order.userId === req.user.id` before returning private data.
- **Strict input validation:** Validate `req.body`, `req.params`, and `req.query` with Zod or `express-validator` (never trust raw input in DB queries).
- **Rate limit & payload cap:** Throttle requests with `express-rate-limit` and limit JSON size (`10kb`).
- **Minimal data exposure:** Exclude sensitive fields (`select('-password')`), paginate lists, and never pass tokens in URLs.

**Example:**
```js
const order = await Order.findById(req.params.id);
if (!order) return res.sendStatus(404);
if (order.userId.toString() !== req.user.id) return res.sendStatus(403);
res.json(order);
```

**Hindi Summary:**
REST API mein har request ko untrusted maano: HTTPS, JWT auth, aur role ke saath resource ownership zaroor check karo.
Input validation (Zod/`express-validator`) se injection roko, rate limiting lagao, aur response mein password jaise fields kabhi mat bhejo.
Tokens URL mein mat bhejo aur production mein generic error messages return karo.
