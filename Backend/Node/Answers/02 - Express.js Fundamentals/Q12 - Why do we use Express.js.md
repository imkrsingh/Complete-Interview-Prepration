# Q12. Why do we use Express.js?

**Interview Answer (Simple):**
We use Express.js because building a web server with plain Node.js requires too much manual boilerplate code.
In raw Node, you have to write manual `if/else` blocks for every URL, parse JSON bodies by hand, and set response headers yourself.
Express handles all of that out of the box and lets us plug in ready-made packages for authentication, CORS, and logging.

**Key Points:**
- Removes repetitive setup for routing, URL parameters, and JSON request parsing.
- Clean middleware system lets you add auth, validation, or error handling in one place.
- Huge ecosystem of plugins like `cors`, `helmet`, `morgan`, and `multer`.
- Integrates smoothly with MongoDB, PostgreSQL, React/Next.js, and mobile backends.

**Example:**
```js
// Raw Node needs manual if (req.url === '/users' && req.method === 'GET') ...
// Express makes it one clean line:
app.get('/users', (req, res) => res.json(users));
```

**Hindi Summary:**
Hum Express.js isliye use karte hain kyunki pure Node mein har URL aur JSON body ko manually handle karna padta hai.
Express ye saara boilerplate hata deta hai aur routing, middleware, aur ready-made plugins ke saath API development bahut tez bana deta hai.
