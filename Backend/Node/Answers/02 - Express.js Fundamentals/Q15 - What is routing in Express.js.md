# Q15. What is routing in Express.js?

**Interview Answer (Simple):**
Routing is how your Express app decides which function should run when a user hits a specific URL with a specific HTTP method.
For example, a `GET` request to `/users` runs a function that returns users, while a `POST` request to `/users` creates a new user.
In bigger projects, we organize routes into separate files using `express.Router()` so the main file stays clean.

**Key Points:**
- Pattern is `app.METHOD(PATH, HANDLER)` such as `app.get('/users', fn)`.
- Supports dynamic URL parts using colons like `/users/:id` (read via `req.params.id`).
- `app.route('/users/:id')` lets you chain `.get()`, `.put()`, and `.delete()` on one path.
- `express.Router()` groups related routes into modular files (like `routes/users.js`).

**Example:**
```js
app.get('/users', (req, res) => res.json(users));
app.post('/users', (req, res) => res.status(201).json(req.body));
app.get('/users/:id', (req, res) => res.json({ id: req.params.id }));
```

**Hindi Summary:**
Routing ka matlab hai har HTTP method aur URL path ko ek handler function se jodna (jaise `GET /users` par list bhejna).
Dynamic values ke liye `/users/:id` use karte hain, aur bade projects mein `express.Router()` se routes ko alag files mein rakhte hain.
