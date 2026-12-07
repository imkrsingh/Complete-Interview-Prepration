# MS1. What are Microservices?

**Interview Answer (Simple):**
Microservices is a way of building a big application by splitting it into small, independent services. Each service handles one specific job, like users, orders, or payments, and has its own database. Because they are separate, you can update, deploy, or scale one service without touching the others. They talk to each other over the network using APIs or messages.

**Key Points:**
- **One job per service:** Each service owns one business feature (like Orders or Payments).
- **Own database:** Services do not share one big database, so changes stay isolated.
- **Deploy & scale separately:** During a sale, you can scale only the Orders service.
- **Analogy:** Like a food court instead of one giant kitchen — pizza, burger, and coffee stalls run independently; if the coffee machine breaks, pizza still sells.

**Example:**
```text
Users Service    -> Users DB
Orders Service   -> Orders DB
Payments Service -> Payments DB
```

**Hindi Summary:**
Microservices matlab ek badi app ko chhoti-chhoti independent services mein tod dena.
Har service ka apna kaam aur apna database hota hai, aur wo alag se deploy aur scale ho sakti hai.
Jaise food court mein alag stalls hote hain — ek stall band ho to baaki chalti rehti hain.
