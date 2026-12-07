# AF01. AI vs ML vs Deep Learning vs LLM (and Tokens, Context Window)

**Interview Answer (Simple):**
**AI (Artificial Intelligence)** is the broad field of making machines perform smart tasks. **ML (Machine Learning)** is a subset where models learn patterns from data instead of hardcoded rules, and **Deep Learning** uses multi-layer neural networks. **LLMs (Large Language Models)**—like GPT, Gemini, and Claude—are Transformer-based Deep Learning models trained on massive text to predict the next token. LLMs read text in **Tokens** (roughly ~4 characters or ¾ of a word) and can only process up to a fixed **Context Window** (e.g., 128K or 1M tokens) per request.

**Key Points:**
- **Hierarchy:** `AI > Machine Learning > Deep Learning > Generative AI / LLMs`.
- **Tokens:** Billing and speed depend on input + output tokens, not characters.
- **Context Window:** Maximum memory (system prompt + chat history + retrieved docs + response) in one API call.
- **Temperature (`0.0` – `2.0`):** Low temperature (`0`–`0.2`) gives deterministic/factual answers (great for JSON/code); higher (`0.7`+) gives creative text.

**Example:**
```text
"Hello world!" -> ~3 tokens
Context Window (128K tokens) = System Prompt + RAG Chunks + Chat History + Model Reply
```

**Hindi Summary:**
AI sabse bada umbrella hai, uske andar ML, phir Deep Learning, aur uske andar LLMs (GPT/Gemini/Claude) aate hain. LLMs text ko **Tokens** mein tod kar padhte hain aur har model ki ek max **Context Window** limit hoti hai.
