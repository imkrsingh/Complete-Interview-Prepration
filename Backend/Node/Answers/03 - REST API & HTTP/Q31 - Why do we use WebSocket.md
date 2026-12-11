# Q31. Why do we use WebSocket?

**Interview Answer (Simple):**
We use WebSocket when we need instant, real-time updates where normal HTTP becomes slow or wasteful. With regular HTTP, the server cannot send updates on its own, so the frontend has to keep asking every few seconds—which is called polling and wastes bandwidth. WebSocket solves this by keeping one open connection so messages arrive instantly in both directions. It is great for chat, live scores, notifications, and live collaboration.

**Key Points:**
- **No wasteful polling:** Avoids sending hundreds of empty "any new updates?" HTTP requests.
- **Instant two-way updates:** Server pushes data the moment an event happens, and client can reply right away.
- **Saves bandwidth:** Tiny message frames replace repeating large HTTP headers and new connections.
- **When NOT to use:** Stick to REST HTTP for normal CRUD APIs, or use Server-Sent Events (SSE) for one-way feeds.

**Example:**
| Approach | Direction | Best for |
|---|---|---|
| HTTP Polling | Client asks repeatedly | Simple, rare updates |
| SSE (Server-Sent Events) | Server -> Client only | Live feeds, notifications |
| WebSocket | Two-way real-time | Chat, games, live collaboration |

**Hindi Summary:**
Normal HTTP mein server khud data nahi bhej sakta, isliye baar-baar polling karni padti hai jo slow aur wasteful hoti hai.
WebSocket ek hi open connection par turant two-way updates deta hai aur bandwidth bachata hai.
Chat, live scores aur multiplayer games ke liye best hai; simple CRUD ke liye normal REST API hi kaafi hai.
