# AF05. Function Calling (Tool Calling) and Structured JSON Output

**Interview Answer (Simple):**
**Function Calling (Tool Calling)** lets you give an LLM a list of your backend functions (with JSON schemas)—like `getOrderStatus(orderId)` or `searchProducts(query)`. Instead of guessing or hallucinating data, the LLM replies with a structured request to call your function; your Node.js backend runs the real DB/API query and feeds the result back to the LLM to form the final answer. **Structured Output** forces the LLM to reply strictly matching a JSON Schema (e.g., via Zod), eliminating broken `JSON.parse()` errors.

**Key Points:**
- **LLM doesn't execute the function:** The LLM only *decides* which tool and arguments to call; your backend safely executes it.
- **Structured Outputs:** Use `response_format` with JSON Schema / Zod (`zodResponseFormat`) when building Resume Parsers, Extractors, or UI generators.
- **Why it matters:** Bridges natural language with real databases, payment APIs, and internal microservices.

**Example:**
```js
const tools = [{
  type: "function",
  function: {
    name: "getOrderStatus",
    description: "Fetch order status from DB",
    parameters: {
      type: "object",
      properties: { orderId: { type: "string" } },
      required: ["orderId"]
    }
  }
}];
```

**Hindi Summary:**
Function Calling mein LLM ko backend tools ka schema dete hain—LLM decide karta hai kaunsa tool call karna hai, aur Node.js backend DB/API chalakar result wapas LLM ko deta hai. Structured Output se LLM strictly valid JSON return karta hai.
