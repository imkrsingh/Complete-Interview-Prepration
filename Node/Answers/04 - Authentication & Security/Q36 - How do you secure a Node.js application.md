# Q36. How do you secure a Node.js application?

**Interview Answer (Simple):**
Securing a Node.js app means adding safety checks at every layer instead of relying on one tool. I keep secrets in environment variables, enforce HTTPS, add `helmet` for safe HTTP headers, and restrict CORS so only trusted websites can call our API. I also validate all user input, hash passwords with `bcrypt`, limit request sizes, and add rate limiting. Finally, I hide stack traces in production and run `npm audit` to catch vulnerable packages.

**Key Points:**
- **Headers & CORS:** Use `helmet()` for security headers and allow only trusted domains in `cors()`.
- **Input validation:** Validate request data with Zod, Joi, or `express-validator` to block injections and XSS.
- **Auth & cookies:** Hash passwords with `bcrypt`, use short-lived JWTs, and store tokens in `httpOnly`, `SameSite` cookies.
- **Abuse protection:** Add `express-rate-limit` on APIs/login and cap payloads with `express.json({ limit: '10kb' })`.
- **Safe errors & dependencies:** Never send stack traces to users, keep `.env` out of Git, and run `npm audit`.

**Example:**
```js
app.use(helmet());
app.use(cors({ origin: 'https://myapp.com', credentials: true }));
app.use(express.json({ limit: '10kb' }));
app.use('/api', rateLimit({ windowMs: 60_000, max: 100 }));
```

**Hindi Summary:**
Node app secure karne ke liye layers mein kaam karo: HTTPS, `helmet`, strict CORS, aur `.env` secrets safe rakho.
User input ko Zod ya `express-validator` se validate karo, passwords `bcrypt` se hash karo, aur rate limiting + body size limit lagao.
Production mein error stack trace hide rakho aur `npm audit` se packages update rakho.
