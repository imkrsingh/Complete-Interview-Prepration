# RP05. Access Token vs Refresh Token and Expiry Detection in Frontend

**Interview Answer (Simple):**
An **Access Token** is a short-lived credential (e.g., 5–15 minutes) sent with every API request to prove the user is authorized, while a **Refresh Token** is a long-lived credential (e.g., 7–30 days) stored securely and used solely to obtain a new Access Token when the current one expires. The frontend detects access token expiry in two ways: **reactively** when the backend returns `401 Unauthorized` (handled in an API interceptor to refresh and retry), or **proactively** by decoding the JWT payload and checking its `exp` timestamp before sending a request (noting that frontend decoding never verifies the signature).

**Key Points:**
- **Access Token:** Short-lived, sent in the `Authorization` header (or `HttpOnly` cookie) on every protected API call; limits damage if leaked.
- **Refresh Token:** Long-lived, ideally stored in an `HttpOnly`, `Secure` cookie and sent only to `/auth/refresh`; can be revoked on the server and keeps users logged in seamlessly.
- **Reactive Expiry Detection (`401`):** An Axios/fetch interceptor catches `401 Unauthorized`, calls `/auth/refresh`, and retries the original failed request.
- **Proactive Expiry Detection (JWT `exp`):** Decode the base64url payload (normalize `-`/`_` to `+`/`/` before `atob(...)`) and check `payload.exp * 1000 < Date.now()`.
- **HttpOnly Cookie Caveat:** If the access token is in an `HttpOnly` cookie, JavaScript cannot read it, so the frontend relies on `401` responses or an `expiresAt` timestamp returned at login.

**Example:**
```js
// 1. Proactive check (when access token is accessible in memory/JS)
function isTokenExpired(token) {
  if (!token) return true;
  const base64 = token.split(".")[1].replace(/-/g, "+").replace(/_/g, "/");
  const payload = JSON.parse(atob(base64));
  return payload.exp * 1000 < Date.now();
}

// 2. Reactive check: Axios interceptor silently refreshes expired access token
api.interceptors.response.use(
  (res) => res,
  async (err) => {
    if (err.response?.status === 401 && !err.config._retry) {
      err.config._retry = true;
      await api.post("/auth/refresh"); // Uses HttpOnly refresh token cookie
      return api(err.config);
    }
    return Promise.reject(err);
  }
);
```

**Hindi Summary:**
Access Token ek short-lived token hota hai (jaise 15 minute) jo har API request ke saath authentication ke liye jaata hai, jabki Refresh Token ek long-lived token hota hai (jaise 7-30 din) jo sirf tab use hota hai jab Access Token expire ho jaaye aur naya Access Token lena ho. Frontend ko token expire hone ka pata do tareekon se chalta hai: jab backend `401 Unauthorized` error bheje (reactive, interceptor se refresh karke retry karna) ya JWT payload decode karke `exp` timestamp check karne se (proactive). Agar token `HttpOnly` cookie mein ho, toh JS use padh nahi sakta, isliye `401` response par refresh trigger kiya jaata hai.
