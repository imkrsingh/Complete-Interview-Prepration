# E5. How does middleware execution order work?

**Interview Answer (Simple):**
Express runs middleware strictly from top to bottom in the exact order you register it in your code.
Each middleware runs, does its job, and calls `next()` to hand control to the next matching middleware or route.
If a middleware sends a response without calling `next()`, the chain stops right there.
That is why parsers like `express.json()` must come first, then routes, then the 404 handler, and the error handler at the very end.

**Key Points:**
- Registration order in code equals execution order at runtime.
- Body parsers (`express.json()`) must come before routes that read `req.body`.
- Calling `next(err)` skips remaining normal middleware and jumps to the error handler.
- Place the 404 handler after all routes, and the error handler last.

**Example:**
```js
app.use(express.json());           // 1. Parse body first
app.use('/api/users', userRouter); // 2. Match routes
app.use((req, res) => res.status(404).json({ message: 'Not Found' })); // 3. 404
app.use(errorHandler);             // 4. Error handler last
```

**Hindi Summary:**
Express mein middleware bilkul usi order mein chalta hai jis order mein aapne code mein likha hai — upar se neeche.
Har middleware `next()` call karke agle step ko control deta hai, ya response bhej kar chain rok deta hai.
Sahi order yeh hai: pehle body parser aur auth, phir routes, phir 404 handler, aur sabse last mein error handler.
