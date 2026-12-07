# E3. What is error-handling middleware?

**Interview Answer (Simple):**
Error-handling middleware is a special Express middleware that takes four arguments: `(err, req, res, next)`.
Express identifies it by those four parameters and automatically jumps to it whenever you pass an error to `next(err)`.
It lets us catch errors and send a clean, consistent JSON response instead of crashing or exposing raw stack traces.
We always register it at the very end of the app, after all other routes and middleware.

**Key Points:**
- Must have exactly 4 parameters: `(err, req, res, next)`.
- Must be placed last, after all routes and normal middleware.
- Triggered when `next(err)` is called or a synchronous error is thrown.
- In Express 4, async errors need `try/catch` (or a wrapper) to call `next(err)`.

**Example:**
```js
app.use((err, req, res, next) => {
  const status = err.statusCode || 500;
  res.status(status).json({ success: false, message: err.message || 'Server Error' });
});
```

**Hindi Summary:**
Error-handling middleware ek special function hai jisme 4 arguments hote hain — `(err, req, res, next)`.
Jab bhi koi error throw hota hai ya hum `next(err)` call karte hain, Express seedha is middleware par aa jata hai.
Ise hamesha sabse last mein lagate hain aur async functions mein `try/catch` se `next(err)` bhejna zaroori hai.
