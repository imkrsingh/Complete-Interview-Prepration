# SH02. Design a Distributed Rate Limiter (Redis, Algorithms, Edge)

**Interview Answer (Simple):**
A Distributed Rate Limiter sits in your **API Gateway / Middleware** to block abusive clients (`429 Too Many Requests`) across multiple stateless Node.js servers. Because servers cannot share local memory, we store counters in a centralized, low-latency **Redis** cluster and execute the check-and-increment atomically using a **Redis Lua Script** (so concurrent requests don't cause race conditions).

**Key Points:**
- **Where to Place:** At the **API Gateway / Edge (Cloudflare/WAF/APIM)** + per-route Express middleware for business rules (e.g., 5 OTPs/min/phone).
- **Best Algorithm:** **Token Bucket** (or **Sliding Window Counter**) — memory-efficient and prevents boundary-spike bursts seen in Fixed Window.
- **Response Headers:** Return `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` on `429`.
- **Fail-Open vs Fail-Closed:** If Redis goes down, fail **open** (allow traffic briefly) so you don't take down your entire site!

**Example:**
```text
Client -> API Gateway -> Redis Lua Script (Sliding Window / Token Bucket)
                           ├── Allowed (< limit) -> Forward to Node.js Service
                           └── Exceeded          -> 429 Too Many Requests + Retry-After
```

**Hindi Summary:**
Multiple servers par rate limiting ke liye centralized **Redis + atomic Lua Script** use karte hain (taaki race condition na ho). **Token Bucket / Sliding Window** best algorithms hain, aur Redis down hone par site bachane ke liye fail-open rakhte hain.
