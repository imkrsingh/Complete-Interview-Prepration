# Q19. What is the difference between res.send() and res.json()?

**Interview Answer (Simple):**
Both `res.send()` and `res.json()` send a response back to the client and end the request, but they are meant for slightly different cases.
`res.send()` is a general method that can send plain text, HTML, a Buffer, or an object, and it guesses the `Content-Type` header automatically.
`res.json()` is built specifically for APIs—it converts any value (even `null` or strings) to JSON and always sets the header to `application/json`.

**Key Points:**
- Use `res.json()` for REST APIs so clients reliably get valid JSON with `application/json`.
- Use `res.send()` when returning plain text or HTML (such as `'OK'` on a health check).
- Under the hood, `res.json()` formats the value with `JSON.stringify()` and calls `res.send()`.
- Both methods end the response, so never send another response after calling them.

**Example:**
```js
app.get('/health', (req, res) => res.send('OK'));          // Content-Type: text/html
app.get('/api/user', (req, res) => res.json({ id: 1 }));   // Content-Type: application/json
```

**Hindi Summary:**
`res.send()` text, HTML, Buffer ya object kuch bhi bhej sakta hai aur content-type khud guess karta hai.
`res.json()` khas JSON ke liye hai—ye value ko JSON mein convert karke `application/json` header set karta hai, isliye REST APIs mein `res.json()` hi best hai.
