# S9. What is XSS?

**Interview Answer (Simple):**
XSS, or Cross-Site Scripting, happens when an attacker injects malicious JavaScript into a website so it runs in other users' browsers.
Because the browser thinks the script came from your trusted site, the attacker can steal session data, redirect users, or act on their behalf.
We prevent XSS mainly by escaping output before rendering it, avoiding dangerous DOM properties like `innerHTML`, and using a Content Security Policy.

**Key Points:**
- Three types: Stored (saved in DB), Reflected (from URL/query), and DOM-based (client JS).
- Never insert raw user input with `innerHTML` or `dangerouslySetInnerHTML`; use `textContent`.
- Modern frameworks like React escape values inside `{}` automatically.
- Add `HttpOnly` cookies and a strict `Content-Security-Policy` header via Helmet.

**Example:**
```js
// Bad: runs <script> or <img onerror=...>
element.innerHTML = userInput;
// Good: treats input as plain text only
element.textContent = userInput;
```

**Hindi Summary:**
XSS mein attacker aapki website par malicious JavaScript inject kar deta hai jo doosre users ke browser mein run hoti hai.
Isse bachne ka sabse main tareeka hai user input ko escape karna aur `innerHTML` ki jagah `textContent` use karna.
Saath mein `HttpOnly` cookies aur Helmet ka `Content-Security-Policy` header extra safety deta hai.
