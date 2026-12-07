# AP02. AI Observability and Tracing (LangSmith and OpenTelemetry)

**Interview Answer (Simple):**
When an AI Agent gives a wrong answer or takes 12 seconds, standard `console.log` isn't enough because you can't see which prompt, retrieved chunk, or tool call failed. **AI Observability** tools like **LangSmith** (and **OpenTelemetry** / Langfuse) record full **Traces** for every request—showing each step's exact input prompt, retrieved documents, tool arguments, latency, token count, and cost—so you can debug regressions and run offline evaluations on real production traffic.

**Key Points:**
- **Trace vs Span:** One user request is a **Trace**; each step inside (Embed -> Vector Search -> Tool Call -> LLM) is a **Span**.
- **LangSmith:** Zero-config tracing for LangChain/LangGraph + prompt playground + dataset evals.
- **OpenTelemetry (OTel):** Vendor-neutral standard to send LLM + Express/DB traces together to Datadog, Grafana, or Jaeger.
- **Feedback Loop:** Attach user 👍/👎 ratings directly to the Trace ID to build golden evaluation datasets.

**Example:**
```text
Trace #8821 (Total: 2.4s | $0.0018)
├── Span 1: Embed Query        (90ms)
├── Span 2: Qdrant Top-4       (45ms)
├── Span 3: Re-ranker          (180ms)
└── Span 4: LLM Generation     (2.08s | 1,240 tokens)
```

**Hindi Summary:**
AI bugs debug karne ke liye **LangSmith** ya **OpenTelemetry** use karte hain—jo har request ka poora **Trace** (prompt, retrieved chunks, tool calls, latency aur token cost) record karta hai.
