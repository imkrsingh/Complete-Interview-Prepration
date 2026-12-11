# MS10. What is Message Queue?

**Interview Answer (Simple):**
A Message Queue is a temporary waiting line that holds messages sent by one service until another service is ready to process them. The sender (producer) puts a job into the queue and immediately moves on without waiting. The receiver (consumer) picks up jobs one by one at its own speed, which protects your system from crashing during sudden traffic spikes.

**Key Points:**
- **Producer & Consumer:** Producer adds tasks to the queue; Consumer reads and processes them.
- **Safe buffering:** Even if the Consumer goes down for a few minutes, messages stay safe in the queue.
- **Ack & Dead Letter Queue (DLQ):** Done jobs get deleted after ack; repeatedly failed jobs move to a DLQ for inspection.
- **Analogy:** Like a café order counter — the cashier puts order slips on the board and helps the next customer while the barista makes drinks at a steady pace.

**Example:**
```text
Order Service (Producer) -> [ Message Queue ] -> Email Service (Consumer)
(adds "Send Receipt" job)   (stores safely)      (sends email & acks)
```

**Hindi Summary:**
Message Queue ek waiting line ya buffer hoti hai jo do services ke beech messages hold karti hai.
Sender kaam daal ke free ho jata hai aur receiver apni speed se messages process karta hai — isse heavy traffic mein system crash nahi hota.
