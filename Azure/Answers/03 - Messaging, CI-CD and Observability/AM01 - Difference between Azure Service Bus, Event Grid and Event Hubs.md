# AM01. Difference between Azure Service Bus, Event Grid and Event Hubs

**Interview Answer (Simple):**
Azure has three main messaging services for different jobs:
- **Azure Service Bus** is an enterprise message broker (**Queues** and **Topics/Subscriptions**) used for reliable business commands like order processing, payments, and FIFO workflows.
- **Azure Event Grid** is a lightweight serverless **event router** for reactive events (like "Blob uploaded" or "User created") that pushes notifications to Functions or webhooks.
- **Azure Event Hubs** is a **high-throughput big-data streaming** platform (similar to Apache Kafka) for millions of telemetry/log events per second.

**Key Points:**
- **Service Bus:** Guaranteed delivery, FIFO sessions, transactions, scheduled messages, and Dead Letter Queues.
- **Event Grid:** Push-based pub/sub for discrete state-change events; low latency, event filtering.
- **Event Hubs:** Append-only partitioned event stream (Kafka-compatible); consumers read with offsets and replay past events.

**Example:**
```text
Payment / Order Job     -> Azure Service Bus (Queue / Topic)
Blob Uploaded Trigger   -> Azure Event Grid -> Azure Function
IoT / Clickstream Logs  -> Azure Event Hubs (Kafka-compatible)
```

**Hindi Summary:**
Service Bus reliable business queues/topics (orders, payments) ke liye hai. Event Grid reactive event routing (file upload, DB event) ke liye hai. Event Hubs Kafka jaisa high-volume streaming platform hai logs aur telemetry ke liye.
