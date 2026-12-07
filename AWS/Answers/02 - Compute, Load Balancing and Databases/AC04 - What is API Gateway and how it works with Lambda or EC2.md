# AC04. What is API Gateway and how it works with Lambda or EC2

**Interview Answer (Simple):**
Amazon API Gateway is a fully managed entry point ("front door") for your APIs that sits in front of Lambda, EC2, or ALB. It handles **authentication (JWT/Cognito/Lambda Authorizers)**, **rate limiting & throttling**, **request validation**, **CORS**, and **API versioning** before requests even reach your backend code. AWS offers **HTTP API** (faster, cheaper, best for Lambda/JWT) and **REST API** (feature-rich with request transformation, caching, and API keys).

**Key Points:**
- **HTTP API vs REST API:** HTTP API is ~70% cheaper and lower latency; REST API adds WAF integration, response caching, and usage plans.
- **Throttling:** Protects your backend from DDoS or traffic spikes using token-bucket rate limits.
- **Integrations:** Works with Lambda (serverless), HTTP/ALB (Node.js on EC2/ECS), or WebSockets.
- **Max Timeout:** API Gateway has a hard **29-second** integration timeout—use SQS + async polling for longer tasks.

**Example:**
```text
Client -> API Gateway (JWT Auth + Rate Limit: 100 req/s)
            ├── GET /users -> Lambda
            └── POST /orders -> VPC Link -> Private ALB -> ECS
```

**Hindi Summary:**
API Gateway APIs ka front door hai jo authentication, rate limiting, CORS aur routing handle karta hai, phir request Lambda ya EC2/ALB ko forward karta hai. Dhyaan rakhein ki iska max timeout 29 seconds hota hai.
