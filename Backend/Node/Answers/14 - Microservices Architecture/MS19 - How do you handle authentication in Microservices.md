# MS19. How do you handle authentication in Microservices?

**Interview Answer (Simple):**
The most common way is to log the user in once via an Auth Service and issue a signed JWT token. Whenever the client sends a request, the API Gateway validates that JWT and forwards it (or the user's ID and role) to internal microservices. Each service can then verify the token locally without calling the Auth database on every single request.

**Key Points:**
- **Login once, get JWT:** Auth Service gives a signed JWT containing `userId` and `role`.
- **Gateway checks first:** API Gateway verifies token expiry and signature before routing traffic inside.
- **Stateless verification:** Internal services trust the Gateway headers or verify the JWT with a shared public key.
- **Local permission checks:** Orders Service still checks if the logged-in user actually owns that order.
- **Analogy:** Like getting a stamped wristband at a theme park gate — you show your ticket once at entry, and every ride operator just checks the wristband.

**Example:**
```text
1. Client logs in -> Auth Service returns JWT
2. Client calls /orders with JWT -> API Gateway validates JWT
3. Gateway forwards user info -> Orders Service checks ownership & responds
```

**Hindi Summary:**
Microservices mein user ek baar login karta hai aur use ek JWT token milta hai.
API Gateway gate par hi token check kar leta hai aur aage services ko bhej deta hai — har service baar-baar database check kiye bina user ko pehchan leti hai.
