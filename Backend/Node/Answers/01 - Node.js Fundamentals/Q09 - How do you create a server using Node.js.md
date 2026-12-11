# Q9. How do you create a server using Node.js?

**Interview Answer (Simple):**
You can create a web server directly using Node.js's built-in `http` module without installing any third-party package.
You call `http.createServer()` with a callback function that gets the incoming request (`req`) and sends back the response (`res`).
Then you call `server.listen(3000)` to start accepting traffic on port 3000.
In real-world projects, we usually put Express on top of this because it makes routing and middleware much easier.

**Key Points:**
- Import the built-in `http` module (`require('http')` or `import http from 'http'`).
- `req` holds incoming details (URL, HTTP method, headers); `res` sends data back to the client.
- Always call `res.end()` to finish the response, otherwise the request hangs.
- Express uses `http.createServer` internally under the hood.

**Example:**
```js
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from Node.js!');
});
server.listen(3000, () => console.log('Server running on port 3000'));
```

**Hindi Summary:**
Pure Node.js mein server banane ke liye built-in `http` module use karte hain.
`http.createServer((req, res) => ...)` se request handle karte hain, `res.end()` se reply bhejte hain, aur `server.listen(3000)` se server start karte hain.
