# S7. What is Helmet.js in Node.js?

**Interview Answer (Simple):**
Helmet.js is a lightweight Express middleware that secures your app by automatically setting important HTTP security headers.
With just one line, `app.use(helmet())`, it helps protect against common attacks like XSS, clickjacking, and MIME-type sniffing.
It also removes the `X-Powered-By` header so attackers cannot easily tell your server is running Express.

**Key Points:**
- Easy one-line setup registered early before your routes.
- Sets headers like `Content-Security-Policy`, `X-Frame-Options`, and `Strict-Transport-Security`.
- Hides `X-Powered-By: Express` to reduce server fingerprinting.
- Still needs input validation and auth — Helmet is one security layer, not a full shield.

**Example:**
```js
const express = require('express');
const helmet = require('helmet');

const app = express();
app.use(helmet()); // Register early, before routes
```

**Hindi Summary:**
Helmet.js ek Express middleware hai jo automatically important HTTP security headers set karta hai.
Ye XSS, clickjacking aur MIME sniffing jaise common attacks se bachata hai aur `X-Powered-By` header hata deta hai.
Bas `app.use(helmet())` ko routes se pehle lagana hota hai.
