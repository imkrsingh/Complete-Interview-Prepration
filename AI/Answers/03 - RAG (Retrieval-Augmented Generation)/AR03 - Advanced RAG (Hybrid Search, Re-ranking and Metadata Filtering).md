# AR03. Advanced RAG (Hybrid Search, Re-ranking and Metadata Filtering)

**Interview Answer (Simple):**
Basic vector search struggles with exact product IDs, error codes (`ERR_502`), or acronyms. **Advanced RAG** fixes this with three upgrades:
1. **Metadata Filtering:** Pre-filter by `{ tenantId, role, date }` before/during vector search for speed and security.
2. **Hybrid Search:** Combines **Dense Vector Search** (semantic meaning) + **BM25 Keyword Search** (exact words/IDs) using **Reciprocal Rank Fusion (RRF)**.
3. **Re-ranking:** Fetch Top-20 candidates fast, then run a **Cross-Encoder Re-ranker** (like Cohere Rerank or `bge-reranker`) to pick the exact Top-4 before calling the LLM.

**Key Points:**
- **Hybrid Search:** Best of both worlds—semantic understanding + exact keyword/SKU matching.
- **Re-ranking:** Much more accurate than cosine similarity alone because it reads query + chunk together; reduces LLM noise and token cost.
- **Query Rewriting:** Use a fast LLM to expand vague follow-up questions (e.g., `"How much does it cost?"` -> `"How much does Pro Plan cost?"`) before searching.

**Example:**
```text
Query -> [Vector Search (Top 20) + BM25 Keyword (Top 20)] + Metadata Filter
      -> RRF Merge -> Cross-Encoder Re-ranker (Top 4) -> LLM
```

**Hindi Summary:**
Basic RAG exact IDs/codes par fail ho sakta hai. Advanced RAG mein **Metadata Filtering** (security/speed), **Hybrid Search** (Vector + BM25 keyword), aur **Re-ranking** (Top-20 ko filter karke best Top-4 nikalna) use karte hain.
