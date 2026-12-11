# AC03. What is AWS Lambda and Serverless Architecture (Cold Starts)

**Interview Answer (Simple):**
AWS Lambda is a serverless compute service where you upload your Node.js function and AWS runs it automatically in response to events—without managing any servers. You pay only for the exact milliseconds your code runs, and it scales automatically from 0 to thousands of concurrent requests. A **Cold Start** happens when AWS spins up a new execution environment for an idle function, adding ~100ms–1s of startup latency (higher if the Lambda is inside a VPC or has a huge bundle).

**Key Points:**
- **Limits:** Max **15 minutes** execution timeout, up to 10 GB RAM (more RAM = more CPU).
- **Event Triggers:** API Gateway, S3 uploads, SQS messages, EventBridge cron schedules.
- **Reducing Cold Starts:** Keep bundle small (esbuild/tree-shaking), use Provisioned Concurrency for critical APIs, and reuse DB connections outside the handler.
- **When NOT to use:** Long-running WebSockets, heavy 30-min jobs, or steady 24/7 high traffic (EC2/ECS is cheaper).

**Example:**
```js
// Reuse client outside handler across warm invocations
const s3 = new S3Client({});

export const handler = async (event) => {
  return { statusCode: 200, body: JSON.stringify({ ok: true }) };
};
```

**Hindi Summary:**
Lambda serverless hai—bina server manage kiye code run hota hai aur sirf execution time ka bill aata hai. Cold Start tab hota hai jab idle Lambda pehli baar start hota hai; ise kam karne ke liye bundle chhota rakhte hain aur DB connections handler ke bahar reuse karte hain.
