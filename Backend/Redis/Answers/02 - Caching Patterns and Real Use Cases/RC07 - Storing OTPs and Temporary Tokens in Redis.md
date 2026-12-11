# RC7. Storing OTPs and Temporary Tokens in Redis

**Interview Answer (Simple):**
Redis is a great fit for OTPs, password-reset tokens, and email verification codes because they are short-lived and need fast lookup. We store the OTP with a strict TTL (like 5 minutes) and delete it immediately once verified so it cannot be reused. We can also track failed attempts in Redis to block brute-force guessing.

**Key Points:**
- **Auto-cleanup:** `EX 300` ensures expired OTPs vanish without needing a cron job.
- **One-time use:** Call `DEL` right after a successful match (or use `GETDEL` in Redis 6.2+).
- **Attempt limiting:** Store `otp_tries:<phone>` with `INCR` to lock after 3–5 wrong attempts.
- **No DB clutter:** Keeps temporary verification codes out of your main SQL/NoSQL tables.

**Example:**
```js
await redis.set(`otp:${phone}`, '482910', 'EX', 300); // Valid 5 mins

async function verifyOtp(phone, input) {
  const saved = await redis.get(`otp:${phone}`);
  if (!saved || saved !== input) return false;
  await redis.del(`otp:${phone}`); // Prevent reuse
  return true;
}
```

**Hindi Summary:**
OTP aur reset tokens ke liye Redis best hai kyunki TTL (`EX 300`) se wo 5 minute baad apne aap expire ho jate hain.
Verify hote hi `DEL` kar dete hain taaki OTP dobara use na ho, aur alag counter se wrong attempts bhi limit kar sakte hain.
