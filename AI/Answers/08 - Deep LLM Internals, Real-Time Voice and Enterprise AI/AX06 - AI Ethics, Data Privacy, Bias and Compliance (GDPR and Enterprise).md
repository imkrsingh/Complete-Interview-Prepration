# AX06. AI Ethics, Data Privacy, Bias and Compliance (GDPR and Enterprise)

**Interview Answer (Simple):**
In enterprise AI interviews, you are expected to know how to ship AI responsibly and legally:
- **Data Privacy (Zero Data Retention):** Enterprise OpenAI/Gemini/Azure/Bedrock agreements ensure your customer prompts are **never used to train public models**.
- **PII & GDPR ("Right to be Forgotten"):** Mask sensitive PII before logging, and design your Vector DB with `userId` metadata so deleting a user's account also deletes their embeddings (`deleteMany({ filter: { userId } })`).
- **Bias & Transparency:** Clearly label AI-generated outputs, avoid using LLMs for unverified automated hiring/credit rejections without human review, and keep audit logs for high-stakes decisions.

**Key Points:**
- **Model Training Opt-out:** Paid API tiers (OpenAI API, Gemini API, Azure OpenAI, AWS Bedrock) do not train on your API data by default.
- **GDPR Deletion in RAG:** Must delete from **both** primary DB (PostgreSQL/MongoDB) **and** Vector DB (Pinecone/Qdrant).
- **Human Oversight:** High-risk domains (healthcare, finance, legal) require Human-in-the-Loop review.

**Example:**
```js
// GDPR User Deletion: Clean both Primary DB and Vector DB
await db.users.deleteOne({ _id: userId });
await pineconeIndex.namespace(userId).deleteAll();
```

**Hindi Summary:**
Enterprise AI mein **Zero Data Retention** (API data training mein use na ho), **PII masking**, **GDPR deletion** (SQL/MongoDB ke saath Vector DB se bhi embeddings delete karna), aur high-risk cases mein **Human-in-the-Loop** zaroori hota hai.
