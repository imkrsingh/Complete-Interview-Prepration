# E12. How do you implement rate limiting?

**Interview Answer (Simple):**
Rate limiting protects your API from abuse, brute-force logins, and traffic spikes by capping how many requests a user or IP can make in a time window.
In Express, we use the `express-rate-limit` middleware to set a time window and max request count, returning `429 Too Many Requests` when exceeded.
We apply stricter limits on sensitive routes like login, OTP, and password reset, and higher limits on normal API routes.
In production with multiple server instances, we connect it to a shared Redis store so all servers share the same request count.

**Key Points:**
- Use `express-rate-limit` with `windowMs` and `max` to limit requests per IP or user ID.
- Return HTTP `429` along with a `Retry-After` header when limits are exceeded.
- Put strict limits on auth/OTP routes and set `trust proxy` behind load balancers.
- Use a Redis store instead of in-memory storage when running multiple server instances.

**Example:**
```js
const rateLimit = require('express-rate-limit');
const apiLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 100,
  message: { message: 'Too many requests, try again later' } });
app.use('/api', apiLimiter);
```

**Hindi Summary:**
Rate limiting API ko spam, DDoS aur brute-force attacks se bachane ke liye lagate hain, jaise `express-rate-limit` package se.
Limit cross hone par `429` status return karte hain, aur login/OTP routes par strict limit rakhte hain.
Production mein multiple servers hone par Redis store use karna zaroori hai taaki saare servers ka counter shared rahe.
