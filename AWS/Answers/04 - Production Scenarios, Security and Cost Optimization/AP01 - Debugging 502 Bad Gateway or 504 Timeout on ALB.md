# AP01. Debugging 502 Bad Gateway or 504 Timeout on ALB

**Interview Answer (Simple):**
A **502 Bad Gateway** on an ALB means the load balancer reached your Node.js target, but got an invalid or closed response—most commonly because Node.js crashed, returned malformed headers, or closed an idle keep-alive socket right as ALB sent a request. A **504 Gateway Timeout** means the ALB connected, but your Node.js app took longer than the ALB's **idle timeout** (default 60 seconds) to reply—usually due to a slow DB query, a blocked Event Loop, or a Security Group blocking the target port.

**Key Points:**
- **502 Fix for Node.js:** Set `server.keepAliveTimeout` (e.g., `65000` ms) **higher** than ALB's idle timeout (`60000` ms), and `server.headersTimeout = 66000`.
- **502 Other Causes:** App crashed (`OOM` or uncaught exception) or Target Group health check failing.
- **504 Causes:** Slow SQL/Mongo query, slow third-party API without timeout, or Security Group not allowing ALB SG on app port.
- **Where to Check:** ALB Access Logs (`target_status_code` vs `elb_status_code`) + CloudWatch Target Group `UnHealthyHostCount`.

**Example:**
```js
const server = app.listen(3000);
// Prevent 502 race condition with AWS ALB (default 60s idle timeout)
server.keepAliveTimeout = 65000;
server.headersTimeout = 66000;
```

**Hindi Summary:**
ALB par 502 tab aata hai jab Node.js crash ho jaye ya keep-alive socket ALB se pehle close kar de (isliye `keepAliveTimeout` 65s rakhte hain). 504 tab aata hai jab backend 60s ke andar response na de (slow DB query ya Security Group block).
