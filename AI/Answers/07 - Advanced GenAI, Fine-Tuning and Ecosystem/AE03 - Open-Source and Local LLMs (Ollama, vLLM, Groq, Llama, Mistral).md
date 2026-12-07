# AE03. Open-Source and Local LLMs (Ollama, vLLM, Groq, Llama, Mistral)

**Interview Answer (Simple):**
Not every company can send sensitive data to OpenAI or pay per-token API bills forever. **Open-Source LLMs** (like **Llama 3**, **Mistral**, **Qwen**, **DeepSeek**) can be run privately or via ultra-fast hosted inference:
- **Ollama:** Easiest way to run open-source LLMs locally on your laptop or dev server (`ollama run llama3`).
- **vLLM / TGI:** High-throughput production inference engine using **PagedAttention** to serve concurrent users on cloud GPUs.
- **Groq / Together AI:** Hosted open-source LLM APIs with OpenAI-compatible endpoints and ultra-fast token speeds.

**Key Points:**
- **Why Open-Source?** Data privacy (healthcare/finance/on-prem), zero per-token API lock-in, and full control over model versions.
- **OpenAI-Compatible API:** Ollama and vLLM expose `/v1/chat/completions`, so your Node.js OpenAI SDK works by just changing `baseURL`.
- **Trade-off:** Self-hosting GPUs has fixed infra cost and ops overhead; APIs are cheaper at low/spiky traffic.

**Example:**
```js
import OpenAI from "openai";
// Talk to local Ollama using the exact same OpenAI SDK
const ollama = new OpenAI({ baseURL: "http://localhost:11434/v1", apiKey: "ollama" });
```

**Hindi Summary:**
Data privacy ya cost bachane ke liye **Llama/Mistral/Qwen** jaise open-source LLMs use karte hain: local dev ke liye **Ollama**, production GPU serving ke liye **vLLM**, aur fast hosted API ke liye **Groq** popular hain.
