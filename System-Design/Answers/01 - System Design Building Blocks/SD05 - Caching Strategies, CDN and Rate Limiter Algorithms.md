# SD05. Caching Strategies, CDN and Rate Limiter Algorithms

**Interview Answer (Simple):**
**Caching** stores hot data in fast memory (Redis) or at network edges (**CDN** for static assets/images) to cut DB load and latency. Common patterns: **Cache-Aside** (app checks Redis -> on miss reads DB and populates Redis), **Write-Through** (write to cache and DB together), and **Write-Back** (write to cache fast, flush to DB async). To protect APIs from abuse, **Rate Limiters** use algorithms like **Token Bucket** (allows short bursts), **Leaky Bucket** (smooth constant outflow), or **Sliding Window Log/Counter** (accurate per-second limits in Redis).

**Key Points:**
- **Cache Hazards:** **Thundering Herd / Stampede** (fix with mutex lock or probabilistic early refresh) and **Cache Penetration** (fix with Bloom Filter or caching `null` briefly).
- **Eviction:** Use **LRU** (Least Recently Used) or **LFU** (Least Frequently Used).
- **Rate Limiter Choice:** **Token Bucket** is the industry standard (used by AWS, Stripe) because it permits brief normal bursts while capping sustained traffic.

**Example:**
```text
Token Bucket: Bucket holds 10 tokens, refills 2 tokens/sec.
Each API request consumes 1 token -> 0 tokens left = 429 Too Many Requests.
```

**Hindi Summary:**
Caching mein **Cache-Aside** sabse common hai, aur **CDN** static files ko user ke paas cache karta hai. Rate Limiting ke liye **Token Bucket** (burst allow karta hai) aur **Sliding Window** Redis ke saath sabse zyada use hote hain.
