# PR6. How do you handle errors in your project?

**Interview Answer (Simple):**
In my project, we use centralized error handling instead of writing `try/catch` in every controller.
For expected failures like invalid input or missing records, our services throw a custom `AppError` with an HTTP status code.
An `asyncHandler` wrapper catches rejected promises and passes them to one global Express error middleware at the end.
That middleware logs the full error internally, maps known database or JWT errors, and sends a clean JSON message without leaking stack traces in production.

**Key Points:**
- **`AppError` Class:** Marks expected business errors with `statusCode` and `isOperational = true`.
- **`asyncHandler`:** Removes repetitive `try/catch` blocks from Express route handlers.
- **Error Mapping:** Converts Mongoose `CastError`, duplicate key `11000`, and JWT errors into clear 4xx responses.
- **Prod Safety:** Returns a generic `500` message in production for unexpected bugs.

**Example:**
```js
const errorHandler = (err, req, res, next) => {
  const status = err.statusCode || 500;
  logger.error({ err, requestId: req.id });
  res.status(status).json({ success: false, message: err.isOperational ? err.message : 'Something went wrong' });
};
```

**Hindi Summary:**
Project mein centralized error handling use hoti hai jahan har controller mein `try/catch` nahi likhna padta.
Expected errors ke liye service `AppError` throw karti hai aur `asyncHandler` use global `errorHandler` tak bhej deta hai.
Global middleware DB/JWT errors ko sahi status code mein badalta hai aur production mein stack trace hide rakhta hai.
