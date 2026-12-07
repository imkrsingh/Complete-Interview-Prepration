# AX04. Prompt Caching and Batch API (50% to 90% LLM Cost Reduction)

**Interview Answer (Simple):**
Two native provider features cut LLM bills massively in production:
1. **Prompt Caching:** When your requests share a large static prefix (like a 5,000-token system prompt, few-shot examples, or tool schemas), OpenAI, Gemini, and Claude cache that prefix automatically (or via cache markers) and charge **50%–90% less** on cached input tokens with faster Time To First Token.
2. **Batch API:** For non-real-time bulk jobs (overnight document tagging, summarizing 50,000 reviews, running evals), submit a JSONL batch job—providers process it within 24 hours at a **50% flat discount** with separate rate limits.

**Key Points:**
- **Prompt Caching Rule:** Always put **static** instructions/tools at the **top** of `messages`, and **dynamic** user input/RAG chunks at the **bottom**—one dynamic character at the top breaks the cache!
- **Batch API Use Cases:** Nightly analytics, bulk embeddings/classifications, and CI evaluation datasets.

**Example:**
```text
Good Prompt Order (Cache Hit!):
[Static System Rules (3000 tokens)] -> [Static Tools (1500 tokens)] -> [Dynamic User Query]
```

**Hindi Summary:**
**Prompt Caching** static system prompt/tools ko cache karke input token cost 50–90% kam karta hai (static part hamesha upar rakhein). Bulk overnight jobs ke liye **Batch API** 50% sasta padta hai.
