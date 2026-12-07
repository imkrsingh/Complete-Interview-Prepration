# T10. How do you implement logging in Node.js?

**Interview Answer (Simple):**
In production, I avoid `console.log` because it lacks log levels and is hard to search across servers. Instead, I use a structured logger like Pino or Winston that writes logs in JSON format with levels like `info`, `warn`, and `error`. I attach a unique `requestId` to every HTTP request so I can trace one request end-to-end easily, and I redact sensitive fields like passwords and tokens. Logs go to `stdout` so tools like CloudWatch, Datadog, or ELK can collect and search them.

**Key Points:**
- Use **Pino** (fastest for high traffic) or **Winston** instead of plain `console.log`.
- Log structured JSON with levels (`error`, `warn`, `info`, `debug`) and timestamps.
- Attach a unique `requestId` (`x-request-id`) to every request to trace errors quickly.
- Never log passwords, JWTs, or card numbers — use `redact` to hide sensitive fields.
- Write logs to `stdout`/`stderr` in Docker/cloud so log collectors gather them automatically.

**Example:**
```js
const pino = require('pino');
const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  redact: ['req.headers.authorization', 'password', 'token'],
});
logger.info({ userId: 42, orderId: 99 }, 'Order created');
```

**Hindi Summary:**
Production mein `console.log` ki jagah Pino ya Winston se JSON format mein structured logging karte hain.
Har request par ek unique `requestId` lagate hain aur log levels (`info`, `warn`, `error`) use karte hain taaki logs search karna aasaan ho.
Passwords ya tokens ko `redact` karke hide rakhte hain aur logs `stdout` par bhejte hain.
