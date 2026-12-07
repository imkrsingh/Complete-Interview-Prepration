# AE06. AI Guardrails, LLM-as-a-Judge and Model Routing

**Interview Answer (Simple):**
In production AI, you can't manually review every response. Three patterns keep quality high and costs low:
- **Guardrails:** Fast pre- and post-checks (regex, Moderation API, or small classifier models) that block toxic content, PII leaks, off-topic questions, or prompt injections before/after the main LLM runs.
- **LLM-as-a-Judge:** Using a strong model (like GPT-4o or Gemini Pro) offline in CI/CD to score your app's answers against a golden dataset for accuracy, tone, and groundedness.
- **Model Routing:** A lightweight router sends simple queries to a fast, cheap model (`gpt-4o-mini` / `gemini-flash`) and routes only complex coding/reasoning queries to an expensive flagship model.

**Key Points:**
- **Input Guardrail:** Reject off-topic or jailbreak prompts early (saves flagship LLM cost).
- **Output Guardrail:** Validate JSON schema (Zod), strip PII, and verify citations exist.
- **Model Routing Win:** Typically cuts LLM API costs by **60–75%** with zero drop in user satisfaction.

**Example:**
```text
User Prompt -> [Input Guardrail] -> [Router]
                                      ├── Simple FAQ     -> Mini/Flash Model ($0.10/1M)
                                      └── Complex Debug  -> Pro/Flagship Model
                                  -> [Output Guardrail (Zod / PII)] -> User
```

**Hindi Summary:**
**Guardrails** unsafe/off-topic prompts aur PII leaks rokte hain, **LLM-as-a-Judge** CI/CD mein answers ki quality automatically score karta hai, aur **Model Routing** simple queries ko saste mini/flash model par bhej kar 60–75% cost bachata hai.
