# MP3. Designing OTP-Session Expiry with TTL Indexes

**Interview Answer (Simple):**
For OTPs and login sessions, I store them in MongoDB with a TTL (Time-To-Live) index so they delete automatically after expiring. A TTL index works on a `Date` field and tells MongoDB to remove the document once that time passes. MongoDB runs a background task about every 60 seconds to clean up expired documents, so we don't need any extra cron job.

**Key Points:**
- Set `expiresAfterSeconds: 0` on an `expiresAt` Date field for per-document expiry, or a fixed number like `300` on `createdAt`.
- TTL background monitor runs roughly every 60 seconds, so deletion is not instant to the exact second.
- Always check `expiresAt > new Date()` in your application code too, so an expired OTP cannot be used during that 60-second window.
- Store OTPs hashed (not plain text) and limit verification attempts.

**Example:**
```js
const otpSchema = new mongoose.Schema({
  email: { type: String, required: true, index: true },
  otpHash: { type: String, required: true },
  expiresAt: { type: Date, required: true }
});
otpSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });
```

**Hindi Summary:**
OTP aur session ke liye `expiresAt` Date field par TTL index (`expireAfterSeconds: 0`) lagate hain.
MongoDB har 60 second me expired docs auto-delete karta hai, par code me bhi `expiresAt > now` check karna zaroori hai.
