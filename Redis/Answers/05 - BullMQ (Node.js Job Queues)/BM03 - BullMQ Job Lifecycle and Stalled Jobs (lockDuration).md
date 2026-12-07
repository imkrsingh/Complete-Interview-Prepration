# BM03. BullMQ Job Lifecycle and Stalled Jobs (lockDuration)

**Interview Answer (Simple):**
When you add a job to BullMQ, it enters `waiting` (or `delayed` if scheduled for later), moves to `active` when a Worker picks it up, and finishes in `completed` or `failed`. While a job is `active`, the Worker holds a **lock** in Redis for `lockDuration` (default **30 seconds**) and automatically renews it periodically. If a Worker crashes (`OOM`) or blocks the Node.js Event Loop so long that it misses renewing the lock, BullMQ marks the job as **stalled** and re-queues it for another Worker (up to `maxStalledCount`).

**Key Points:**
- **Job States:** `waiting` -> `active` -> `completed` / `failed` (plus `delayed` and `prioritized`).
- **Stalled Jobs:** Happen when a worker process dies mid-job or synchronous CPU work freezes the Event Loop beyond `lockDuration` (30s).
- **Preventing Stalls:** Keep jobs async/non-blocking, use **Sandboxed Processors** for CPU work, or increase `lockDuration` for legitimately long tasks.
- **Memory Cleanup (`removeOnComplete` / `removeOnFail`):** Always configure `{ removeOnComplete: 1000, removeOnFail: 5000 }` so finished jobs don't fill up Redis RAM forever.

**Example:**
```js
await myQueue.add("videoEncode", { fileId: 99 }, {
  removeOnComplete: { count: 500 }, // keep last 500
  removeOnFail: { age: 7 * 24 * 3600 } // keep failed for 7 days
});
```

**Hindi Summary:**
Job `waiting -> active -> completed/failed` states se guzarta hai. Active job par worker 30s ka lock rakhta hai; agar worker crash ho ya Event Loop block ho jaye, toh job **stalled** ho kar doosre worker ko mil jaata hai. Redis RAM bachane ke liye `removeOnComplete` zaroor lagayein.
