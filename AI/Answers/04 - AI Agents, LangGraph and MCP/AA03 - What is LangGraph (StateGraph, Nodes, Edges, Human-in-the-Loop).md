# AA03. What is LangGraph (StateGraph, Nodes, Edges, Human-in-the-Loop)

**Interview Answer (Simple):**
**LangGraph** (available in JS/TS and Python) is a framework for building reliable, stateful, cyclic AI Agent workflows as a **graph** (`StateGraph`). Unlike linear LangChain chains, LangGraph supports **loops** (retries/reflection), **conditional edges** (branching based on LLM output), **persistence/checkpointing** (saving state to PostgreSQL/Redis), and **Human-in-the-Loop**—pausing execution before sensitive actions (like sending an email or refunding money) until a human approves.

**Key Points:**
- **StateGraph:** Shared typed state object passed and updated across nodes.
- **Nodes & Edges:** Nodes are JS/Python functions (LLM calls or tools); Conditional Edges route to the next node (`"needs_tool"` vs `"end"`).
- **Checkpointer:** Saves graph state per `thread_id` so conversations survive server restarts and can resume after human approval.
- **Human-in-the-Loop (`interrupt`):** Pause before high-risk tool calls, show UI confirmation, then resume cleanly.

**Example:**
```text
[Start] -> [Agent Node] --(tool needed?)--> [Tool Node] --(loop back)--> [Agent Node]
                        --(done?)---------> [End]
```

**Hindi Summary:**
LangGraph AI Agents ko ek **StateGraph** (Nodes + Conditional Edges + Loops) ki tarah chalata hai. Ismein DB checkpointing milti hai aur **Human-in-the-Loop** se aap sensitive actions (jaise payment/email) se pehle workflow pause karke user approval le sakte hain.
