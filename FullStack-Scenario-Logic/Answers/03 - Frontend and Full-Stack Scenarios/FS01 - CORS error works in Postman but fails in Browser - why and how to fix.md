# FS01. CORS error works in Postman but fails in Browser - why and how to fix

**Interview Answer (Simple):**
CORS (Cross-Origin Resource Sharing) is a security rule enforced only by web browsers, not by Postman or cURL. When your React app on `localhost:3000` calls an API on `localhost:5000`, the browser blocks it unless the server sends `Access-Control-Allow-Origin`. To fix this, configure the `cors` middleware on the backend to allow your specific frontend domain, and set `credentials: true` if you send cookies.

**Key Points:**
- Postman is a dev tool, so it ignores browser Same-Origin Policy.
- Browser sends a preflight `OPTIONS` request first for non-simple requests (like `PUT` or custom headers).
- Never use `origin: '*'` in production if `credentials: true` is enabled; browsers will reject it.
- Always whitelist exact frontend origins using environment variables.

**Example:**
```js
import cors from 'cors';

app.use(cors({
  origin: ['https://myapp.com', 'http://localhost:3000'],
  credentials: true,
}));
```

**Hindi Summary:**
CORS sirf browser ka security check hai, isliye Postman me API chalti hai par browser me block ho jati hai.
Fix karne ke liye backend me `cors` middleware lagao aur apna frontend URL whitelist karo.
