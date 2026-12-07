# SD06. Message Queues, Event-Driven Architecture, Idempotency and Saga Pattern

**Interview Answer (Simple):**
**Message Queues** (BullMQ, RabbitMQ, SQS) and **Event Streams** (Kafka) decouple slow work from HTTP APIs, absorb traffic spikes, and let microservices communicate asynchronously. Because networks can retry deliveries (**at-least-once delivery**), consumers must be **Idempotent**—using a unique `idempotencyKey` so processing the same message twice doesn't charge a card twice. For distributed transactions across microservices (Order -> Payment -> Inventory), we use the **Saga Pattern** (a sequence of local transactions with **compensating actions** to roll back if a step fails) instead of slow 2-Phase Commit (2PC).

**Key Points:**
- **Outbox Pattern:** Write the DB update + event row in one local ACID transaction, then a worker publishes the event to Kafka/SQS—preventing "DB saved, event lost" bugs.
- **Saga Types:** **Choreography** (services emit/listen to events) vs **Orchestration** (one central orchestrator coordinates steps).
- **DLQ (Dead Letter Queue):** Captures poison messages after max retries for inspection.

**Example:**
```text
Saga Rollback (Orchestration):
1. Reserve Inventory (OK) -> 2. Charge Card (FAIL!) -> 3. Compensate: Release Inventory
```

**Hindi Summary:**
Queues/Kafka microservices ko decouple aur traffic spikes absorb karte hain. Duplicate retries se bachne ke liye **Idempotency** zaroori hai, aur microservices mein distributed rollback ke liye **Saga Pattern** (compensating actions) use karte hain.
