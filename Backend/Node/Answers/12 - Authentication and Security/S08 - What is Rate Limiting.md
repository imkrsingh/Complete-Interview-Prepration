# S8. What is Rate Limiting?

**Interview Answer (Simple):**
Rate limiting controls how many requests a user or IP address can send to your API within a fixed time window.
For example, you might allow 100 requests per minute per IP, and return a `429 Too Many Requests` error if someone crosses that limit.
It protects your server from brute-force login attempts, API abuse, scraping, and basic denial-of-service floods.

**Key Points:**
- Caps requests per time window (e.g., 100 requests per minute, or 5 login tries per 15 min).
- Returns HTTP status `429 Too Many Requests` when the limit is exceeded.
- Implemented in Express using `express-rate-limit`.
- Use a Redis store instead of memory when running multiple server instances.

**Example:**
```js
const rateLimit = require('express-rate-limit');
app.use('/api', rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100,            // 100 requests per IP
  message: { error: 'Too many requests, try again later.' }
}));
```

**Hindi Summary:**
Rate limiting ka matlab hai ek fixed time mein user ya IP kitni requests bhej sakta hai, uski limit set karna.
Agar koi limit cross karta hai, to server `429 Too Many Requests` error deta hai.
Ye brute-force attacks, API abuse aur server overload se bachata hai.
