# AJ05. Common AI Engineer Interview Questions for MERN Developers

**Interview Answer (Simple):**
When interviewing for **MERN + AI / Full-Stack AI** roles, expect practical questions bridging Node.js/React with LLMs:
- **Why did my RAG app hallucinate?** Usually bad chunking, missing score threshold, no strict grounding prompt, or missing Hybrid Search/Re-ranking.
- **How do you stream LLM responses in Express + React?** SSE (`text/event-stream`) on Node.js + `fetch` `ReadableStream` on React, aborting on `req.on("close")`.
- **How do you avoid hitting OpenAI/Gemini `429` rate limits?** Queue heavy jobs in BullMQ/SQS, use Redis Semantic Cache, add exponential backoff, and configure a fallback model/provider.

**Key Points:**
- **RAG vs Fine-Tuning:** Use RAG for private/changing facts; fine-tune only for specialized tone/format/domain style.
- **Security:** Never trust LLM output directly (sanitize HTML/SQL), never put API keys in React, and enforce RBAC in backend code + Vector DB filters.
- **Cost & Latency:** Stream responses, use `gpt-4o-mini` / `gemini-flash` for routing/extraction, and cap `max_tokens`.

**Example:**
```text
Quick Checklist for AI Interviews:
1. Streaming (SSE) + AbortController
2. RAG (Chunking + Overlap + Hybrid Search + Rerank + Citations)
3. Tool Calling + Zod Structured Output
4. LangGraph (State + Loops + Human-in-the-Loop)
5. Production (Semantic Cache + Rate Limit + Cost Tracking + Guardrails)
```

**Hindi Summary:**
MERN + AI interviews mein sabse zyada **SSE Streaming**, **RAG hallucinations fix**, **Chunking + Hybrid Search**, **Tool Calling + Structured JSON**, aur **Rate Limit / Cost Control** par practical questions pooche jaate hain.
