# AJ03. Advanced & Agentic Projects (Hospital AI, Research Agent, Legal Assistant)

**Interview Answer (Simple):**
Advanced AI projects demonstrate **LangGraph, Tool Calling, Multi-Agent Systems, and Human-in-the-Loop**:
- **Hospital AI Assistant:** Multi-tool agent (`searchDoctors`, `checkSlotAvailability`, `bookAppointment`) using **LangGraph** with **Human-in-the-Loop** confirmation before booking and strict RBAC for patient records.
- **Research Agent / Legal Document Assistant:** **Hybrid RAG (Vector + BM25) + Re-ranking** + **Multi-Agent** pipeline (Researcher gathers clauses -> Critic checks risks -> Writer drafts summary) traced in **LangSmith**.

**Key Points:**
- **Why interviewers love these:** Shows you can control non-deterministic agents with **StateGraph**, **maxIterations**, **guardrails**, and **RAGAS evaluation**.
- **Safety:** Always validate tool arguments with Zod and enforce DB authorization in backend code, never in the prompt.

**Example:**
```text
Hospital Agent (LangGraph):
User -> [Intent + Slot Tool] -> [Confirm Booking? (Human-in-the-Loop)] -> [Book DB] -> Done
```

**Hindi Summary:**
Advanced projects (Hospital AI, Research Agent, Legal Assistant) mein **LangGraph StateGraph**, **Multi-Agent collaboration**, **Hybrid RAG + Re-ranking**, aur **Human-in-the-Loop** safety dikhakar aap senior-level AI skills prove kar sakte hain.
