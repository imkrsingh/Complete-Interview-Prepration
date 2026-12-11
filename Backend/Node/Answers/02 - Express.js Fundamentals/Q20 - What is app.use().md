# Q20. What is app.use()?

**Interview Answer (Simple):**
`app.use()` is the Express method used to attach middleware or route groups to your application.
Unlike `app.get()`, which only runs for `GET` requests on an exact path, `app.use()` runs for every HTTP method and matches any URL starting with that prefix.
If you call `app.use()` without a path, it runs on every single request that reaches your server.

**Key Points:**
- Runs for all HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) and matches URLs by prefix.
- Commonly used for global middleware like `app.use(express.json())` and `app.use(cors())`.
- Also mounts modular routers, such as `app.use('/api/users', userRouter)`.
- Order matters: register global middleware at the top and error/404 handlers at the bottom.

**Example:**
```js
app.use(express.json());              // runs on every request
app.use('/api/users', userRouter);    // runs for /api/users and /api/users/*
```

**Hindi Summary:**
`app.use()` app mein middleware ya router group lagane ke kaam aata hai.
Ye har HTTP method par chalta hai aur path ko prefix ki tarah match karta hai—jaise `app.use('/api', ...)` `/api` se shuru hone wale saare routes par chalega.
