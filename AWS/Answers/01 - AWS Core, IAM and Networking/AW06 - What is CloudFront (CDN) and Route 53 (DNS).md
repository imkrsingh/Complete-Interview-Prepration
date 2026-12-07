# AW06. What is CloudFront (CDN) and Route 53 (DNS)

**Interview Answer (Simple):**
**Route 53** is AWS's managed DNS service that translates your domain name (like `api.myapp.com`) into an IP address or AWS resource (like an ALB or CloudFront distribution), and also supports health checks and failover routing. **CloudFront** is AWS's global Content Delivery Network (CDN) that caches static files (React builds, S3 images) and even API responses at Edge Locations close to users, reducing latency and protecting your origin server with HTTPS and AWS WAF.

**Key Points:**
- **Route 53 Routing Policies:** Simple, Weighted (canary traffic split), Latency-based, and Failover.
- **Alias Records:** Route 53 lets you map a root domain (`myapp.com`) directly to an ALB or CloudFront for free.
- **CloudFront Benefits:** Faster global load times, Origin Access Control (OAC) to keep S3 buckets private, SSL/TLS termination, and DDoS protection (AWS Shield).
- **Cache Invalidation:** Run invalidation on `/*` after deploying a new React/Next.js build to S3.

**Example:**
```text
User -> Route 53 (myapp.com) -> CloudFront (Edge Cache + HTTPS)
                                  ├── Static (/assets/*) -> Private S3 Bucket
                                  └── Dynamic (/api/*)   -> ALB -> Node.js
```

**Hindi Summary:**
Route 53 ek DNS service hai jo domain ko server/ALB se map karti hai. CloudFront ek CDN hai jo Edge Locations par files cache karke website ko fast banata hai aur private S3 buckets ko securely serve karta hai.
