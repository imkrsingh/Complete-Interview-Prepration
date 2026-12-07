# BM05. FlowProducer (Parent-Child Jobs) and Repeatable Cron Jobs

**Interview Answer (Simple):**
Sometimes background jobs have dependencies—for example, you must resize 3 images and generate thumbnails *before* sending the final "Album Ready" notification. BullMQ's **`FlowProducer`** lets you define a **Parent-Child job tree**: all child jobs run first (in parallel across workers), and the parent job only starts once every child succeeds. For recurring tasks (like daily billing or cleanup), BullMQ **Job Schedulers** (`upsertJobScheduler` / `repeat`) run cron jobs reliably—guaranteeing only **one** worker runs each tick, unlike `node-cron` across multiple servers.

**Key Points:**
- **`FlowProducer`:** Supports multi-level parent-child DAG workflows across different queues; parent can read all children's return values via `job.getChildrenValues()`.
- **Distributed Cron (`upsertJobScheduler`):** If you run 5 Node.js servers with `node-cron`, your cron runs 5 times; with BullMQ, Redis ensures it runs **exactly once**.
- **Delayed Jobs:** Pass `{ delay: 60000 }` to run a one-off job 1 minute later (e.g., abandoned cart reminder).

**Example:**
```js
import { FlowProducer } from "bullmq";

const flow = new FlowProducer({ connection });
await flow.add({
  name: "sendSummary",
  queueName: "notifications",
  children: [
    { name: "generatePdf", queueName: "reports", data: { id: 1 } },
    { name: "fetchMetrics", queueName: "analytics", data: { id: 1 } }
  ]
});
```

**Hindi Summary:**
`FlowProducer` parent-child workflows ke liye hota hai—pehle saare child jobs complete hote hain, phir parent chalta hai. Multiple servers par `node-cron` duplicate chalta hai, jabki BullMQ Cron Scheduler har scheduled job ko sirf ek baar run karta hai.
