# SL06. API Design Trade-offs (REST vs GraphQL vs gRPC vs WebSockets)

**Interview Answer (Simple):**
Interviewers expect you to pick the right API protocol for the job instead of using REST everywhere:
- **REST (HTTP + JSON):** Best default for public APIs, CRUD, and HTTP caching (CDN/browser).
- **GraphQL:** Best when complex frontends (React/Mobile) suffer from **over-fetching** or **under-fetching** across deeply nested resources—lets clients ask for exact fields in one request.
- **gRPC (HTTP/2 + Protobuf):** Binary, strongly typed, ultra-fast—best for **internal microservice-to-microservice** communication (not browser-first).
- **WebSockets / SSE:** **SSE** for 1-way live feeds/AI streaming; **WebSockets** for 2-way real-time chat, gaming, and live collaboration.

**Key Points:**
- **GraphQL Trade-off:** Solves over-fetching, but introduces **N+1 query** risk (fix with DataLoader) and harder HTTP caching.
- **gRPC Trade-off:** 5–10x smaller/faster than JSON over HTTP/2, but harder to debug in browser DevTools.

**Example:**
```text
Public / Mobile REST API     -> REST (JSON + HTTP Cache)
Complex Nested UI Dashboard  -> GraphQL (+ DataLoader)
Internal Microservices       -> gRPC (Protobuf + HTTP/2)
AI Streaming / Live Feed     -> SSE (1-way) | Chat / Multiplayer -> WebSockets (2-way)
```

**Hindi Summary:**
Public APIs/caching ke liye **REST**, frontend over-fetching bachane ke liye **GraphQL**, internal fast microservices ke liye **gRPC**, 1-way streaming ke liye **SSE**, aur 2-way real-time chat ke liye **WebSockets** best hote hain.
