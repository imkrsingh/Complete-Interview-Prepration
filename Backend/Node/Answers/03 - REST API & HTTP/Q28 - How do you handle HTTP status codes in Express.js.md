# Q28. How do you handle HTTP status codes in Express.js?

**Interview Answer (Simple):**
In Express, we set a status code using `res.status(code)` before sending the response, like `res.status(201).json(user)` when creating a user. For errors, we pass the error to `next(err)` so it goes to one central error handler placed at the bottom of the app. That central error handler reads the status code from the error—or defaults to `500` for unexpected bugs—and sends a clean JSON error back.

**Key Points:**
- **Success codes:** Use `res.status(200).json(data)`, `res.status(201).json(created)`, or `res.sendStatus(204)` for delete.
- **Custom error status:** Attach `err.statusCode` (like `404` or `400`) before calling `next(err)`.
- **Central error middleware:** A 4-argument function `(err, req, res, next)` placed last catches all errors cleanly.
- **Never fake `200`:** Do not return HTTP `200` with `{ success: false }`, because tools and caches treat `200` as success.

**Example:**
```js
app.use((err, req, res, next) => {
  const status = err.statusCode || 500;
  res.status(status).json({ success: false, message: err.message || 'Server error' });
});
```

**Hindi Summary:**
Express mein `res.status(code).json(...)` se status code bhejte hain, jaise create par 201 aur not found par 404.
Errors ke liye `next(err)` call karte hain aur sabse last mein ek 4-argument error middleware lagate hain jo status code set karta hai.
Error aane par kabhi `200` status mat bhejo, hamesha sahi 4xx ya 5xx code use karo.
