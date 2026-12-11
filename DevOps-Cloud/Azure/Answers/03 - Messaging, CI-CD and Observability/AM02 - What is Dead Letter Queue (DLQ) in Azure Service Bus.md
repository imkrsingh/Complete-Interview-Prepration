# AM02. What is Dead Letter Queue (DLQ) in Azure Service Bus

**Interview Answer (Simple):**
In Azure Service Bus, every Queue and Topic Subscription automatically comes with a built-in **Dead Letter Queue (DLQ)** (`<queue>/$deadletterqueue`). When a message fails processing repeatedly—exceeding `MaxDeliveryCount` (default 10)—or expires via TTL, Service Bus automatically moves it to the DLQ instead of deleting it or blocking healthy messages. Engineers can then inspect the `DeadLetterReason`, fix the bug, and replay the message.

**Key Points:**
- **Built-in Sub-Queue:** No need to create a separate queue manually—Service Bus includes it by default.
- **Common Triggers:** Exceeding `MaxDeliveryCount`, message TTL expiration, or explicit `deadLetterMessage()` call in code for invalid payloads.
- **Peek-Lock Mode:** Always use `peekLock` (not `receiveAndDelete`) in Node.js so failed messages return to the queue and eventually reach the DLQ.
- **Monitoring:** Set an Azure Monitor Alert when DLQ message count `> 0`.

**Example:**
```js
// In @azure/service-bus worker
try {
  await processOrder(message.body);
  await receiver.completeMessage(message);
} catch (err) {
  // Retries until MaxDeliveryCount, then auto-moves to DLQ
  await receiver.abandonMessage(message);
}
```

**Hindi Summary:**
Service Bus mein har queue ke saath ek built-in Dead Letter Queue (DLQ) milti hai. Agar koi message baar-baar fail ho (`MaxDeliveryCount` exceed kare), toh woh DLQ mein chala jaata hai taaki baaki queue block na ho aur baad mein debug/replay kiya ja sake.
