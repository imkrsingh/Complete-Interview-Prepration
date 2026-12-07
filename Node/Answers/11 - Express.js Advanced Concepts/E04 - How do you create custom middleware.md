# E4. How do you create custom middleware?

**Interview Answer (Simple):**
To create custom middleware, you write a function that accepts `(req, res, next)` and register it with `app.use()` or on a specific route.
Inside the function, you can run logic like logging or checking a token, and attach data to `req` for later handlers.
When the work is done, you call `next()` to pass control forward, or send a response early to stop the request.
If you forget to call `next()` or send a response, the request will hang forever.

**Key Points:**
- Standard signature is `(req, res, next)`.
- Always end by either calling `next()` or sending a response with `res`.
- Use a factory function (returning middleware) when you need options like roles.
- Attach shared data (like `req.user`) so the route handler can use it.

**Example:**
```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
};
app.use(logger);
```

**Hindi Summary:**
Custom middleware banane ke liye bas ek function likhna hota hai jisme `(req, res, next)` parameters hote hain.
Isme hum logging, auth token check ya validation kar sakte hain aur `req` mein data add kar sakte hain.
Kaam hone par `next()` call karna zaroori hai, warna request wahin atak jayegi.
