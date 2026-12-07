# AF02. Prompt Engineering (Zero-Shot, Few-Shot, Chain of Thought)

**Interview Answer (Simple):**
**Prompt Engineering** is designing clear instructions so an LLM returns accurate, consistent output. **Zero-Shot** means asking the model directly with no examples. **Few-Shot** gives 2–5 input/output examples inside the prompt so the model copies the exact format and tone. **Chain of Thought (CoT)** asks the model to reason step-by-step before giving the final answer—dramatically improving accuracy on math, logic, and complex debugging tasks.

**Key Points:**
- **System vs User Prompt:** Put permanent role, rules, and output format in the `system` prompt; put dynamic input in the `user` prompt.
- **Zero-Shot:** Fast and cheap for simple tasks (summarization, translation).
- **Few-Shot:** Best for classification, custom formatting, and edge-case consistency.
- **Chain of Thought (CoT):** Add `"Think step by step before answering"` or use reasoning models for multi-step logic.

**Example:**
```text
System: Classify support tickets into [BILLING, BUG, FEATURE]. Return only the label.
User (Few-Shot):
"Card charged twice" -> BILLING
"Login button throws 500" -> BUG
"Invoice PDF not downloading" ->
```

**Hindi Summary:**
Zero-Shot mein bina example ke poochte hain, Few-Shot mein 2–3 examples dekar format fix karte hain, aur Chain of Thought (CoT) mein model se step-by-step sochne ko kehte hain taaki complex logic mein galti kam ho.
