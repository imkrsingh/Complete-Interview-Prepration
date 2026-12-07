# AJ01. Beginner AI Projects (Resume Analyzer, Interview Coach, FAQ Bot)

**Interview Answer (Simple):**
Beginner AI projects prove you can integrate **LLM APIs, Structured Outputs, Streaming, and Prompt Engineering** inside a real MERN/Next.js app:
- **AI Resume Analyzer:** Upload PDF -> extract text -> call LLM with a **Zod JSON Schema** to return ATS score, missing skills, and bullet rewrites.
- **AI Interview Coach:** Role-based system prompt + **SSE Streaming** + conversation history saved in MongoDB/PostgreSQL.
- **FAQ Support Bot:** LangChain.js prompt templates + lightweight knowledge base lookup with fallback to human support.

**Key Points:**
- **Interview Talking Point:** Highlight **Structured JSON Output** (no broken `JSON.parse`), **SSE Streaming**, and **API key security** on the backend.
- **Cost & Abuse Control:** Add Redis rate limiting (`10 requests/min/IP`) so nobody drains your OpenAI/Gemini credits.

**Example:**
```text
Beginner Stack: Next.js/React -> Node.js/Express -> OpenAI/Gemini SDK (JSON Schema + SSE) -> MongoDB
```

**Hindi Summary:**
Beginner AI projects (Resume Analyzer, Interview Coach, FAQ Bot) mein **Structured JSON Output**, **SSE Streaming**, backend par safe API key handling, aur Redis rate limiting dikhana sabse impactful hota hai.
