# S12. What is HTTP-only Cookie?

**Interview Answer (Simple):**
An `HttpOnly` cookie is a cookie that JavaScript in the browser cannot read or modify through `document.cookie`.
The browser still sends it automatically to the server with matching HTTP requests.
This makes it much safer for storing session IDs or refresh tokens, because even if an XSS attack runs JavaScript on your page, it cannot steal the cookie.

**Key Points:**
- Blocks client-side JavaScript (`document.cookie`) from accessing the token.
- Protects tokens from XSS theft, unlike `localStorage`.
- Always combine it with `secure: true` (HTTPS only) and `sameSite: 'strict'` (CSRF defense).
- Best used for session IDs and refresh tokens.

**Example:**
```js
res.cookie('refreshToken', token, {
  httpOnly: true,    // JS cannot read it
  secure: true,      // Sent over HTTPS only
  sameSite: 'strict' // Protects against CSRF
});
```

**Hindi Summary:**
`HttpOnly` cookie ek aisi cookie hoti hai jise browser ka JavaScript (`document.cookie`) read nahi kar sakta.
Browser har HTTP request ke saath ise server ko automatically bhej deta hai.
Isliye XSS attack hone par bhi hacker aapka token chura nahi paata.
