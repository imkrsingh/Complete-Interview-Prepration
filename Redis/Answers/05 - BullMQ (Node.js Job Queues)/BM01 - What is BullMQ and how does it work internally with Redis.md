# BM01. What is BullMQ and how does it work internally with Redis

**Interview Answer (Simple):**
**BullMQ** is the modern TypeScript/Node.js message queue and background job processing library built on top of **Redis**. Unlike simple in-memory arrays or `setTimeout`, BullMQ persists jobs in Redis so they survive server restarts and can be processed across multiple worker servers. Internally, BullMQ uses **Redis Lists, Hashes, Sorted Sets, and Streams**, along with **atomic Lua scripts** so two workers never accidentally pick up the exact same job.

**Key Points:**
- **TypeScript-first rewrite of Bull:** Faster, cleaner API, uses Redis Streams for events instead of heavy Pub/Sub polling.
- **Redis Data Structures Used:**
  - **Hash:** Stores job payload (`data`), `opts`, progress, and return value.
  - **List:** Stores `wait` and `active` job IDs (FIFO).
  - **Sorted Set (ZSET):** Stores `delayed`, `prioritized`, `completed`, and `failed` jobs sorted by timestamp or priority.
- **Atomic Lua Scripts:** Moving a job from `wait` to `active` happens atomically inside Redis—preventing race conditions.
- **Redis Rule:** Always set `maxmemory-policy noeviction` on the Redis instance used by BullMQ so Redis never evicts active/pending jobs!

**Example:**
```js
import { Queue } from "bullmq";

const emailQueue = new Queue("emails", {
  connection: { host: "127.0.0.1", port: 6379 }
});

await emailQueue.add("sendWelcome", { userId: 42, email: "a@b.com" });
```

**Hindi Summary:**
BullMQ Node.js ki sabse popular Redis-based background job queue library hai. Yeh Redis ke Lists, Hashes, Sorted Sets aur atomic Lua scripts use karti hai taaki jobs crash ke baad bhi safe rahein aur do workers same job na uthayein.
