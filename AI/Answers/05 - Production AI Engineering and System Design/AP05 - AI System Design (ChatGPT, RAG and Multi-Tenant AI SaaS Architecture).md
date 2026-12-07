# AP05. AI System Design (ChatGPT, RAG and Multi-Tenant AI SaaS Architecture)

**Interview Answer (Simple):**
In AI System Design interviews, you combine standard backend scaling with LLM-specific components:
- **ChatGPT-like Architecture:** Next.js/React UI -> API Gateway (Auth + Redis Rate Limit) -> Node.js Orchestrator (SSE Streaming + Model Router + Semantic Cache) -> LLM Providers, with PostgreSQL/MongoDB for chat threads and Redis for hot session state.
- **Enterprise RAG / Multi-Tenant AI SaaS:** Add an **Async Ingestion Pipeline** (S3 -> Queue -> Parser/Chunker -> Embeddings -> Vector DB with `tenantId` namespace/filter), **Hybrid Search + Re-ranker**, **LangSmith/OTel** tracing, and **Usage/Billing Metering** per tenant.

**Key Points:**
- **Multi-Tenancy Isolation:** Separate tenants in Vector DB using `namespace` (Pinecone) or strict `tenant_id` metadata filters + RBAC.
- **Reliability:** Multi-provider fallback (OpenAI <-> Gemini), circuit breakers, and DLQ for failed document indexing.
- **Cost Control:** Per-tenant token quotas in Redis, semantic caching, and model tiering (mini/flash vs pro).

**Example:**
```text
Client (Next.js SSE) -> API Gateway (JWT + Redis Quota)
                          ├── Query Path: Semantic Cache -> Hybrid RAG (Vector+BM25) -> Rerank -> LLM Stream
                          └── Ingest Path: S3 Presigned -> BullMQ/Kafka -> Chunk & Embed -> Vector DB
```

**Hindi Summary:**
AI System Design mein standard backend (API Gateway, Redis, DB, Queues) ke saath **SSE Streaming**, **Semantic Cache**, **Async Ingestion Pipeline**, **Tenant-isolated Vector DB**, aur **Token Billing/Observability** milkar complete architecture banate hain.
