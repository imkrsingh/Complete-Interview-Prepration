# AR04. Handling Hallucinations and Groundedness in RAG

**Interview Answer (Simple):**
**Hallucination** happens when an LLM confidently invents facts, APIs, or citations not present in the retrieved documents. To enforce **Groundedness** in production RAG:
1. Instruct the model strictly in the system prompt to answer **only** from the `<context>` and say `"I don't have enough information"` when unsure.
2. Require **inline citations** (`[Source: doc.pdf, Page 3]`) and verify chunk IDs exist.
3. Lower `temperature` (`0.0`–`0.2`) and apply a **similarity score threshold** so garbage chunks never reach the prompt.

**Key Points:**
- **Strict Grounding Prompt:** Explicitly forbid using outside knowledge for company-specific/legal/medical queries.
- **Post-Generation Check:** Use an LLM-as-a-Judge or NLI model to verify every claim in the answer is supported by retrieved context.
- **Empty Retrieval Fallback:** If 0 chunks pass the similarity threshold, skip the LLM call and return a safe fallback immediately (saves cost + zero hallucination).

**Example:**
```text
System Prompt Rule:
"Answer ONLY using the provided <context>. Cite [docId] for every claim.
If the answer is not in <context>, reply: 'Information not found in documents.'"
```

**Hindi Summary:**
Hallucination rokne ke liye `temperature` low (`0`–`0.2`) rakhein, strict prompt dein ki sirf `<context>` se hi answer kare, citations maangein, aur agar relevant chunks na milein toh seedha fallback message return karein.
