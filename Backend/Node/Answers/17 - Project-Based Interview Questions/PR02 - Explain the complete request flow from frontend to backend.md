# PR2. Explain the complete request flow from frontend to backend.

**Interview Answer (Simple):**
In my project, a request starts from our React frontend using Axios, which attaches the JWT token in the header.
It first hits Nginx for HTTPS, then enters Express global middlewares for security headers, CORS, JSON parsing, and rate limiting.
Next, route middlewares verify the user token, check roles, and validate the input before calling the controller and service.
The service fetches or updates data in MongoDB or Redis and sends back JSON, or forwards any error to one central error handler.

**Key Points:**
- **Frontend & Proxy:** React/Axios sends the request with JWT over HTTPS through Nginx.
- **Global Middlewares:** Express runs `helmet`, `cors`, body parser, logger, and rate limiter.
- **Route Checks:** `auth`, `authorize`, and input validation block invalid requests early.
- **Data & Response:** Controller calls Service for Redis/MongoDB work; errors go to `errorHandler`.

**Example:**
```text
React (Axios + JWT) -> Nginx (HTTPS)
  -> Express (helmet, cors, json, rateLimit)
  -> Route (auth -> role -> validate)
  -> Controller -> Service -> DB/Redis -> JSON (or errorHandler)
```

**Hindi Summary:**
Frontend se request Axios ke saath JWT lekar Nginx ke through Express mein aati hai.
Pehle security aur rate-limit middlewares chalte hain, phir auth, role aur input validation check hota hai.
Baad mein Controller aur Service MongoDB/Redis se kaam karke JSON bhejte hain, aur error aane par central error handler use sambhalta hai.
