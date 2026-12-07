# BS07. How to Invalidate User Session Immediately When Using JWT

**Interview Answer (Simple):**
JWTs are stateless, so once issued, they stay valid until they expire. To log out a user or block a stolen token immediately, I keep the Access Token very short-lived, like 5 to 15 minutes, and store the Refresh Token in Redis or the database. When the user logs out or resets their password, I delete the Refresh Token so they cannot get a new Access Token. For instant blocking of the current Access Token too, I put its `jti` (token ID) in a Redis blacklist until its expiry time.

**Key Points:**
- Keep Access Tokens short-lived (5–15 mins) and use Refresh Tokens.
- Store Refresh Tokens in Redis/DB and delete them on logout or ban.
- Add the revoked Access Token's `jti` to a Redis blacklist with TTL.
- Check the Redis blacklist in your auth middleware on protected routes.

**Example:**
```js
// On logout: blacklist current JWT until it naturally expires
const ttl = decoded.exp - Math.floor(Date.now() / 1000);
if (ttl > 0) await redis.set(`bl:${decoded.jti}`, "1", "EX", ttl);

// In auth middleware:
if (await redis.get(`bl:${decoded.jti}`)) return res.status(401).send("Revoked");
```

**Hindi Summary:**
JWT stateless hota hai, isliye Access Token ko short (5-15 min) rakhte hain aur Refresh Token Redis/DB mein store karte hain.
Turant logout ya block karne ke liye token ki `jti` ko Redis blacklist mein daal dete hain jab tak woh expire na ho.
