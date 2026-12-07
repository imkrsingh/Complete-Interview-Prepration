# AX02. LLM Decoding Parameters (temperature, top_p, top_k, max_tokens, seed)

**Interview Answer (Simple):**
When an LLM generates the next token, it outputs probabilities for every word in its vocabulary. **Decoding parameters** control how it picks from those probabilities:
- **`temperature` (`0`–`2`):** Controls randomness. `0`–`0.2` picks the highest-probability tokens (best for code/SQL/JSON); `0.7`–`1.0` gives creative variety.
- **`top_p` (Nucleus Sampling):** Picks only from the smallest set of top tokens whose cumulative probability reaches `p` (e.g., `0.9`).
- **`top_k`:** Restricts choice to the top `k` most likely tokens.
- **`max_tokens`:** Hard cap on response length (prevents runaway token bills).

**Key Points:**
- **Rule of Thumb:** Tune **either** `temperature` **or** `top_p`, not both aggressively at the same time.
- **`frequency_penalty` / `presence_penalty`:** Discourages the model from repeating the same words or phrases.
- **`seed`:** Helps make outputs more reproducible during automated testing/debugging.

**Example:**
```js
await openai.chat.completions.create({
  model: "gpt-4o-mini",
  temperature: 0.1,  // deterministic for JSON/RAG
  max_tokens: 500,   // cost guard
  messages
});
```

**Hindi Summary:**
`temperature` randomness control karta hai (`0`–`0.2` factual/JSON ke liye, `0.7+` creative ke liye). `top_p` aur `top_k` candidate tokens filter karte hain, aur `max_tokens` output length + bill ko limit karta hai.
