# AE01. Prompting vs RAG vs Fine-Tuning (and LoRA / QLoRA)

**Interview Answer (Simple):**
This is one of the most common AI interview questions:
- **Prompt Engineering:** Best first step—fast, free to iterate, great for tone and simple instructions.
- **RAG:** Best when the model needs **new, private, or frequently changing facts** (company docs, live DB data, PDFs).
- **Fine-Tuning:** Best when you want to teach the model a **consistent style, domain format, or specialized task** (e.g., medical coding, custom SQL dialect) and reduce long prompt token costs. **LoRA / QLoRA** lets you fine-tune huge LLMs cheaply by training only tiny adapter weights instead of all billions of parameters.

**Key Points:**
- **Golden Rule:** Never fine-tune to inject facts—models still hallucinate; use **RAG** for facts.
- **Order of Optimization:** `Prompting -> Few-Shot -> RAG -> Fine-Tuning (last resort)`.
- **LoRA / QLoRA:** Freezes base weights and trains small low-rank matrices (QLoRA uses 4-bit quantization to fit on a single GPU).

**Example:**
```text
Need up-to-date company docs / PDFs?  -> RAG
Need strict JSON / custom tone / task? -> Few-Shot or Fine-Tuning (LoRA)
Need both?                             -> Fine-tuned model + RAG
```

**Hindi Summary:**
Naye ya badalte facts (PDFs, DB) ke liye **RAG** use karte hain. Model ka style, format ya specific domain skill improve karne ke liye **Fine-Tuning** karte hain—aur **LoRA/QLoRA** se yeh bahut kam GPU memory mein ho jaata hai.
