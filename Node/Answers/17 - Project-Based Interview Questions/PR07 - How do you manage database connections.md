# PR7. How do you manage database connections?

**Interview Answer (Simple):**
In my project, we connect to MongoDB only once when the server starts, never inside API requests.
We keep the connection setup in a `config/db.js` file and tune Mongoose's connection pool with settings like `maxPoolSize`.
Our `server.js` waits for the database connection to succeed before calling `app.listen()`, so traffic never hits an unready server.
When the app receives a `SIGTERM` or `SIGINT` signal, we close the HTTP server and MongoDB connection gracefully.

**Key Points:**
- **Connect Once:** Reuse Mongoose's built-in connection pool across all requests.
- **Fail Fast:** Exit the process if the initial DB connection fails on startup.
- **Pool Sizing:** Keep `maxPoolSize × workerCount` safely under the database limit.
- **Health Check:** Report `mongoose.connection.readyState === 1` on the `/health` endpoint.

**Example:**
```js
await mongoose.connect(process.env.MONGO_URI, { maxPoolSize: 20, serverSelectionTimeoutMS: 5000 });
server = app.listen(PORT);
process.on('SIGTERM', () => server.close(async () => {
  await mongoose.connection.close(); process.exit(0);
}));
```

**Hindi Summary:**
Database connection sirf ek baar app start hote waqt banate hain aur Mongoose ka connection pool reuse karte hain.
DB connect hone ke baad hi server port par listen karta hai, aur fail hone par app turant exit ho jata hai.
Shutdown signal (`SIGTERM`) aane par pehle server aur phir DB connection ko cleanly close karte hain.
