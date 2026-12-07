# Q11. What is Express.js?

**Interview Answer (Simple):**
Express.js is a lightweight and popular web framework built on top of Node.js.
While Node's built-in `http` module works, writing routes and reading request data with it takes a lot of repetitive code.
Express makes backend development much cleaner by giving us easy routing, middleware support, and simple helper methods for sending responses.

**Key Points:**
- Runs on top of Node.js's built-in `http` module.
- Gives us clean routing (`app.get`, `app.post`) and a middleware pipeline.
- Includes handy helpers like `res.json()`, `res.status()`, and `req.params`.
- Keeps structure flexible—you choose how to organize folders, databases, and libraries.

**Example:**
```js
const express = require('express');
const app = express();
app.use(express.json());
app.get('/hello', (req, res) => res.json({ message: 'Hi!' }));
app.listen(3000);
```

**Hindi Summary:**
Express.js Node.js ke upar bana ek lightweight aur popular web framework hai.
Ye humein easy routing, middleware aur `res.json()` jaise response helpers deta hai, jisse backend aur REST API banana bahut fast aur clean ho jata hai.
