# OC8. Write a Custom Auth Middleware in Express

**Interview Answer (Simple):**
An Express auth middleware reads the `Authorization: Bearer <token>` header, verifies the token (e.g., with `jsonwebtoken`), attaches the decoded user to `req.user`, and calls `next()`. If the header is missing or invalid, it immediately returns `401 Unauthorized` without calling `next()`.

**Key Points:**
- Always `return` after `res.status(401).json(...)` so execution does not fall through.
- Distinguish `401` (missing/invalid token) from `403` (valid token, insufficient role).
- Attach `req.user = decoded` so downstream route handlers can identify the caller.

**Example:**
```js
const jwt = require("jsonwebtoken");

function authMiddleware(req, res, next) {
  const header = req.headers.authorization;
  if (!header || !header.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing token" });
  }
  try {
    const token = header.split(" ")[1];
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
}
```

**Hindi Summary:**
Auth middleware `req.headers.authorization` se Bearer token nikaal kar `jwt.verify()` se check karta hai. Token sahi ho to `req.user` set karke `next()` call karte hain, warna `401` error return karke request wahin rok dete hain.
