# S16. What is CORS and how does it work in Node.js and Express?

**Interview Answer (Simple):**
**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism that blocks a frontend (like `http://localhost:3000`) from reading responses from a different **origin** (different scheme, domain, or port, like `http://localhost:5000`) unless the backend explicitly allows it via HTTP response headers like `Access-Control-Allow-Origin`. In Express.js, we configure the `cors` middleware to whitelist trusted frontend domains, allowed HTTP methods, and `credentials: true` when sending cookies or `Authorization` headers.

**Key Points:**
- **Origin = Protocol + Domain + Port:** Changing any of the three makes it cross-origin.
- **Preflight (`OPTIONS`) Request:** For non-simple requests (`PUT`, `DELETE`, `application/json` with custom headers), the browser sends an automatic `OPTIONS` check first before the real request.
- **Credentials Gotcha:** If `credentials: true` is set, you **cannot** use `origin: '*'`—you must specify exact origin URLs.
- **Why Postman works:** Postman and `curl` are not browsers, so they ignore CORS.

**Example:**
```js
import cors from "cors";

const allowedOrigins = [process.env.FRONTEND_URL, "http://localhost:3000"];

app.use(
  cors({
    origin: (origin, cb) => {
      if (!origin || allowedOrigins.includes(origin)) return cb(null, true);
      cb(new Error("Not allowed by CORS"));
    },
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    credentials: true,
  })
);
```

**Hindi Summary:**
CORS ek browser security rule hai jo alag domain/port wale frontend ko backend API access karne se rokti hai jab tak server `Access-Control-Allow-Origin` header na bheje. Express mein `cors` middleware lagakar exact frontend URLs whitelist karte hain (aur `credentials: true` ke saath `'*'` nahi lagate).
