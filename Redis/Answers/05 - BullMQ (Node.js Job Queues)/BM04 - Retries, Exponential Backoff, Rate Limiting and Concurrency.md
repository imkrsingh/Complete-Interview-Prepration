# BM04. Retries, Exponential Backoff, Rate Limiting and Concurrency

**Interview Answer (Simple):**
BullMQ handles flaky third-party APIs (like Stripe, Twilio, or SMTP) gracefully using **automatic retries** and **exponential backoff**—so instead of hammering a down API every millisecond, it waits 1s, 2s, 4s, 8s before retrying. On the Worker side, **Concurrency** controls how many jobs one Worker runs in parallel (`concurrency: 10`), while **Rate Limiting** (`limiter`) caps total jobs processed across *all* workers per second/minute to respect external API limits.

**Key Points:**
- **Attempts & Backoff:** Set `attempts: 5` and `backoff: { type: "exponential", delay: 1000 }` on `queue.add()` or `defaultJobOptions`.
- **`UnrecoverableError`:** Throw `new UnrecoverableError("Invalid email")` inside a worker to skip remaining retries for permanent validation errors.
- **Concurrency:** `concurrency: 10` lets one Node.js worker process 10 async I/O jobs simultaneously.
- **Global Rate Limiter:** `limiter: { max: 100, duration: 1000 }` ensures all workers combined never exceed 100 jobs/sec.

**Example:**
```js
await emailQueue.add("sendOtp", { to: "a@b.com" }, {
  attempts: 4,
  backoff: { type: "exponential", delay: 2000 } // 2s, 4s, 8s
});

new Worker("emails", processJob, {
  connection,
  concurrency: 10,
  limiter: { max: 50, duration: 1000 } // max 50 emails/sec globally
});
```

**Hindi Summary:**
External APIs fail hone par BullMQ `attempts` aur `exponential backoff` (2s, 4s, 8s) se safely retry karta hai. `concurrency` ek worker mein parallel jobs control karta hai, jabki `limiter` poore cluster ki rate limit control karta hai.
