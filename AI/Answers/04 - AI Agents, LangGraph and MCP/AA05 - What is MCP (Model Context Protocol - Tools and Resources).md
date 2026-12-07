# AA05. What is MCP (Model Context Protocol - Tools and Resources)

**Interview Answer (Simple):**
**MCP (Model Context Protocol)** is an open standard (like "USB-C for AI") that standardizes how AI apps and agents connect to external tools, databases, and data sources. Instead of writing custom tool wrappers separately for Claude, Cursor, and your own Node.js agent, you expose one **MCP Server** offering **Tools** (actions like `query_db`, `create_jira_ticket`), **Resources** (read-only files/schemas), and **Prompts**—and any **MCP Client** can plug in and use it immediately.

**Key Points:**
- **Solves N×M Integration Problem:** Build an MCP Server once, reuse it across any MCP-compatible AI client or agent.
- **3 Core Primitives:** **Tools** (model-invoked actions), **Resources** (app/user-selected read data), **Prompts** (reusable prompt templates).
- **Transports:** Local `stdio` (CLI tools/IDEs) or remote `Streamable HTTP / SSE` (cloud microservices with OAuth/JWT).

**Example:**
```text
[Any AI Agent / IDE (MCP Client)]
        │  (Standard MCP Protocol)
        ▼
[Your MCP Server (Node.js / Python)]
  ├── Tool: run_sql_query()
  ├── Tool: fetch_stripe_invoice()
  └── Resource: db://schema/orders
```

**Hindi Summary:**
MCP (Model Context Protocol) AI ke liye ek universal connector ("USB-C") hai. Ek baar **MCP Server** (Tools + Resources) bana dein, toh koi bhi AI agent ya IDE bina custom glue code ke usse connect ho sakta hai.
