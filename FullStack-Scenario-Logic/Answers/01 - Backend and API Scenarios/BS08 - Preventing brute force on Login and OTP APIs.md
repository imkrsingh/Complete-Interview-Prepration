# BS08. Preventing Brute Force on Login and OTP APIs

**Interview Answer (Simple):**
To stop attackers from guessing passwords or OTPs, I apply strict rate limiting by both IP address and user email/phone number. For example, I allow only 5 failed login or OTP attempts in 15 minutes, and then lock the account or add an exponential delay. I also use short OTP expiry times like 3 to 5 minutes and invalidate the OTP after 3 wrong tries. If suspicious traffic continues, I add CAPTCHA and log alerts for security monitoring.

**Key Points:**
- Rate limit by both IP and target account (email/phone) in Redis.
- Lock account temporarily or add backoff after 5 failed attempts.
- Expire OTPs in 3–5 minutes and invalidate after 3 wrong guesses.
- Add CAPTCHA and return generic error messages ("Invalid credentials").

**Example:**
```js
const key = `login_fail:${email}`;
const fails = await redis.incr(key);
if (fails === 1) await redis.expire(key, 900); // 15 min window
if (fails > 5) return res.status(429).json({ error: "Too many attempts. Try later." });
```

**Hindi Summary:**
Login aur OTP brute force rokne ke liye IP aur email/phone dono par Redis rate limit lagate hain.
3-5 galat attempts ke baad temporary lock, OTP invalidate, aur zaroorat padne par CAPTCHA dikhate hain.
