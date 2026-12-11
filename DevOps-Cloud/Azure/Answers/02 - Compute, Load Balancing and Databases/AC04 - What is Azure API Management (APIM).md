# AC04. What is Azure API Management (APIM)

**Interview Answer (Simple):**
**Azure API Management (APIM)** is a centralized API Gateway and developer portal that sits in front of your microservices (App Service, Azure Functions, AKS, or external APIs). Without changing backend code, APIM enforces **JWT validation**, **rate limiting & quotas**, **IP filtering**, **response caching**, and **request/response transformation** using XML policies—and gives external consumers an interactive Swagger/OpenAPI Developer Portal.

**Key Points:**
- **Policies:** Inbound, Backend, and Outbound rules (e.g., validate Entra ID JWT, add rate-limit by subscription key).
- **Backend Abstraction:** Unifies multiple microservices under one clean domain (`api.company.com/orders`, `/users`).
- **Tiers:** Consumption (serverless/pay-per-call), Developer (testing), Standard/Premium (VNet integration, multi-region).

**Example:**
```xml
<!-- APIM Inbound Policy: Rate limit 100 calls per 60s per IP -->
<inbound>
  <rate-limit-by-key calls="100" renewal-period="60" counter-key="@(context.Request.IpAddress)" />
</inbound>
```

**Hindi Summary:**
APIM Azure ka API Gateway hai jo backend code badle bina JWT auth, rate limiting, caching aur API versioning handle karta hai, aur consumers ke liye ek Developer Portal bhi deta hai.
