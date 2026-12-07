# AR01. What is RAG and How the RAG Pipeline Works (Chat with PDF)

**Interview Answer (Simple):**
**RAG (Retrieval-Augmented Generation)** gives an LLM access to your private or up-to-date data without retraining the model. It works in two phases:
1. **Ingestion (Offline):** Upload PDF/docs -> extract text -> **Chunk** -> generate **Embeddings** -> store in a **Vector DB**.
2. **Retrieval + Generation (Online):** User asks a question -> embed question -> **Retrieve** Top-K relevant chunks from Vector DB -> build context prompt (`System + Retrieved Chunks + Question`) -> **LLM** generates a grounded answer with citations.

**Key Points:**
- **Why RAG over Fine-Tuning?** Fine-tuning teaches style/format, NOT new private facts; RAG keeps data fresh in real time and supports document-level permissions.
- **No Hallucinated Knowledge:** Prompt tells the LLM: *"Answer ONLY from the provided context. If missing, say I don't know."*
- **Async Ingestion:** Always process large PDFs in background queues (BullMQ/SQS) instead of blocking the HTTP upload route.

**Example:**
```text
Ingestion: Upload PDF -> Chunk -> Embed -> Store in Vector DB (Pinecone/Qdrant)
Query:     Question -> Embed -> Top-K Retrieve -> Context + Question -> LLM -> Answer
```

**Hindi Summary:**
RAG LLM ko bina retrain kiye aapke private PDFs/database se answer dene layak banata hai. Pehle docs ko chunk aur embed karke Vector DB mein daalte hain; query par Top-K chunks retrieve karke LLM ko context mein dete hain.
