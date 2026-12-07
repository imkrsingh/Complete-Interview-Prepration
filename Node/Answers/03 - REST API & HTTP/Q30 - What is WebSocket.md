# Q30. What is WebSocket?

**Interview Answer (Simple):**
WebSocket is a protocol that keeps one open, two-way connection between the client and the server. In normal HTTP, the client always has to ask first before the server can reply. With WebSocket, after one quick starting handshake, both sides can send messages to each other anytime in real time. That makes it ideal for chat apps, live notifications, and real-time dashboards.

**Key Points:**
- **Two-way (full-duplex):** Both client and server can push messages at any time.
- **Persistent connection:** Starts with an HTTP upgrade (`101 Switching Protocols`), then stays open over TCP.
- **Low overhead:** No need to resend heavy HTTP headers with every small message.
- **Common libraries:** In Node.js, we use the lightweight `ws` package or `Socket.IO` (adds rooms and auto-reconnect).

**Example:**
```js
const { WebSocketServer } = require('ws');
const wss = new WebSocketServer({ port: 8080 });
wss.on('connection', (ws) => {
  ws.send('Connected!');
  ws.on('message', (msg) => ws.send(`Echo: ${msg}`));
});
```

**Hindi Summary:**
WebSocket ek persistent two-way connection hota hai jisme client aur server bina baar-baar request bheje kabhi bhi baat kar sakte hain.
Shuru mein ek chhota HTTP handshake hota hai (`101 Switching Protocols`), phir wahi connection khula rehta hai.
Chat apps, live notifications aur real-time dashboards mein Node ke saath `ws` ya `Socket.IO` use hota hai.
