# AR02. Chunking Strategies (Fixed, Recursive, Semantic, Overlap)

**Interview Answer (Simple):**
Chunking quality often decides whether a RAG system works or fails.
- **Fixed-Size Chunking:** Splits every `N` characters/tokens—simple, but can cut sentences or code blocks in half.
- **Recursive Character Chunking:** Splits by markdown headings/paragraphs (`\n\n`) -> lines (`\n`) -> words—best general-purpose default.
- **Document-Aware / Semantic Chunking:** Splits by Markdown/HTML sections, tables, or embedding-similarity drops so each chunk holds one complete idea.
- **Parent-Child (Small-to-Big) Chunking:** Embeds small chunks (200 tokens) for accurate search, but returns the larger parent paragraph (1000 tokens) to the LLM.

**Key Points:**
- **Overlap (10–20%):** Preserves context across chunk boundaries.
- **Too Small vs Too Large:** Too small lacks context; too large dilutes the embedding vector and wastes LLM tokens.
- **Tables & Code:** Never split Markdown tables or code snippets mid-block; keep them whole or summarize them.

**Example:**
```text
Small-to-Big RAG:
Search on:  Small Child Chunk (200 tokens) -> High retrieval precision
Send to LLM: Parent Section (1000 tokens)  -> Rich complete context
```

**Hindi Summary:**
Chunking RAG ki accuracy decide karti hai: Recursive splitting best default hai, Semantic/Markdown-aware splitting headings/tables ko intact rakhta hai, aur Small-to-Big mein chhote chunk par search karke bada parent paragraph LLM ko dete hain.
