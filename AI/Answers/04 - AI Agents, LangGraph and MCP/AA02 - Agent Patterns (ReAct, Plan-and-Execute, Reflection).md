# AA02. Agent Patterns (ReAct, Plan-and-Execute, Reflection)

**Interview Answer (Simple):**
Three core design patterns power modern AI Agents:
1. **ReAct (Reason + Act):** The agent alternates between **Thought** ("I need user's order ID"), **Action** (calls tool), and **Observation** (reads tool result) step-by-step.
2. **Plan-and-Execute:** A planner LLM first creates a full multi-step checklist, and cheaper/faster worker calls execute each step—great for complex tasks.
3. **Reflection (Self-Critique):** A critic step (or second LLM) reviews the agent's draft code/answer for bugs or missing rules and loops back to fix it before returning to the user.

**Key Points:**
- **ReAct:** Simple and adaptive, but every step requires a full LLM round-trip.
- **Plan-and-Execute:** Reduces calls to expensive reasoning models by delegating execution steps to smaller models.
- **Reflection:** Boosts code/SQL/writing quality dramatically by catching errors before the user sees them.

**Example:**
```text
ReAct Loop:
Thought -> Action (searchDB) -> Observation (3 rows) -> Thought -> Final Answer
```

**Hindi Summary:**
**ReAct** mein agent har step par soch kar tool chalata hai; **Plan-and-Execute** mein pehle poora plan banta hai phir execute hota hai; **Reflection** mein agent apna hi output check karke improve karta hai.
