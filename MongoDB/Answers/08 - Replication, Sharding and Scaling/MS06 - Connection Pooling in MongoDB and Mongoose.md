# MS6. Connection Pooling in MongoDB and Mongoose

**Interview Answer (Simple):**
Opening a new TCP and TLS connection to MongoDB for every HTTP request is slow and can overwhelm the database. A connection pool keeps a reusable cache of open database connections in your Node.js app, so queries grab an idle connection, run, and return it to the pool. In Mongoose, you should connect once when the app starts and tune `maxPoolSize` and `minPoolSize` to match your traffic and server limits.

**Key Points:**
- Never call `mongoose.connect()` inside route handlers; reuse one global connection pool per process.
- Default `maxPoolSize` in the Node driver/Mongoose is 100 connections per pool.
- In serverless functions (like AWS Lambda), use a small `maxPoolSize` (e.g., 5–10) and cache the connection across invocations.
- `serverSelectionTimeoutMS` controls how long the driver waits to find an available node before failing.

**Example:**
```js
await mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 20,
  minPoolSize: 5,
  serverSelectionTimeoutMS: 5000,
});
```

**Hindi Summary:**
Har request par naya DB connection kholna slow hota hai, isliye connection pool pehle se khule connections ko reuse karta hai. Mongoose me app start hote waqt sirf ek baar `mongoose.connect()` call karte hain aur traffic ke hisaab se `maxPoolSize` aur `minPoolSize` set karte hain.
