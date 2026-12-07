# AX01. How Transformers and Self-Attention Work (High-Level for Interviews)

**Interview Answer (Simple):**
Modern LLMs (GPT, Gemini, Claude, Llama) are built on the **Transformer** architecture. Unlike older RNNs that read words one-by-one and forgot early context, Transformers process all tokens in parallel using **Self-Attention**—which calculates how strongly every word in a sentence relates to every other word (for example, knowing `"it"` refers to `"the server"` earlier in the paragraph). Most chat LLMs are **Decoder-only** models trained to predict the next token one step at a time (**autoregressive generation**).

**Key Points:**
- **Self-Attention (Q, K, V):** Computes relevance scores between Query, Key, and Value vectors for every token pair.
- **Positional Encoding:** Adds word-order information since attention processes tokens in parallel.
- **Encoder vs Decoder:** Encoders (BERT) are great for embeddings/classification; Decoders (GPT/Claude/Llama) generate text.
- **KV Cache:** Caches past Key/Value tensors during streaming so the model doesn't recompute the entire prompt for every new output token.

**Example:**
```text
Input: "The API failed because it timed out."
Self-Attention connects "it" <---> "The API" (high attention weight)
```

**Hindi Summary:**
Transformers **Self-Attention** use karte hain jo sentence ke har word ka doosre words se relation ek saath samajhta hai (isliye long context yaad rehta hai). Chat LLMs **Decoder-only** hote hain aur **KV Cache** ki wajah se fast streaming karte hain.
