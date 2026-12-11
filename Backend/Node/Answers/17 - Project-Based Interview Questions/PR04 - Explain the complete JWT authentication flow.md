# PR4. Explain the complete JWT authentication flow.

**Interview Answer (Simple):**
In my project, we use a two-token setup: a short-lived Access Token for 15 minutes and a Refresh Token for 7 days.
After login, the Access Token goes in the `Authorization: Bearer` header, while the Refresh Token stays safely in an `httpOnly` cookie and hashed in Redis or MongoDB.
When the Access Token expires, the frontend automatically calls `/auth/refresh` to get a fresh pair with token rotation.
On logout, we delete the stored refresh token from the server and clear the cookie.

**Key Points:**
- **Stateless API Calls:** Middleware verifies the Access Token signature using `jwt.verify()`.
- **Safe Token Payload:** Only store non-sensitive fields like `userId` and `role` in the JWT.
- **Token Rotation:** Every `/auth/refresh` call invalidates the old refresh token and issues a new one.
- **Instant Revocation:** Deleting the refresh token in DB/Redis logs the user out securely.

**Example:**
```text
1. Login     -> Access Token (15m JSON) + Refresh Token (7d httpOnly cookie)
2. API Call  -> Authorization: Bearer <accessToken> -> jwt.verify()
3. Expired   -> 401 -> POST /auth/refresh -> rotate & return new tokens
4. Logout    -> Delete refresh token from DB/Redis + clear cookie
```

**Hindi Summary:**
Hum do tokens use karte hain: 15 minute ka Access Token header mein aur 7 din ka Refresh Token `httpOnly` cookie mein.
Jab Access Token expire hota hai, frontend silently `/auth/refresh` call karke naya token pair le leta hai.
Logout par server stored refresh token delete kar deta hai aur cookie clear kar deta hai.
