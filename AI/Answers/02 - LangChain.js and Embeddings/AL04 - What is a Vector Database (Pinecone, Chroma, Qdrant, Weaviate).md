# AL04. What is a Vector Database (Pinecone, Chroma, Qdrant, Weaviate)

**Interview Answer (Simple):**
A **Vector Database** is built to store millions of high-dimensional embedding vectors (plus their text & JSON metadata) and run fast **Approximate Nearest Neighbor (ANN)** similarity searches using indexes like **HNSW**. Popular choices: **Pinecone** (fully managed serverless), **Qdrant** & **Weaviate** (fast, production-ready with rich metadata filtering), **Chroma** (great for local dev/prototypes), and **pgvector** / **MongoDB Atlas Vector Search** (when you want vectors inside your existing SQL/MongoDB).

**Key Points:**
- **Why not brute-force SQL?** Comparing a query vector against 1 million rows one-by-one is too slow; Vector DBs use **HNSW / IVF** graphs for millisecond search.
- **Metadata Filtering:** Filter by `{ userId: "u1", docType: "invoice" }` alongside vector similarity.
- **Existing DB Option:** Use PostgreSQL `pgvector` or MongoDB Atlas Vector Search if you want ACID joins + vectors in one database.

**Example:**
```text
Chroma (Local/Dev)   -> Fast prototyping in Node/Python
Pinecone             -> Zero-ops managed cloud
Qdrant / Weaviate    -> High-performance self-hosted or cloud + hybrid search
pgvector / MongoDB   -> Keep vectors right next to your app data
```

**Hindi Summary:**
Vector Database millions of embeddings ko store karke HNSW index se milliseconds mein similar chunks dhoondhta hai. Local ke liye Chroma, managed ke liye Pinecone, production filtering ke liye Qdrant/Weaviate, ya existing DB mein `pgvector`/MongoDB Vector Search use karte hain.
