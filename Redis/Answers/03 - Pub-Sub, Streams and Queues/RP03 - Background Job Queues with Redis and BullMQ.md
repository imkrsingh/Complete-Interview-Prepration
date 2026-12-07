# RP3. Background Job Queues with Redis and BullMQ

**Interview Answer (Simple):**
In Node.js, we use BullMQ backed by Redis to offload slow tasks—like sending emails, generating PDFs, or processing videos—out of the HTTP request cycle. BullMQ stores jobs in Redis lists/hashes/sorted sets and gives us retries with exponential backoff, delayed jobs, rate limiting, and concurrency control out of the box.

**Key Points:**
- **Fast API responses:** HTTP route enqueues a job in ~1ms and returns `202 Accepted` immediately.
- **Built-in reliability:** Supports automatic retries, backoff delays, and dead-letter/failed job inspection.
- **Scheduled & Delayed jobs:** Easily run jobs later (`delay`) or on a cron schedule (`repeat`).
- **Separate Workers:** Workers can run in separate processes or containers to scale independently.

**Example:**
```js
const { Queue, Worker } = require('bullmq');
const connection = { host: '127.0.0.1', port: 6379 };

const emailQueue = new Queue('emails', { connection });
await emailQueue.add('welcome', { to: 'user@example.com' }, { attempts: 3 });

new Worker('emails', async (job) => sendEmail(job.data.to), { connection });
```

**Hindi Summary:**
Email bhejne ya PDF banane jaise heavy kaam HTTP request ke bahar karne ke liye Node.js me BullMQ + Redis use karte hain.
BullMQ hume retries, delayed jobs, cron scheduling aur alag worker processes me scale karne ki facility deta hai.
