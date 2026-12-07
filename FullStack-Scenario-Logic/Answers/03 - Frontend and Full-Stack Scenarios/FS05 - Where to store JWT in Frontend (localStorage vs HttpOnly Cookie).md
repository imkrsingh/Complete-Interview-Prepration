# FS05. Where to store JWT in Frontend (localStorage vs HttpOnly Cookie)

**Interview Answer (Simple):**
`localStorage` is easy to use, but any JavaScript running on your page—including malicious XSS scripts—can read it and steal the token. An `HttpOnly` cookie cannot be accessed by JavaScript at all, making it much safer against XSS attacks. Because cookies are sent automatically, we protect against CSRF by setting `SameSite=Lax` or `Strict` along with `Secure: true` over HTTPS.

**Key Points:**
- `localStorage` = vulnerable to XSS (any injected script can run `localStorage.getItem('token')`).
- `HttpOnly` Cookie = immune to JS/XSS reading, browser handles attaching it automatically.
- Use `SameSite=Lax` (or `Strict`) + `Secure: true` on cookies to block CSRF attacks.
- Best hybrid pattern: short-lived access token in memory + refresh token in `HttpOnly` cookie.

**Example:**
```js
res.cookie('refreshToken', token, {
  httpOnly: true, // JS cannot read it
  secure: true,   // HTTPS only
  sameSite: 'lax',
  maxAge: 7 * 24 * 60 * 60 * 1000,
});
```

**Hindi Summary:**
`localStorage` me JWT rakhna risky hai kyunki XSS attack se koi bhi JS script token chura sakti hai.
`HttpOnly` cookie JS se read nahi ho sakti, isliye `Secure` aur `SameSite` flags ke saath cookie me rakhna sabse safe hai.
