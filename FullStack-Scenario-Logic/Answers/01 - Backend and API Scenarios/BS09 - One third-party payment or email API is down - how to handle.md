# BS09. One Third-Party Payment or Email API is Down - How to Handle?

**Interview Answer (Simple):**
First, I always set strict request timeouts so a hanging third-party API does not tie up all my Node.js connections. Second, I use a Circuit Breaker so if the external API keeps failing, we stop calling it for a short cooldown instead of crashing our own app. For non-blocking work like emails or SMS, I push jobs to a queue with retries and exponential backoff so they are sent automatically once the service recovers. For payments, I show a friendly error or switch to a backup payment gateway if available.

**Key Points:**
- Always set short HTTP timeouts (e.g., 3–5 seconds) on external calls.
- Use a Circuit Breaker to fail fast when an external service is down.
- Queue non-critical tasks (emails, webhooks) with retry + backoff.
- Use a fallback gateway for critical flows like payments if possible.

**Example:**
```js
// Retry email job with exponential backoff in BullMQ
await emailQueue.add("welcome", { to: user.email }, {
  attempts: 5,
  backoff: { type: "exponential", delay: 5000 }
});
```

**Hindi Summary:**
External API down hone par timeout aur Circuit Breaker lagate hain taaki hamara server hang na ho.
Email jaise kaam queue mein retry + backoff ke saath daalte hain, aur payment ke liye fallback gateway use karte hain.
