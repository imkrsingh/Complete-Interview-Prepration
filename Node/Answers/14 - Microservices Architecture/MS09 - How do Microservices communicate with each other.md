# MS9. How do Microservices communicate with each other?

**Interview Answer (Simple):**
Microservices mainly communicate directly over HTTP or gRPC when they need an instant answer, or through message brokers like RabbitMQ and Kafka when work can happen in the background. REST over HTTP is the easiest and most popular choice for normal APIs, while gRPC is used when very high speed is needed between internal services. Message brokers are chosen when services should stay independent and not wait on each other.

**Key Points:**
- **REST (HTTP + JSON):** Simple, human-readable, and easy to debug for standard request-response calls.
- **gRPC:** Uses HTTP/2 and compact binary messages; much faster than REST for heavy internal traffic.
- **Message Brokers (RabbitMQ / Kafka):** Best for background jobs, notifications, and sharing events.
- **Rule of thumb:** Use REST/gRPC when the user is waiting; use queues/events for background side effects.
- **Analogy:** Like choosing between calling someone on the phone (REST), using an instant walkie-talkie (gRPC), or leaving a note in their inbox (Queue).

**Example:**
```text
Need reply now?    -> REST (easy) or gRPC (super fast)
Can process later? -> RabbitMQ / Kafka (async messages)
```

**Hindi Summary:**
Microservices aapas mein turant reply ke liye REST ya gRPC se baat karti hain, aur background ya event-based kaam ke liye RabbitMQ ya Kafka use karti hain.
Simple APIs ke liye REST, fast internal calls ke liye gRPC, aur decoupled flows ke liye queues best rehti hain.
