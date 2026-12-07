# RC4. Using Redis for Session Storage and JWT Blacklisting

**Interview Answer (Simple):**
Redis is ideal for user sessions because it is fast, shared across multiple Node.js servers, and supports automatic expiry via TTL. For JWTs, since tokens are stateless and can't be revoked on their own, we store logged-out or revoked token IDs (`jti`) in a Redis blacklist until the token's remaining expiry time passes.

**Key Points:**
- **Shared Sessions:** Multiple backend instances behind a load balancer can read the same session state.
- **Auto-Logout:** Setting TTL on `session:<id>` automatically expires idle sessions.
- **JWT Revocation:** On logout or password reset, add `bl:<jti>` to Redis with TTL = token's remaining lifetime.
- **Fast Middleware Check:** Every protected route checks `EXISTS bl:<jti>` in under a millisecond.

**Example:**
```js
// Blacklist JWT on logout until it naturally expires
async function logout(jti, expSecondsLeft) {
  await redis.set(`bl:${jti}`, '1', 'EX', expSecondsLeft);
}

const isRevoked = await redis.exists(`bl:${jti}`); // 1 if logged out
```

**Hindi Summary:**
Multiple Node servers ke beech user session share karne aur TTL se auto-expire karne ke liye Redis best hai.
JWT stateless hota hai, isliye logout ya password change par token ki `jti` ko bache hue expiry time tak Redis blacklist me daal dete hain.
