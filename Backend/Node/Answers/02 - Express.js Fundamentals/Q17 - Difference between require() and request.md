# Q17. What is the difference between require() and request?

**Interview Answer (Simple):**
These two sound a bit alike, but they are completely different things with no connection to each other.
`require()` is a Node.js function used inside your code to import modules or `npm` packages like Express.
`request` refers to an HTTP network call—in Express, `req` is the incoming request object from the user, whereas for making outgoing API calls today we use built-in `fetch` or `axios` (the old `request` npm package is deprecated).

**Key Points:**
- `require()` loads local files, built-in modules, or `npm` packages into your code.
- In Express, `req` (short for request) holds incoming user data like `req.body`, `req.params`, and `req.headers`.
- To call external APIs from Node.js, use modern `fetch()` (built into Node 18+) or `axios`.
- Easy way to remember: `require()` loads code; a request carries network data.

**Example:**
```js
const express = require('express'); // loads the Express package
const app = express();

app.post('/users', (req, res) => {
  res.json({ received: req.body }); // req holds the incoming HTTP request
});
```

**Hindi Summary:**
`require()` aur `request` bilkul alag cheezein hain—`require()` code ya `npm` packages import karne ka function hai.
Express mein `req` incoming HTTP request object hota hai jisme user ka data aata hai, aur bahar ki API call karne ke liye `fetch` ya `axios` use hota hai (purana `request` package deprecated hai).
