# MS13. What is Event-Driven Architecture?

**Interview Answer (Simple):**
Event-Driven Architecture is a design where services communicate by announcing events whenever something important happens, such as "Order Placed" or "Payment Failed." The service announcing the event does not know or care which other services are listening. Any interested service can subscribe to that event and react on its own, keeping everything loosely coupled and easy to expand.

**Key Points:**
- **Broadcast once:** One service publishes an event, and many services can react to it simultaneously.
- **Easy to add features:** Add a new Loyalty Points service without editing the Order service code.
- **Non-blocking flow:** Events flow asynchronously through Kafka or RabbitMQ, so nothing waits.
- **Analogy:** Like uploading a YouTube video — the creator publishes it once (event), and all subscribers get notified without the creator texting everyone.

**Example:**
```text
Order Service publishes "OrderPlaced" -> Event Bus
   |--> Inventory Service (reduces stock)
   |--> Email Service     (sends receipt)
   |--> Loyalty Service   (adds reward points)
```

**Hindi Summary:**
Event-Driven Architecture mein ek service kuch hone par sirf ek event announce kar deti hai, jaise "OrderPlaced".
Jis service ko us event se kaam hai wo khud sun ke apna kaam kar leti hai — isse services ek doosre par dependent nahi rehti.
