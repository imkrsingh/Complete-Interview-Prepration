# PP19. Python AI Engineering (OpenAI, Gemini, LangChain Python and FastAPI Streaming)

**Interview Answer (Simple):**
Modern Python AI engineering combines LLM SDKs (**OpenAI** and **Google Gemini** `google-genai`), orchestration frameworks (**LangChain**), and async web backends (**FastAPI**) to build responsive, production-grade AI apps. Because LLM responses can take several seconds to complete, production APIs use **Server-Sent Events (SSE)** via FastAPI's `StreamingResponse` and async SDK clients (`AsyncOpenAI`, `client.aio`) to stream tokens to the client in real time—drastically reducing **Time To First Token (TTFT)** without blocking the event loop.

**Key Points:**
- **Official SDKs vs LangChain:** Use official SDKs (`openai`, `google-genai`) for direct, lightweight calls, structured outputs, and minimal overhead; use **LangChain** (`langchain-core`, `langgraph`) when you need composable chains/LCEL, multi-provider swapping, RAG pipelines, or stateful agent workflows.
- **Structured Outputs:** Always enforce JSON schemas (via Pydantic `response_format` / `response_schema`) when LLMs feed downstream code, instead of fragile regex parsing.
- **FastAPI Async Streaming (SSE):** Use an `async` generator yielding `data: <chunk>\n\n` wrapped in `StreamingResponse(..., media_type="text/event-stream")` so Nginx/proxies don't buffer and the UI renders token-by-token.
- **Production Reliability:** Never use synchronous SDK calls inside `async def` routes (it blocks Uvicorn's event loop); always configure timeouts, retries with exponential backoff, rate limiting, and token/cost logging.

**Example:**
```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
# Official async clients:
# from openai import AsyncOpenAI
# from google import genai

app = FastAPI()

class ChatRequest(BaseModel):
    prompt: str

# --- 1. Async generator for FastAPI SSE Streaming ---
async def stream_llm_tokens(prompt: str):
    # Example with OpenAI Async Client:
    # client = AsyncOpenAI()
    # stream = await client.chat.completions.create(
    #     model="gpt-4o-mini",
    #     messages=[{"role": "user", "content": prompt}],
    #     stream=True,
    # )
    # async for chunk in stream:
    #     delta = chunk.choices[0].delta.content
    #     if delta:
    #         yield f"data: {delta}\n\n"

    # Example with Google Gemini SDK (google-genai):
    # client = genai.Client()
    # async for chunk in await client.aio.models.generate_content_stream(
    #     model="gemini-2.5-flash",
    #     contents=prompt,
    # ):
    #     if chunk.text:
    #         yield f"data: {chunk.text}\n\n"

    # Simulated async token stream for local verification:
    import asyncio
    for token in f"Echoing response for: {prompt}".split():
        await asyncio.sleep(0.05)
        yield f"data: {token} \n\n"
    yield "data: [DONE]\n\n"

@app.post("/chat/stream")
async def chat_stream(req: ChatRequest):
    return StreamingResponse(
        stream_llm_tokens(req.prompt),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

**Hindi Summary:**
Python AI engineering mein direct LLM calls ke liye **OpenAI** aur **Google Gemini (`google-genai`)** SDKs use hote hain, jabki complex RAG ya multi-step agent workflows ke liye **LangChain / LangGraph** kaam aata hai. User experience fast rakhne ke liye FastAPI mein synchronous calls ki jagah async clients + `StreamingResponse` (`text/event-stream`) se tokens ko real-time stream kiya jaata hai, saath hi Pydantic se structured JSON outputs aur proper timeouts/retries lagaye jaate hain.
