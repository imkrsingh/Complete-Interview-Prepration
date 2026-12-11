# S14. How do you prevent brute-force attacks?

**Interview Answer (Simple):**
A brute-force attack is when someone tries thousands of passwords or OTPs repeatedly to break into an account.
We stop it using multiple layers, starting with strict rate limiting on login and OTP endpoints.
We also add temporary account lockouts or delays after several failed attempts, enforce strong passwords, and offer Multi-Factor Authentication (MFA).

**Key Points:**
- Rate limit auth routes (`/login`, `/otp`) by IP and email using `express-rate-limit`.
- Temporarily lock accounts or add exponential delay after 5 failed attempts.
- Require strong passwords and use CAPTCHA after repeated failures.
- Enable MFA and return generic login errors like "Invalid credentials" (no user enumeration).

**Example:**
```js
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5,                   // Max 5 failed tries
  skipSuccessfulRequests: true
});
app.use('/api/auth/login', loginLimiter);
```

**Hindi Summary:**
Brute-force attack mein hacker baar-baar galat password ya OTP try karke account todne ki koshish karta hai.
Isse bachne ke liye login route par strict rate limiting aur kuch failed attempts ke baad temporary lockout lagate hain.
Strong password policy, CAPTCHA aur MFA is security ko aur mazboot banate hain.
