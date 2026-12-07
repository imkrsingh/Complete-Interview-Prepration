# AR05. Evaluating RAG Systems (RAGAS Metrics)

**Interview Answer (Simple):**
You can't improve a RAG system just by "vibe-checking" 3 prompts—you need automated metrics on a golden test dataset. **RAGAS** evaluates both parts of RAG separately:
- **Retrieval Metrics:** **Context Precision** (are relevant chunks ranked at the top?) and **Context Recall** (did we retrieve all needed facts?).
- **Generation Metrics:** **Faithfulness** (is the answer 100% grounded in the retrieved context with no hallucination?) and **Answer Relevance** (did it actually answer the user's question?).

**Key Points:**
- **RAG Triad:** Query <-> Context <-> Answer.
- **Why separate Retrieval vs Generation?** If the answer is wrong, RAGAS tells you whether the **Retriever** missed the doc or the **LLM** hallucinated despite having the doc.
- **CI/CD Integration:** Run RAGAS on 50–100 golden Q&A pairs whenever you change chunk size, embedding model, or prompts.

**Example:**
```text
RAGAS 4 Core Metrics:
1. Context Precision  -> Are top chunks actually relevant?
2. Context Recall     -> Did retrieval miss any required fact?
3. Faithfulness       -> Any hallucination beyond context?
4. Answer Relevance   -> Does it directly answer the user?
```

**Hindi Summary:**
RAG ko objectively measure karne ke liye **RAGAS** use karte hain: Retrieval ke liye **Context Precision & Recall**, aur Generation ke liye **Faithfulness** (hallucination check) & **Answer Relevance**.
