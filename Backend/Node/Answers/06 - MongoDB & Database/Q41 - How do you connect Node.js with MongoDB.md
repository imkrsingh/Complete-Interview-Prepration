# Q41. How do you connect Node.js with MongoDB?

**Interview Answer (Simple):**
We normally use the Mongoose library to connect Node.js with MongoDB. We store our database link safely in a `.env` file and pass `process.env.MONGO_URI` into `mongoose.connect()`. We write this inside an `async` function with a `try/catch` block so we can catch any connection error early. Once connected at startup, Mongoose manages and reuses that connection across the whole app.

**Key Points:**
- Install Mongoose with `npm install mongoose`.
- Keep the connection string in `.env` (`MONGO_URI`), never hardcoded in code.
- Use `async/await` with `try/catch` and exit (`process.exit(1)`) if it fails.
- Connect once at app startup; Mongoose handles connection pooling automatically.

**Example:**
```js
async function connectDB() {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log('MongoDB connected');
  } catch (err) {
    console.error('DB error:', err.message);
    process.exit(1);
  }
}
```

**Hindi Summary:**
Node.js ko MongoDB se connect karne ke liye hum `mongoose.connect(process.env.MONGO_URI)` use karte hain aur error pakadne ke liye ise `try/catch` mein likhte hain.
Connection string hamesha `.env` mein rakhte hain aur server start hote hi ek baar connect karte hain.
