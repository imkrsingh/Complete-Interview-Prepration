# MS11. What is RabbitMQ?

**Interview Answer (Simple):**
RabbitMQ is a popular message broker that delivers messages reliably from one microservice to another. A producer sends a message to an Exchange, which uses simple routing rules to place it into the right Queue for a consumer. Once the consumer finishes the task and sends an acknowledgment, RabbitMQ deletes the message. It is ideal for background jobs, task queues, and smart routing.

**Key Points:**
- **Exchange & Queue:** Exchange works like a mail sorter; Queue holds messages until a worker grabs them.
- **Smart routing:** Can send to one queue (Direct), broadcast to all (Fanout), or filter by pattern (Topic).
- **Deletes after done:** Messages are removed once the consumer confirms (acks) completion.
- **Best for:** Background tasks like sending emails, generating PDFs, or resizing images.
- **Analogy:** Like a post office — you drop a letter at the counter (Exchange), and it routes it into the right neighborhood mailbox (Queue).

**Example:**
```text
Producer -> Exchange (routes by rule) -> [ Email Queue ] -> Email Worker (acks & deletes)
```

**Hindi Summary:**
RabbitMQ ek smart message broker hai jo messages ko rules ke hisab se sahi queue tak pahunchata hai.
Ismein Exchange post office ki tarah kaam karta hai aur kaam complete hone (ack) par message queue se delete ho jata hai — background jobs ke liye best hai.
