# 🚀 Hands-On AI Build & Interview Defense Guide

Complete practical guide for **MERN + AI** developers: **2 Production-Style Project Blueprints (with Node.js code)** + **5 Real Interview Defense Answers**.

---

## 🛠️ Project 1: Chat with PDF (Production RAG + SSE Streaming)

### Architecture
```text
1. Ingestion: React Upload -> Express/Multer (or S3 Presigned) -> BullMQ Worker
              -> Extract Text -> Chunk (800 chars, 150 overlap) -> Embed -> Pinecone/Qdrant
2. Query:     React Chat -> Express SSE (/api/chat) -> Redis Rate Limit
              -> Embed Question -> Top-4 Chunks (filter by docId + userId) -> LLM Stream -> Citations
```

### 1A. Ingestion Code (Chunk + Embed + Upsert)
```js
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";
import { OpenAIEmbeddings } from "@langchain/openai";
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
const index = pc.index("docs-index");
const embeddings = new OpenAIEmbeddings({ model: "text-embedding-3-small" });

export async function ingestDocument({ text, docId, userId }) {
  const splitter = new RecursiveCharacterTextSplitter({ chunkSize: 800, chunkOverlap: 150 });
  const docs = await splitter.createDocuments([text]);

  const vectors = await Promise.all(
    docs.map(async (doc, i) => ({
      id: `${docId}_chunk_${i}`,
      values: await embeddings.embedQuery(doc.pageContent),
      metadata: { text: doc.pageContent, docId, userId, chunkIndex: i }
    }))
  );

  await index.namespace(userId).upsert(vectors);
}
```

### 1B. Query + SSE Streaming Code (with Grounding & Citations)
```js
import OpenAI from "openai";
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

app.post("/api/chat", async (req, res) => {
  const { question, docId, userId } = req.body;
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");

  const qVec = await embeddings.embedQuery(question);
  const matches = await index.namespace(userId).query({
    vector: qVec,
    topK: 4,
    filter: { docId },
    includeMetadata: true
  });

  // Fallback if no relevant chunks pass threshold
  const goodChunks = matches.matches.filter((m) => m.score >= 0.72);
  if (goodChunks.length === 0) {
    res.write(`data: ${JSON.stringify({ token: "Information not found in the document." })}\n\n`);
    return res.end();
  }

  const context = goodChunks
    .map((m) => `[Chunk ${m.metadata.chunkIndex}]: ${m.metadata.text}`)
    .join("\n\n");

  const stream = await openai.chat.completions.create({
    model: "gpt-4o-mini",
    temperature: 0.1,
    stream: true,
    messages: [
      {
        role: "system",
        content: "Answer ONLY using <context>. Cite [Chunk X]. If missing, say 'Not found in document.'"
      },
      { role: "user", content: `<context>\n${context}\n</context>\n\nQuestion: ${question}` }
    ]
  });

  for await (const chunk of stream) {
    const token = chunk.choices[0]?.delta?.content || "";
    if (token) res.write(`data: ${JSON.stringify({ token })}\n\n`);
  }
  res.end();
});
```

---

## 🤖 Project 2: Tool-Calling AI Agent (Order / Support Assistant)

### Architecture
```text
User -> Express + Redis Rate Limit -> LLM with Zod Tool Schemas
     -> LLM requests getOrderStatus(orderId) -> Backend verifies userId ownership in DB
     -> Result returned to LLM -> Final grounded answer (maxIterations = 5)
```

### Working Tool-Calling Loop (Node.js)
```js
import OpenAI from "openai";
import { z } from "zod";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const OrderArgs = z.object({ orderId: z.string().min(3) });

const tools = [{
  type: "function",
  function: {
    name: "getOrderStatus",
    description: "Fetch order status for the logged-in user",
    parameters: {
      type: "object",
      properties: { orderId: { type: "string" } },
      required: ["orderId"]
    }
  }
}];

export async function runSupportAgent(userMessage, userId) {
  const messages = [
    { role: "system", content: "Use tools for real order data. Never guess order status." },
    { role: "user", content: userMessage }
  ];

  for (let step = 0; step < 5; step++) {
    const res = await openai.chat.completions.create({ model: "gpt-4o-mini", messages, tools });
    const msg = res.choices[0].message;
    messages.push(msg);

    if (!msg.tool_calls?.length) return msg.content;

    for (const call of msg.tool_calls) {
      if (call.function.name === "getOrderStatus") {
        const { orderId } = OrderArgs.parse(JSON.parse(call.function.arguments));
        // Enforce RBAC in backend code, never trust prompt
        const order = await db.orders.findOne({ _id: orderId, userId });
        messages.push({
          role: "tool",
          tool_call_id: call.id,
          content: JSON.stringify(order || { error: "Order not found" })
        });
      }
    }
  }
  return "Max agent steps reached. Please contact support.";
}
```

---

## 🎯 Top 5 "How Did You Fix X?" Interview Defense Answers

1. **"How did you stop RAG hallucinations?"**
   > *"I set `temperature: 0.1`, enforced a strict grounding prompt (`answer ONLY from <context>`), added a `0.72` cosine similarity threshold so weak chunks trigger an instant fallback without calling the LLM, and required `[Chunk X]` citations."*

2. **"How did you improve retrieval accuracy when exact IDs/terms failed?"**
   > *"Pure vector search struggled with exact error codes and SKUs, so I tuned `RecursiveCharacterTextSplitter` to `800/150` overlap, added Hybrid Search (Vector + BM25), and used a Re-ranker on Top-20 down to Top-4."*

3. **"How did you reduce latency and LLM API costs?"**
   > *"I added SSE streaming so TTFT dropped below 1 second, used Redis Semantic Caching for repeated FAQ queries, routed simple tasks to `gpt-4o-mini` / `gemini-flash`, and capped chat history with a sliding window."*

4. **"How did you handle large PDFs and OpenAI `429` rate limits?"**
   > *"PDF uploads go directly to S3 via Presigned URLs and enqueue a BullMQ job (`202 Accepted`). Background workers run with controlled concurrency, exponential backoff retries, and a fallback provider if `429` persists."*

5. **"How did you prevent one user from seeing another company's data in RAG?"**
   > *"I isolated tenants using Pinecone namespaces and backend-injected `userId`/`tenantId` metadata filters from the verified JWT—never trusting user-supplied IDs or prompt-level rules."*
