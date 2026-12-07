# AL03. What are Embeddings (OpenAI, Gemini, HuggingFace)

**Interview Answer (Simple):**
An **Embedding** is a numerical array (vector)—for example, 1536 numbers—that represents the **semantic meaning** of a piece of text. Unlike keyword search (which fails if the user searches `"car"` and the doc says `"automobile"`), embeddings place texts with similar meanings close together in vector space. Popular embedding models include **OpenAI (`text-embedding-3-small`)**, **Gemini (`text-embedding-004`)**, and open-source **HuggingFace (`all-MiniLM-L6-v2`, `bge-small`)**.

**Key Points:**
- **Semantic Search:** Captures meaning and synonyms, not just exact keyword matches.
- **Golden Rule:** You **must** use the exact same embedding model for indexing documents AND embedding user queries (cannot mix OpenAI and HuggingFace vectors in the same index).
- **Dimensions:** `text-embedding-3-small` outputs 1536 floats; smaller dimensions save RAM/storage and speed up search.

**Example:**
```js
import { OpenAIEmbeddings } from "@langchain/openai";

const embeddings = new OpenAIEmbeddings({ model: "text-embedding-3-small" });
const vector = await embeddings.embedQuery("How to reset my password?");
// -> [0.012, -0.044, ...] (1536 numbers)
```

**Hindi Summary:**
Embedding kisi text ke meaning ko numbers ki list (vector) mein convert karta hai. Isse synonyms aur intent match hote hain (sirf exact words nahi). Dhyaan rakhein: documents aur user query dono ke liye same embedding model use karna zaroori hai.
