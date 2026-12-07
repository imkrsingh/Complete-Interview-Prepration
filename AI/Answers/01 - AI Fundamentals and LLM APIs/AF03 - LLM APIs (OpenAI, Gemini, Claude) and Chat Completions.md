# AF03. LLM APIs (OpenAI, Gemini, Claude) and Chat Completions

**Interview Answer (Simple):**
In MERN/Node.js apps, you don't train LLMs from scratch—you call hosted **LLM APIs** like **OpenAI (GPT-4o / o-series)**, **Google Gemini**, or **Anthropic Claude** over HTTPS using their official SDKs. Because LLM APIs are **stateless**, your backend must store conversation history (in MongoDB, PostgreSQL, or Redis) and send the relevant `messages` array (`system`, `user`, `assistant`) on every turn.

**Key Points:**
- **Stateless APIs:** The model remembers nothing between requests unless you pass prior messages.
- **Roles:** `system` (behavior/rules), `user` (human input), `assistant` (previous AI replies), `tool` (function results).
- **Model Routing:** Use fast, cheap models (e.g., `gpt-4o-mini`, `gemini-2.5-flash`) for simple tasks and larger models only for complex reasoning.
- **Never expose API keys in React:** Always call LLM APIs from your Node.js/Next.js backend, never from browser JS.

**Example:**
```js
import OpenAI from "openai";
const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const res = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [
    { role: "system", content: "You are a helpful Node.js tutor." },
    { role: "user", content: "Explain Event Loop in 2 lines." }
  ]
});
```

**Hindi Summary:**
Node.js apps mein OpenAI, Gemini ya Claude ke APIs use karte hain. LLM APIs stateless hoti hain, isliye chat history DB/Redis mein save karke har request ke saath bhejni padti hai—aur API keys hamesha backend par rakhte hain.
