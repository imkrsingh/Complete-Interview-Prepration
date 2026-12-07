# BM02. Queue vs Worker vs QueueEvents in BullMQ

**Interview Answer (Simple):**
BullMQ splits job processing into three clean classes:
- **`Queue` (Producer):** Used by your Express/API server to **add jobs** (`queue.add(...)`), pause/resume queues, or inspect job counts.
- **`Worker` (Consumer):** Runs in your background service (or separate container) to **pull and execute jobs** one by one (or concurrently).
- **`QueueEvents` (Observer):** Listens to global lifecycle events (`completed`, `failed`, `progress`) across all workers using Redis Streams—useful for updating WebSockets or dashboards.

**Key Points:**
- **Decoupled Scaling:** Your API server only needs `Queue` (lightweight), while `Worker` processes can scale independently on separate servers.
- **Connection Requirement:** `Worker` and `QueueEvents` use blocking Redis commands, so set `maxRetriesPerRequest: null` on their `ioredis` connection.
- **Sandboxed Processors:** For CPU-heavy tasks (PDF/image processing), pass a separate `.js` file path to `new Worker("pdf", "./processor.js")` so it runs in a child process without blocking the Event Loop.

**Example:**
```js
import { Worker, QueueEvents } from "bullmq";

const worker = new Worker("emails", async (job) => {
  await sendMail(job.data);
  return { sent: true };
}, { connection: { host: "127.0.0.1", port: 6379, maxRetriesPerRequest: null } });

const events = new QueueEvents("emails", { connection: { host: "127.0.0.1", port: 6379 } });
events.on("completed", ({ jobId }) => console.log(`Job ${jobId} done!`));
```

**Hindi Summary:**
`Queue` API server se jobs add karne ke liye hota hai, `Worker` background mein unhe execute karta hai, aur `QueueEvents` global events (`completed`, `failed`) sunne ke liye use hota hai. CPU-heavy jobs ke liye Sandboxed Processors use karte hain.
