# MS6. What is API Gateway?

**Interview Answer (Simple):**
An API Gateway is the single front door for all client requests entering a microservices system. Instead of the frontend calling 10 different service URLs directly, it calls only the API Gateway, which forwards each request to the right service. It also handles common rules like checking login tokens, rate limiting, and logging in one central place.

**Key Points:**
- **Single entry point:** Clients call one domain; the gateway routes `/users` or `/orders` internally.
- **Centralized security & limits:** Handles authentication, rate limiting, and CORS in one place.
- **Response combining:** Can call 2–3 services and combine data into one response for mobile apps.
- **Analogy:** Like a hotel reception desk — guests talk only to the receptionist, who routes requests to housekeeping, kitchen, or billing.

**Example:**
```text
Client (Web/App) -> API Gateway (Auth + Rate Limit)
                      |--> /users  -> Users Service
                      |--> /orders -> Orders Service
```

**Hindi Summary:**
API Gateway saare microservices ka ek main gate ya front door hota hai.
Client sirf Gateway ko request bhejta hai, aur Gateway auth aur rate limit check karke request sahi service ko bhej deta hai.
Jaise hotel ka reception desk saari requests sahi department tak pahunchata hai.
