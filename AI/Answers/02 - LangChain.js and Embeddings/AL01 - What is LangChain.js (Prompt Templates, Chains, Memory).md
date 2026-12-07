# AL01. What is LangChain.js (Prompt Templates, Chains, Memory)

**Interview Answer (Simple):**
**LangChain.js** is a JavaScript/TypeScript framework for building LLM-powered apps without writing repetitive glue code. It gives you reusable building blocks: **Prompt Templates** (dynamic prompts with `{variables}`), **Chains / LCEL** (piping `prompt -> model -> outputParser`), **Document Loaders**, **Retrievers**, and **Memory** (persisting chat history per `sessionId` in Redis/MongoDB). It also lets you swap models (OpenAI -> Gemini -> Claude) with minimal code changes.

**Key Points:**
- **LCEL (LangChain Expression Language):** Compose steps cleanly using `.pipe()` (e.g., `prompt.pipe(model).pipe(parser)`).
- **Model Agnostic:** Switch between `ChatOpenAI`, `ChatGoogleGenerativeAI`, and `ChatAnthropic` using one common interface.
- **Memory:** Use `RunnableWithMessageHistory` backed by Redis/PostgreSQL in production (never in-memory arrays).
- **When NOT to over-abstract:** For a single simple chat completion, direct OpenAI/Gemini SDKs are lighter and easier to debug.

**Example:**
```js
import { PromptTemplate } from "@langchain/core/prompts";
import { ChatOpenAI } from "@langchain/openai";
import { StringOutputParser } from "@langchain/core/output_parsers";

const chain = PromptTemplate.fromTemplate("Explain {topic} simply.")
  .pipe(new ChatOpenAI({ model: "gpt-4o-mini" }))
  .pipe(new StringOutputParser());

const answer = await chain.invoke({ topic: "Docker Layers" });
```

**Hindi Summary:**
LangChain.js ek JS/TS framework hai jo Prompt Templates, Chains (`.pipe()`), Document Loaders, Retrievers aur Memory ko ek clean interface mein deta hai—jisse OpenAI, Gemini ya Claude ke beech switch karna aasaan hota hai.
