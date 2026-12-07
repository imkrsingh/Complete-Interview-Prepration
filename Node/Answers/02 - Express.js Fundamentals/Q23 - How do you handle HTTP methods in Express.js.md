# Q23. How do you handle HTTP methods in Express.js?

**Interview Answer (Simple):**
Express handles HTTP methods by giving you a matching function directly on the `app` or `router` object.
You simply call `app.get()`, `app.post()`, `app.put()`, `app.patch()`, or `app.delete()` with the URL path and a handler function.
If the same URL needs several methods, you can chain them together using `app.route()`, or use `app.all()` to handle every method on that path.

**Key Points:**
- Built-in verb methods: `app.get()`, `app.post()`, `app.put()`, `app.patch()`, and `app.delete()`.
- `app.route('/users/:id')` lets you chain `.get()`, `.patch()`, and `.delete()` without repeating the path.
- `app.all('/webhook', fn)` runs for any HTTP method that hits that path.
- If a path exists with an unsupported verb, returning status `405 Method Not Allowed` is a good practice.

**Example:**
```js
app.route('/users/:id')
  .get((req, res) => res.json({ action: 'read' }))
  .patch((req, res) => res.json({ action: 'update' }))
  .delete((req, res) => res.json({ action: 'delete' }));
```

**Hindi Summary:**
Express mein har HTTP verb ke liye seedha method milta hai: `app.get()`, `app.post()`, `app.put()`, `app.patch()`, aur `app.delete()`.
Ek hi URL par multiple methods handle karne ke liye `app.route(path)` se chain kar sakte hain, aur sabhi methods ke liye `app.all()` use hota hai.
