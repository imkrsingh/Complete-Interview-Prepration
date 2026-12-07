# Q34. How does JWT work?

**Interview Answer (Simple):**
When a user logs in, the server creates a JWT with their user ID, role, and expiry time, and signs it with a secret key. The client stores this token—ideally in an `httpOnly` cookie that browser JavaScript cannot read—and sends it with every API request. On the backend, middleware checks the signature and expiry using the same secret key. If valid, the server immediately knows who the user is without querying the database.

**Key Points:**
- **Step 1 (Login):** Verify credentials, then run `jwt.sign(payload, secret, { expiresIn: '15m' })`.
- **Step 2 (Send & store):** Return in an `httpOnly` cookie or send via `Authorization: Bearer <token>` header.
- **Step 3 (Verify):** `jwt.verify(token, secret)` confirms the token was not tampered with and is not expired.
- **Step 4 (Refresh & logout):** Pair short access tokens with longer refresh tokens stored in the DB so you can revoke access.

**Example:**
```js
// Client sends header: Authorization: Bearer <token>
const decoded = jwt.verify(token, process.env.JWT_SECRET);
req.user = decoded; // { id, role, iat, exp }
```

**Hindi Summary:**
Login par server user details aur expiry daal kar secret key se JWT sign karke client ko bhejta hai.
Client har request mein cookie ya `Authorization: Bearer` header se token wapas bhejta hai.
Server `jwt.verify()` se signature aur expiry check karta hai — sahi hone par bina DB check kiye user ko allow kar deta hai.
