# S1. What is the difference between Access Token and Refresh Token?

**Interview Answer (Simple):**
An access token is a short-lived token, usually valid for 5 to 15 minutes, that the client sends with every API request to prove the user is logged in.
A refresh token is a long-lived token, valid for days or weeks, whose only job is to get a new access token when the old one expires.
We use both so that if an access token is stolen, the damage is very small, while the user still stays logged in smoothly without typing their password again.

**Key Points:**
- Access token: short life (5–15 min), sent in every API request header.
- Refresh token: long life (7–30 days), sent only to the `/refresh` endpoint.
- Refresh tokens are stored in the database, so the server can revoke them on logout.
- Using both balances strong security with a good user experience.

**Example:**
```text
1. Login         -> Server returns Access Token (15m) + Refresh Token (7d)
2. API call      -> Client sends Access Token in Authorization header
3. Expired (401) -> Client calls POST /refresh with Refresh Token
4. Response      -> Server returns a new Access Token
```

**Hindi Summary:**
Access token chhota hota hai (5–15 min) aur har API request mein jaata hai.
Refresh token lamba hota hai (7–30 din) aur sirf naya access token lene ke kaam aata hai.
Isse user ko baar-baar login nahi karna padta aur token leak hone par risk bhi kam rehta hai.
