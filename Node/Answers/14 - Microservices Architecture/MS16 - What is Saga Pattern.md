# MS16. What is Saga Pattern?

**Interview Answer (Simple):**
The Saga Pattern manages a multi-step business flow across multiple microservices without locking all databases together. Each service saves its own change locally and triggers the next step. If any later step fails, the Saga runs "undo" actions (called compensating transactions) in reverse order to roll back earlier changes.

**Key Points:**
- **No big shared lock:** Replaces single-database ACID transactions across separate microservice databases.
- **Compensating undo steps:** Every step has a reverse action (for example, `chargeCard` -> `refundCard`).
- **Choreography vs Orchestration:** Services react via events (Choreography), or one central controller runs the steps (Orchestration).
- **Analogy:** Like booking a trip (Flight -> Hotel -> Cab) — if the Hotel is sold out, you cancel the Flight ticket to undo your booking.

**Example:**
```text
1. Create Order  ->  2. Charge Card  ->  3. Reserve Stock (FAILS!)
Undo: Cancel Order <- Refund Card   <-- Compensation runs backward
```

**Hindi Summary:**
Microservices mein ek saath sab database lock nahi kar sakte, isliye Saga Pattern use hota hai.
Har service apna local kaam karti hai, aur agar aage koi step fail ho jaye to pichle saare steps ko reverse (undo) kar diya jata hai — jaise flight cancel karna agar hotel na mile.
