# MS20. How do you handle distributed transactions?

**Interview Answer (Simple):**
Because every microservice owns its own database, you cannot lock all databases together in one single transaction. Instead, we use the Saga Pattern so each service commits its own local change and runs an undo step if a later service fails. We also pair this with the Outbox Pattern and idempotent APIs so events are never lost or processed twice.

**Key Points:**
- **Avoid 2-Phase Commit (2PC):** Locking multiple databases over the network is slow and easily gets stuck.
- **Saga Pattern:** Break the flow into local steps with compensating undo steps on failure.
- **Outbox Pattern:** Save your database update and outgoing event in the same local DB commit so nothing is lost.
- **Idempotency:** Ensure retried requests or duplicate messages never charge a user or create an order twice.
- **Analogy:** Like buying a combo from 3 online sellers — you don't freeze all 3 shops at once; if one cancels, you automatically refund the others.

**Example:**
```text
Orders DB saves: [Order row] + [Outbox: "OrderCreated" event] (same DB commit)
Relay sends event -> Payment charges -> If Inventory fails -> Refund & Cancel (Saga)
```

**Hindi Summary:**
Alag-alag databases par ek saath ACID transaction chalana mushkil aur slow hota hai, isliye Saga Pattern use karte hain.
Saath mein Outbox Pattern (data aur event ek saath save karna) aur Idempotency (duplicate na ho) lagate hain taaki data hamesha safe rahe.
