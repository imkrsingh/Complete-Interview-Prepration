# AC03. What is Azure Load Balancer vs Application Gateway (WAF)

**Interview Answer (Simple):**
**Azure Load Balancer** works at **Layer 4 (TCP/UDP)** for ultra-low latency traffic distribution and static IPs within a region. **Azure Application Gateway** works at **Layer 7 (HTTP/HTTPS)**—it inspects URLs, headers, and cookies to route traffic (e.g., `/api/*` vs `/admin/*`), terminates SSL certificates, and includes a built-in **WAF (Web Application Firewall)** to block SQL injection, XSS, and bot attacks.

**Key Points:**
- **Azure Load Balancer (L4):** Fast TCP/UDP forwarding; no URL routing, no SSL termination, no WAF.
- **Application Gateway (L7):** Path-based routing, host-based routing, SSL offloading, WebSocket support, and **OWASP WAF**.
- **Regional vs Global:** Both Load Balancer and Application Gateway are **regional**; for global multi-region routing, put **Azure Front Door** in front.

**Example:**
```text
Client (HTTPS) -> Application Gateway (WAF + SSL)
                    ├── /api/*   -> App Service / AKS Backend Pool
                    └── /media/* -> Static Pool
```

**Hindi Summary:**
Azure Load Balancer Layer 4 (TCP/UDP) par fast forwarding karta hai. Application Gateway Layer 7 (HTTP/HTTPS) par URL routing, SSL termination aur WAF security (SQLi/XSS protection) deta hai.
