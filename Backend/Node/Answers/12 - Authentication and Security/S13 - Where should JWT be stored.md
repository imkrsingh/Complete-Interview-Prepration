# S13. Where should JWT be stored?

**Interview Answer (Simple):**
The safest standard way is to store the short-lived access token in JavaScript memory, and the long-lived refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie.
We avoid `localStorage` because any XSS script on the page can read `localStorage` and steal the token.
Putting the refresh token in an `HttpOnly` cookie protects it from JavaScript, while keeping the access token in memory limits exposure.

**Key Points:**
- `localStorage` / `sessionStorage`: easy to use, but vulnerable to XSS token theft.
- `HttpOnly` cookie: safe from XSS JS reading, but needs `SameSite` or CSRF protection.
- In-memory variable: safest for short access tokens; lost on page reload, then restored via `/refresh`.
- Best combo: access token in memory + refresh token in `HttpOnly` cookie.

**Example:**
```js
res.cookie('refreshToken', refreshToken, {
  httpOnly: true, secure: true, sameSite: 'strict'
});
res.json({ accessToken }); // Client keeps accessToken in memory
```

**Hindi Summary:**
JWT ko `localStorage` mein store nahi karna chahiye kyunki XSS attack se koi bhi script use padh sakti hai.
Best tareeka hai ki short-lived access token ko app ki memory mein rakhein aur refresh token ko `HttpOnly` cookie mein.
Isse XSS aur CSRF dono se behtar safety milti hai.
