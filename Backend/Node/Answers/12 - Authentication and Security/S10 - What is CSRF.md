# S10. What is CSRF?

**Interview Answer (Simple):**
CSRF, or Cross-Site Request Forgery, tricks a logged-in user's browser into sending an unwanted request to your site from another malicious website.
Because browsers automatically attach cookies to requests for your domain, your server thinks the logged-in user actually meant to do that action.
We prevent it by setting `SameSite=Strict` or `Lax` on cookies and using anti-CSRF tokens on state-changing requests.

**Key Points:**
- Happens only when authentication relies on cookies that browsers send automatically.
- Setting `sameSite: 'strict'` (or `'lax'`) stops cookies from being sent on cross-site requests.
- For extra safety, verify an unpredictable CSRF token (using libraries like `csrf-csrf`) on POST/PUT/DELETE.
- APIs using `Authorization: Bearer` headers (not cookies) are naturally safe from CSRF.

**Example:**
```js
res.cookie('session', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict' // Blocks cross-site cookie sending
});
```

**Hindi Summary:**
CSRF mein ek malicious site logged-in user ke browser se aapke server par unwanted request bhejwa deti hai.
Kyunki browser cookies automatically attach kar deta hai, server ko lagta hai request asli user ne bheji hai.
Isse bachne ke liye cookie mein `sameSite: 'strict'` lagate hain aur forms mein CSRF token use karte hain.
