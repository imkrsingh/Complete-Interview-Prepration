# AX03. GraphRAG and Agentic RAG (Knowledge Graphs + Multi-Hop Retrieval)

**Interview Answer (Simple):**
Standard Vector RAG struggles with **multi-hop** or global questions like *"Which vendors supply parts to projects delayed by Team A?"* because the answer is spread across 10 separate chunks. **GraphRAG** solves this by extracting entities and relationships into a **Knowledge Graph (Neo4j)** alongside vector embeddings—letting you traverse connected facts. **Agentic RAG** goes further by letting an AI Agent rewrite queries, search multiple indexes (SQL + Vector + Graph), and retry if retrieved chunks are insufficient.

**Key Points:**
- **Vector RAG vs GraphRAG:** Vector RAG finds *similar text*; GraphRAG finds *connected relationships* across documents.
- **Agentic RAG:** Instead of a blind 1-shot Top-K search, an agent evaluates retrieved docs and dynamically reformulates queries.
- **When to use:** Legal, healthcare, supply-chain, or enterprise knowledge bases with complex entity links.

**Example:**
```text
Multi-hop Query -> Agentic RAG
  ├── Vector Search (Qdrant) -> Document Chunks
  └── Graph Query (Neo4j)    -> (Vendor)-[:SUPPLIES]->(Part)-[:USED_IN]->(Project)
```

**Hindi Summary:**
Jab answer multiple documents ke beech connections par depend kare (multi-hop), tab **GraphRAG** (Neo4j Knowledge Graph + Vectors) use karte hain. **Agentic RAG** mein agent khud decide karta hai ki dobara search karna hai ya query rewrite karni hai.
