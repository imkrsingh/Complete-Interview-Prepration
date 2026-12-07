# E6. How do you implement centralized error handling?

**Interview Answer (Simple):**
Centralized error handling means sending every error in the app to one single error-handling middleware instead of handling errors separately in every route.
We usually create a small `AppError` class to attach an HTTP status code and message to errors.
In async routes, we use `try/catch` or an `asyncHandler` wrapper to forward any failure to `next(err)`.
Then our single error handler at the end logs the error, hides stack traces in production, and sends a uniform JSON response.

**Key Points:**
- Register one 4-argument `errorHandler(err, req, res, next)` at the end of `app.js`.
- Create a custom `AppError` class with `message` and `statusCode`.
- Wrap async controllers (or use `try/catch`) so rejected promises reach `next(err)`.
- Format DB, validation, and JWT errors cleanly in one single place.

**Example:**
```js
const asyncHandler = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

router.get('/:id', asyncHandler(async (req, res) => {
  if (!user) throw new AppError('User not found', 404); // caught & sent to errorHandler
  res.json(user);
}));
```

**Hindi Summary:**
Centralized error handling mein har route mein `res.status(500)` likhne ke bajaye saare errors ko `next(err)` se ek central middleware mein bhejte hain.
Iske liye ek `AppError` class, async errors ke liye `asyncHandler` wrapper, aur sabse last mein ek 4-argument error handler lagate hain.
