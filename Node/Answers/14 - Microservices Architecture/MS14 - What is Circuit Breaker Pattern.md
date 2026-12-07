# MS14. What is Circuit Breaker Pattern?

**Interview Answer (Simple):**
A Circuit Breaker stops your service from repeatedly calling another service that is already down or very slow. Just like a safety switch in your house, if too many calls fail, it "trips open" and immediately returns a quick error or fallback instead of waiting. After a short cooldown, it allows one or two test calls through, and if they succeed, it goes back to normal.

**Key Points:**
- **Closed (Normal):** All requests go through normally while counting failures.
- **Open (Tripped):** Blocks calls to the failing service and returns a fast fallback or cached answer.
- **Half-Open (Testing):** After a wait timer, lets a few test requests pass to see if the service recovered.
- **Prevents domino crashes:** Stops one broken service from freezing threads across your entire app.
- **Analogy:** Like a home MCB switch — when there is a short circuit, it trips to protect your appliances instead of letting wires burn.

**Example:**
```text
5 failures in a row -> Circuit OPENS (fail fast / show fallback)
Wait 30 seconds -> HALF-OPEN (try 1 call) -> Success -> CLOSED (normal)
```

**Hindi Summary:**
Circuit Breaker ghar ke MCB switch ki tarah kaam karta hai — jab koi service baar-baar fail ho rahi ho to ye calls rok deta hai.
Isse system wait karne mein hang nahi hota, aur thodi der baad ek test call bhej ke check karta hai ki service theek hui ya nahi.
