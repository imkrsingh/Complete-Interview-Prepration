# AL05. Similarity Search, Cosine Similarity and Top-K Retrieval

**Interview Answer (Simple):**
When a user asks a question, we convert their query into an embedding vector and run **Similarity Search** in the Vector DB to fetch the **Top-K** (e.g., top 4 or 5) most relevant document chunks. **Cosine Similarity** is the most common metric—it measures the angle between two vectors (ranging from `-1` to `1`, where `1` means identical meaning), ignoring document length. Alternatives include **Euclidean Distance (L2)** and **Dot Product** (fast when vectors are normalized).

**Key Points:**
- **Cosine Similarity:** Measures direction/angle between vectors—best for text embeddings.
- **Top-K (`k = 3` to `8`):** Fetching too few (`k=1`) misses context; fetching too many (`k=30`) bloats token cost and confuses the LLM ("lost in the middle").
- **Score Threshold:** Set a minimum similarity score (e.g., `> 0.75`) so irrelevant chunks aren't passed to the LLM.

**Example:**
```js
// Fetch top 4 most relevant chunks with metadata filter
const results = await vectorStore.similaritySearchWithScore(
  "What is the refund policy?",
  4,
  { tenantId: "company_123" }
);
```

**Hindi Summary:**
Similarity Search query vector se sabse milte-julte Top-K chunks nikalta hai. Text ke liye Cosine Similarity sabse common hai (angle measure karta hai, `1` matlab exact match). Score threshold lagane se irrelevant chunks filter ho jaate hain.
