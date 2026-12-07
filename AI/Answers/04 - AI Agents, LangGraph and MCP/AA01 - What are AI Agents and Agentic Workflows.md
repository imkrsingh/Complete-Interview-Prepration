# AA01. What are AI Agents and Agentic Workflows

**Interview Answer (Simple):**
A regular LLM call is a single step (`Prompt -> Response`), and a fixed Chain follows hardcoded steps. An **AI Agent** uses an LLM as a reasoning brain inside a loop—it can **plan**, **choose tools** (Calculator, Web Search, SQL DB, APIs), **observe tool outputs**, **remember state**, and decide what to do next until the goal is achieved. In short: workflows follow fixed code paths; agents dynamically decide their own steps.

**Key Points:**
- **4 Core Components of an Agent:** LLM (Brain), Tools (Actions), Memory (Short-term state + Long-term vector memory), and Planning/Control Loop.
- **Stop Condition:** Always set `maxIterations` (e.g., 10 steps) so an agent never gets stuck in an infinite tool-calling loop burning tokens.
- **When to use Agents vs Workflows:** Use deterministic workflows for predictable tasks (cheaper, faster); use Agents only when the path depends on dynamic results.

**Example:**
```text
User: "Check my last order and email me if it's delayed."
Agent Loop:
1. Call getOrders(userId) -> sees Order #99 delayed
2. Call sendEmail(to, "Order #99 delayed") -> success
3. Reply to user: "Done! Email sent."
```

**Hindi Summary:**
Normal LLM sirf ek baar reply karta hai, jabki **AI Agent** loop mein sochta hai, tools (Search, DB, API) use karta hai, result dekh kar agla step decide karta hai, aur goal poora hone par rukta hai. Infinite loop se bachne ke liye `maxIterations` zaroor lagate hain.
