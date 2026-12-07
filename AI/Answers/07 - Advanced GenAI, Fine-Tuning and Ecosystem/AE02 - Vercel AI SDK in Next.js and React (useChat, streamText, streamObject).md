# AE02. Vercel AI SDK in Next.js and React (useChat, streamText, streamObject)

**Interview Answer (Simple):**
In modern **Next.js / React + Node.js** apps, **Vercel AI SDK (`ai`)** is the standard library for building AI UIs without writing manual SSE boilerplate. On the backend, **`streamText()`** streams tokens from OpenAI, Gemini, or Claude cleanly, and **`streamObject()`** streams validated Zod JSON objects. On the React frontend, the **`useChat()`** hook automatically manages messages state, loading state, streaming updates, aborting requests, and tool-call UI rendering.

**Key Points:**
- **Provider Agnostic:** Swap `@ai-sdk/openai`, `@ai-sdk/google`, or `@ai-sdk/anthropic` with a 1-line change.
- **`useChat()` Hook:** Gives `messages`, `input`, `handleInputChange`, `handleSubmit`, `isLoading`, and `stop()` out of the box.
- **`streamObject()`:** Streams partial JSON safely to render live UI cards as the LLM generates fields.

**Example:**
```ts
// Next.js Route Handler (app/api/chat/route.ts)
import { streamText } from "ai";
import { openai } from "@ai-sdk/openai";

export async function POST(req: Request) {
  const { messages } = await req.json();
  const result = streamText({ model: openai("gpt-4o-mini"), messages });
  return result.toDataStreamResponse();
}
```

**Hindi Summary:**
Next.js aur React mein manual SSE likhne ke bajay **Vercel AI SDK** use karte hain: backend par `streamText()` / `streamObject()` aur frontend par `useChat()` hook milta hai jo streaming, state aur stop button sab khud handle karta hai.
