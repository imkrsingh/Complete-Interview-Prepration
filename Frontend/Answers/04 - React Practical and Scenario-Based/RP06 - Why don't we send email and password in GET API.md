# RP06. Why don't we send email and password in GET API?

**Interview Answer (Simple):**
We should **NEVER** send email and password in a `GET` request; login credentials must always be sent in a `POST` request body over HTTPS. In a `GET` request, parameters are appended to the URL query string, which gets exposed in browser history, server access logs, proxy logs, and `Referer` headers. `POST` places credentials inside the encrypted request body, keeping them hidden from URLs and caches.

**Key Points:**
- **URL Exposure:** `GET` query params (`?email=...&password=...`) are saved in browser history, bookmarks, and server/CDN logs.
- **Caching & Referer Leaks:** `GET` responses can be cached by browsers/proxies, and URLs can leak via the `Referer` header.
- **Correct Approach:** Always use `POST /api/login` over `HTTPS` with credentials in the JSON body.
- **Semantic Meaning:** `GET` is meant for idempotent data retrieval, whereas `POST` is for submitting sensitive data or creating a session.

**Example:**
```js
// BAD: Exposes password in URL, logs, and browser history
// fetch(`/api/login?email=${email}&password=${password}`);

// GOOD: Credentials in encrypted HTTPS POST body
await fetch("/api/login", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ email, password }),
});
```

**Hindi Summary:**
Email aur password kabhi bhi `GET` API mein nahi bhejne chahiye, hamesha `POST` API use karni chahiye. `GET` request mein data URL ke query string mein dikhta hai, jo browser history, server logs, aur proxies mein save ho jaata hai. `POST` request mein data encrypted HTTPS body ke andar jaata hai jo secure rehta hai.
