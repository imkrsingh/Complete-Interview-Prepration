# Q24. What is the app.listen() function?

**Interview Answer (Simple):**
`app.listen()` is the function that starts your Express web server and makes it listen for incoming requests on a specific port like `3000`.
Behind the scenes, it creates a Node.js `http` server with your Express app attached and binds it to that port.
You can also pass a callback function that runs once the server is ready, usually to log that the server is running.

**Key Points:**
- Accepts `(port, [host], [callback])`, commonly using `process.env.PORT || 3000` in real apps.
- Internally calls `http.createServer(app).listen(...)`.
- Returns the Node `http.Server` instance, which is useful for graceful shutdown (`server.close()`) or WebSockets.
- Throws an `EADDRINUSE` error if another program is already using that port.

**Example:**
```js
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

**Hindi Summary:**
`app.listen()` Express server ko ek port (jaise 3000) par start karta hai taaki wo user requests sun sake.
Andar se ye Node ka `http.createServer(app).listen()` hi chalata hai aur ek server object return karta hai jise graceful shutdown ke liye use kar sakte hain.
