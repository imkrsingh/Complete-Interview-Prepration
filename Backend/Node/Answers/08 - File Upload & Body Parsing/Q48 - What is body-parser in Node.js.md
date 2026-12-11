# Q48. What is body-parser in Node.js?

**Interview Answer (Simple):**
`body-parser` is Express middleware that reads the incoming request body and converts it into a JavaScript object on `req.body`. In Node.js, request data arrives in small chunks as a stream, so without a parser you cannot directly read JSON or form data in your route. In modern Express (4.16 and above), `body-parser` is built right in as `express.json()` and `express.urlencoded()`, so you don't need to install the separate package anymore.

**Key Points:**
- Parses incoming JSON (`express.json()`) and HTML form data (`express.urlencoded({ extended: true })`).
- Must be registered with `app.use()` **before** your routes run.
- Always set a size `limit` (like `'100kb'`) to protect your server from huge payloads.
- Does **not** handle file uploads (`multipart/form-data`)—use Multer for files.

**Example:**
```js
const express = require('express');
const app = express();

app.use(express.json({ limit: '100kb' }));
app.use(express.urlencoded({ extended: true }));
app.post('/login', (req, res) => res.json(req.body));
```

**Hindi Summary:**
`body-parser` middleware incoming request ke raw data stream ko padh kar `req.body` object mein convert karta hai.
Modern Express mein ye `express.json()` aur `express.urlencoded()` ke roop mein built-in aata hai, alag package install nahi karna padta.
Ise routes se pehle lagate hain, aur file uploads (`multipart/form-data`) ke liye Multer use hota hai.
