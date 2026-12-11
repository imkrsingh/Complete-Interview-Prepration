# MS8. What is Service-to-Service Communication?

**Interview Answer (Simple):**
Service-to-service communication is how microservices talk to each other to complete a user request. There are two main styles: synchronous, where Service A calls Service B and waits for an immediate answer, and asynchronous, where Service A drops a message in a queue and moves on. You use synchronous when you need data right away, and asynchronous for background tasks like sending emails.

**Key Points:**
- **Synchronous (wait for reply):** Uses REST or gRPC; simple, but if Service B is slow, Service A gets stuck waiting.
- **Asynchronous (fire and move on):** Uses a message broker; keeps services loosely coupled and absorbs traffic spikes.
- **Protect sync calls:** Always add timeouts, retries, and circuit breakers so one slow service doesn't crash others.
- **Analogy:** Synchronous is a phone call (you wait on the line for a reply); asynchronous is sending a WhatsApp message and continuing your work.

**Example:**
```text
Sync:  Orders --HTTP--> Users ("Give me user address now") -> waits
Async: Orders --Queue-> Email ("Send confirmation later")   -> moves on
```

**Hindi Summary:**
Jab ek microservice doosri microservice se baat karti hai to use service-to-service communication kehte hain.
Turant jawab chahiye to synchronous (phone call jaisa REST/gRPC), aur kaam baad mein ho sakta hai to asynchronous (message queue) use karte hain.
