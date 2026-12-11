# AM01. Difference between SQS and SNS (Queues vs Pub-Sub)

**Interview Answer (Simple):**
**SQS (Simple Queue Service)** is a **pull-based message queue** where a producer sends a job (like "send welcome email" or "generate invoice") and one worker polls and processes it—if the worker crashes, the message stays in the queue for retry. **SNS (Simple Notification Service)** is a **push-based Pub/Sub** service that broadcasts one event to multiple subscribers at the same time (e.g., Lambda, SQS queues, Email, SMS). In production, teams often combine them in the **SNS -> SQS Fan-Out** pattern.

**Key Points:**
- **SQS Standard vs FIFO:** Standard gives unlimited throughput with at-least-once delivery; FIFO guarantees exact order and deduplication (up to 300/3000 TPS).
- **Visibility Timeout:** Hides an SQS message from other workers while one worker is processing it.
- **SNS:** Push-based; if a subscriber is down without an SQS buffer, messages can be lost.
- **Fan-Out Pattern:** `Order Service -> SNS Topic -> [SQS Email, SQS Inventory, SQS Analytics]`.

**Example:**
```text
Order Placed -> SNS Topic
                  ├──> SQS (Email Worker)
                  ├──> SQS (Invoice PDF Worker)
                  └──> SQS (Analytics Worker)
```

**Hindi Summary:**
SQS ek message queue hai (pull-based) jahan ek job ek worker pick karta hai—background jobs aur decoupling ke liye best. SNS ek Pub/Sub service hai (push-based) jo ek event ko ek saath multiple jagah broadcast karti hai. Dono ko mila kar Fan-Out pattern banta hai.
