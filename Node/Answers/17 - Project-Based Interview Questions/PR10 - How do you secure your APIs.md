# PR10. How do you secure your APIs?

**Interview Answer (Simple):**
In my project, we secure our APIs in layers starting with HTTPS, `helmet()` security headers, and strict CORS for our frontend domain.
We add Redis-backed rate limiting on auth routes and set a `10kb` JSON body limit to stop brute-force and large-payload attacks.
Every incoming request is validated with Zod and sanitized so attackers cannot inject query operators or extra fields like `role: 'admin'`.
We also hash passwords with `bcrypt`, use short-lived JWTs with `httpOnly` cookies, and verify record ownership inside services.

**Key Points:**
- **Headers & CORS:** Use `helmet()` and allow only trusted frontend origins in `cors()`.
- **Rate Limiting:** Limit login and OTP endpoints per IP using Redis rate limiting.
- **Strict Validation:** Validate request bodies with Zod to stop NoSQL injection and mass assignment.
- **Auth & Access Control:** Check JWTs, roles, and user ownership on every protected resource.
- **Secret & Error Safety:** Keep keys in environment variables and hide stack traces in production.

**Hindi Summary:**
API security ke liye hum multi-layer protection lagate hain: `helmet()` headers, strict CORS, rate limiting aur `10kb` payload limit.
Zod validation aur sanitization se NoSQL injection aur extra fields (`role: 'admin'`) aane se rokte hain.
Passwords bcrypt se hash hote hain, refresh token `httpOnly` cookie mein rehta hai, aur har route par RBAC plus ownership check hota hai.
