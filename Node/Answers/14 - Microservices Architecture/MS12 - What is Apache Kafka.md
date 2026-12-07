# MS12. What is Apache Kafka?

**Interview Answer (Simple):**
Apache Kafka is a high-speed distributed platform built for handling huge streams of events in real time. Unlike a basic queue that deletes a message after one service reads it, Kafka keeps events saved in a log inside Topics for days or weeks. Multiple services can read the same events independently at their own pace using a bookmark called an offset.

**Key Points:**
- **Topics & Partitions:** Events are grouped into Topics and split into Partitions for high parallel speed.
- **Events stay saved:** Consumers can replay older events anytime until the retention period expires.
- **Offset tracking:** Each consumer group keeps its own reading bookmark (offset) in the stream.
- **Kafka vs RabbitMQ:** Use RabbitMQ for task queues; use Kafka for huge real-time event streams and analytics.
- **Analogy:** Like a shared WhatsApp group chat — messages stay saved in history, and each person reads up to their own bookmark.

**Example:**
```text
Order Service -> [Kafka Topic: orders] (kept 7 days)
                    |--> Email Service     (reads at offset 105)
                    |--> Analytics Service (reads at offset 80)
```

**Hindi Summary:**
Apache Kafka ek super-fast event streaming platform hai jo bade data aur real-time events ke liye use hota hai.
Ismein messages padhne ke baad delete nahi hote balki log mein save rehte hain, aur har service apne bookmark (offset) se apni speed par padh sakti hai.
