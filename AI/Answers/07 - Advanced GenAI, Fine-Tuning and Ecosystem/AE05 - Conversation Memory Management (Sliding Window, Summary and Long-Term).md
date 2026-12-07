# AE05. Conversation Memory Management (Sliding Window, Summary and Long-Term)

**Interview Answer (Simple):**
Because LLMs have a fixed Context Window and charge per input token, you cannot send 500 old messages on every chat turn. Production AI apps manage **Memory** in three layers:
1. **Sliding Window (Buffer Window):** Send only the last `K` messages (e.g., last 10 turns) stored in Redis.
2. **Summary Memory:** Periodically summarize older messages into a short 5-line recap so key context isn't lost while keeping tokens small.
3. **Long-Term Episodic Memory:** Extract user preferences/facts (e.g., *"User prefers TypeScript"*) and store them in a Vector DB / PostgreSQL to retrieve across future sessions.

**Key Points:**
- **Token Budget:** Always count/estimate tokens before calling the LLM and trim oldest messages first (never drop the `system` prompt).
- **Storage:** Keep hot active session history in **Redis** and persist full chat logs in **MongoDB / PostgreSQL**.
- **Prompt Caching:** Keep static system prompts and tools at the very top of `messages` so OpenAI/Gemini/Claude **Prompt Caching** cuts input token cost by 50–90%.

**Example:**
```text
Final Prompt Sent to LLM:
[System Prompt (Cached)] + [Conversation Summary] + [Last 8 Messages] + [RAG Context] + [New User Msg]
```

**Hindi Summary:**
Har turn par poori chat history bhejne se tokens aur cost badhte hain. Isliye **Sliding Window** (last 8–10 messages), **Summary Memory** (purani chat ka summary), aur **Long-Term Memory** (user facts Vector DB/DB mein) use karte hain.
