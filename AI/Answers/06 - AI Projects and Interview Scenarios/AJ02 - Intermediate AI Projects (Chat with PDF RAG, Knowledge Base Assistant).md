# AJ02. Intermediate AI Projects (Chat with PDF RAG, Knowledge Base Assistant)

**Interview Answer (Simple):**
Intermediate AI projects showcase **RAG, Embeddings, Vector Databases, and Async Queues**:
- **Chat with PDF (RAG):** Upload PDF to S3 (Presigned URL) -> BullMQ worker chunks (`RecursiveCharacterTextSplitter`) & embeds -> stores in Pinecone/Qdrant -> user asks questions -> Hybrid Search + Top-K -> streamed answer with **page citations**.
- **AI Knowledge Base / Customer Support Bot:** Indexes company docs/Notion pages, enforces groundedness ("only answer from docs"), and logs unanswered queries for admins.

**Key Points:**
- **Key Engineering Wins:** Async PDF ingestion via BullMQ (so upload API doesn't time out), **Metadata Filtering** (`userId`/`docId`), and **inline page citations**.
- **Follow-up Ready:** Be ready to explain how you tuned `chunkSize`, handled tables/scanned PDFs, and prevented hallucinations.

**Example:**
```text
PDF -> S3 Presigned -> BullMQ Worker -> Chunk + Embed -> Vector DB
Query -> Embed -> Top-4 Chunks (with page #) -> LLM Stream -> Answer + [Page 4]
```

**Hindi Summary:**
Intermediate projects (Chat with PDF, Knowledge Base Bot) mein **S3 + BullMQ async chunking**, **Vector DB metadata filtering**, aur **page citations ke saath grounded RAG** aapke resume ko strong banata hai.
