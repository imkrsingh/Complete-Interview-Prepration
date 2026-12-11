# MS15. What is Retry Pattern?

**Interview Answer (Simple):**
The Retry Pattern means automatically trying a failed network call again a few times before giving up. Often a request fails only because of a brief network glitch or a server restarting for a second. Instead of retrying non-stop right away, we add a growing delay between tries and stop after a small limit like 3 attempts.

**Key Points:**
- **Only for temporary errors:** Retry network timeouts or 503 errors — never retry bad input (400) or invalid login (401).
- **Exponential backoff + jitter:** Wait longer each attempt (1s, 2s, 4s + random ms) so all clients do not hit the server together.
- **Make calls idempotent:** Ensure retrying a payment or order does not charge the customer twice.
- **Analogy:** Like calling a friend when signal drops — you wait a few seconds and redial 2–3 times instead of pressing call 50 times in 1 second.

**Example:**
```text
Call Payment API -> Timeout
  Wait 1s -> Retry 1 (fails)
  Wait 2s -> Retry 2 (succeeds!) -> Stop (max 3 tries)
```

**Hindi Summary:**
Retry Pattern matlab agar koi call chhoti network glitch se fail ho jaye to thoda ruk kar 2–3 baar dobara try karna.
Har retry mein gap badhana chahiye (exponential backoff), aur dhyaan rakhna chahiye ki retry se duplicate payment ya order na ban jaye.
