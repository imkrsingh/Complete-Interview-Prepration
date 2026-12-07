# Q13. What is middleware in Express.js?

**Interview Answer (Simple):**
Middleware is simply a function that runs in the middle—after a request reaches your server and before the final response is sent back.
It receives three parameters: `req` (the incoming request), `res` (the outgoing response), and `next` (a function to move to the next step).
We use middleware for shared tasks like checking if a user is logged in, parsing JSON data, or logging requests.

**Key Points:**
- Standard signature is `(req, res, next)`; error middleware uses `(err, req, res, next)`.
- Must either send a response or call `next()`, otherwise the request gets stuck waiting.
- Execution order matters—middleware runs from top to bottom in registration order.
- Examples include built-in `express.json()` and third-party packages like `cors()`.

**Example:**
```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next(); // passes control to the next middleware or route
};
app.use(logger);
```

**Hindi Summary:**
Middleware ek function hai jo request aane aur response bhejne ke beech mein chalta hai (`req, res, next`).
Iska use logging, JSON parse karne ya authentication check karne ke liye hota hai, aur isme `next()` call karna zaroori hai warna request atak jati hai.
