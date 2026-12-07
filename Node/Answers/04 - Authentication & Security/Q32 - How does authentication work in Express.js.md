# Q32. How does authentication work in Express.js?

**Interview Answer (Simple):**
Authentication in Express has three simple steps: verify login, give the user a pass, and check it on every request. When a user logs in, we check their password against the hashed (scrambled) password saved in the database using `bcrypt`. If it matches, the server creates a JWT token or a session cookie and sends it back. After that, an Express middleware verifies that token or cookie before any protected route runs.

**Key Points:**
- **Never store plain passwords:** Always hash passwords with `bcrypt` or `argon2` before saving.
- **Session vs JWT:** Sessions store a session ID on the server; JWT stores signed user details inside the token.
- **Auth middleware:** Reads the token from an `httpOnly` cookie or `Authorization: Bearer <token>` header and sets `req.user`.
- **Protect login route:** Add rate limiting on login endpoints to stop brute-force password guessing.

**Example:**
```js
function auth(req, res, next) {
  const token = req.cookies?.token || req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ message: 'Login required' });
  try { req.user = jwt.verify(token, process.env.JWT_SECRET); next(); }
  catch { res.status(401).json({ message: 'Invalid token' }); }
}
```

**Hindi Summary:**
Express mein login par password ko `bcrypt` se verify karke user ko session cookie ya JWT token diya jaata hai.
Uske baad har protected API request par ek auth middleware token check karke `req.user` set karta hai.
Token missing ya galat ho to middleware request ko `401 Unauthorized` ke saath wahin rok deta hai.
