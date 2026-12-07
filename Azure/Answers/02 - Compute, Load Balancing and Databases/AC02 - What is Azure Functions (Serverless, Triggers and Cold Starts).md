# AC02. What is Azure Functions (Serverless, Triggers and Cold Starts)

**Interview Answer (Simple):**
**Azure Functions** is Azure's serverless compute service (similar to AWS Lambda) where you write small event-driven functions in Node.js/TypeScript and pay only when they execute. It has built-in **Triggers** (HTTP, Timer/Cron, Blob Storage upload, Service Bus queue) and **Bindings** that connect to databases or queues with minimal boilerplate. Like all serverless platforms, the Consumption plan can experience **Cold Starts** after idle periods—which you can eliminate using the **Flex Consumption** or **Premium (EP)** plan.

**Key Points:**
- **Hosting Plans:** **Consumption** (pay-per-use, 5–10 min timeout, cold starts), **Flex Consumption** (fast scaling + VNet support), **Premium** (always-warm instances, VNet, longer runs).
- **Triggers & Bindings:** Declarative input/output bindings reduce SDK boilerplate (e.g., Service Bus trigger -> write to Cosmos DB).
- **Durable Functions:** Built-in extension for stateful workflows (fan-out/fan-in, human approval, chaining).
- **Best Practice:** Initialize DB/SDK clients outside the function handler so warm invocations reuse connections.

**Example:**
```js
import { app } from "@azure/functions";

app.http("healthCheck", {
  methods: ["GET"],
  authLevel: "anonymous",
  handler: async () => ({ status: 200, jsonBody: { ok: true } })
});
```

**Hindi Summary:**
Azure Functions serverless compute hai jo HTTP, Timer, Blob ya Service Bus triggers par chalta hai. Consumption plan mein idle hone par Cold Start ho sakta hai, jise Premium ya Flex Consumption plan se avoid karte hain.
