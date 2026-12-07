# AA04. Multi-Agent Systems and Frameworks (LangGraph, CrewAI)

**Interview Answer (Simple):**
When a single agent gets overloaded with 20+ tools and huge instructions, accuracy drops. A **Multi-Agent System** splits work across specialized agents—for example, a **Researcher Agent**, a **Coder Agent**, and a **Reviewer Agent**—coordinated by a **Supervisor Agent** (or passing tasks in a pipeline). **LangGraph** (JS/Python) is preferred for production control and custom state graphs, while **CrewAI** / **Pydantic AI** (Python) are popular for role-based agent teams and type-safe agent outputs.

**Key Points:**
- **Why Multi-Agent?** Smaller, focused system prompts and 3–5 tools per agent drastically reduce confusion and errors.
- **Supervisor Pattern:** One router agent delegates subtasks to specialist sub-agents and merges their results.
- **LangGraph vs CrewAI:** LangGraph gives fine-grained engineering control (state, loops, HITL); CrewAI is fast for role-based prototypes.

**Example:**
```text
User Query -> [Supervisor Agent]
                ├──> [Research Agent] (Web/RAG)
                ├──> [SQL Agent]      (DB Queries)
                └──> [Writer Agent]   (Final Report)
```

**Hindi Summary:**
Ek hi agent ko 20 tools dene ke bajay **Multi-Agent System** mein alag-alag specialist agents (Researcher, Coder, Reviewer) banate hain jinhe ek Supervisor coordinate karta hai. Production control ke liye LangGraph aur quick role-based teams ke liye CrewAI use hota hai.
