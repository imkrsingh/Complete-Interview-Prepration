# Q7. How does error handling work in Node.js?

**Interview Answer (Simple):**
In Node.js, we handle errors differently depending on whether the code is synchronous or asynchronous.
For regular synchronous code and `async/await`, we wrap code in a `try...catch` block so failures are caught safely.
For older callback functions, Node follows an error-first pattern where the first parameter is always `err`.
In Express apps, we forward caught errors using `next(err)` so one central error handler returns a clean response.

**Key Points:**
- Sync and `async/await`: use `try...catch` (or `.catch()` on Promises).
- Error-first callbacks: check `if (err) return ...` first inside `(err, data) => {}`.
- Express APIs: pass errors to `next(err)` to reach the central `(err, req, res, next)` middleware.
- Streams and EventEmitters: attach `.on('error', fn)` so an unexpected error doesn't crash Node.

**Example:**
```js
try {
  const user = await User.findById(req.params.id);
  res.json(user);
} catch (err) {
  next(err); // sends error to central Express error handler
}
```

**Hindi Summary:**
Node.js mein normal aur `async/await` code ke liye `try...catch` use karte hain, aur callbacks mein pehla argument `err` check karte hain.
Express mein error ko `next(err)` se central error handler ko bhejte hain taaki server crash na ho aur clean response mile.
