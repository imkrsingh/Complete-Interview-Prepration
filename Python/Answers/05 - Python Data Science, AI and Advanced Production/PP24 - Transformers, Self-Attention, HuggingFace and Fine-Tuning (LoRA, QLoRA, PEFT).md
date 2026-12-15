# PP24. Transformers, Self-Attention, HuggingFace and Fine-Tuning (LoRA, QLoRA, PEFT)

**Interview Answer (Simple):**
Modern LLMs are built on the **Transformer** architecture, whose core innovation is **Self-Attention**—allowing every token in a sequence to weigh its relevance to every other token in parallel (unlike sequential RNNs/LSTMs). In Python, the **HuggingFace `transformers`** library provides pre-trained tokenizers and models (`AutoModelForCausalLM`). Because full fine-tuning of a 7B+ parameter LLM requires massive GPU VRAM, engineers use **PEFT** (**Parameter-Efficient Fine-Tuning**) techniques like **LoRA** (freezing base weights and training tiny low-rank adapter matrices $A \cdot B$) and **QLoRA** (loading the frozen base model in 4-bit NormalFloat quantization + training LoRA adapters on a single consumer GPU).

**Key Points:**
- **Self-Attention Formula:** $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ — computes Query-Key similarity to weight Value vectors.
- **Fine-Tuning vs RAG:** Use **RAG** to inject fresh/private *knowledge*; use **Fine-Tuning (LoRA/SFT)** to teach a specific *style, format, or domain behavior*.
- **LoRA & QLoRA (`peft` + `bitsandbytes`):** Reduces trainable parameters by >99% and cuts VRAM from ~28 GB (FP32) or ~14 GB (FP16) down to ~6 GB (4-bit QLoRA) for a 7B model.
- **HuggingFace Ecosystem:** `transformers` (models/tokenizers), `datasets` (data loading), `accelerate` (multi-GPU), and `trl` (`SFTTrainer`, DPO).

**Example:**
```python
# HuggingFace + PEFT LoRA configuration pattern (pip install transformers peft)
# from transformers import AutoModelForCausalLM, AutoTokenizer
# from peft import LoraConfig, get_peft_model
#
# model_id = "meta-llama/Llama-3.1-8B-Instruct"
# model = AutoModelForCausalLM.from_pretrained(model_id, load_in_4bit=True, device_map="auto")
# lora_cfg = LoraConfig(
#     r=16,                          # Rank of low-rank matrices
#     lora_alpha=32,
#     target_modules=["q_proj", "v_proj"],
#     lora_dropout=0.05,
#     task_type="CAUSAL_LM",
# )
# peft_model = get_peft_model(model, lora_cfg)
# peft_model.print_trainable_parameters()  # ~0.1% - 1% of total params!

# Runnable attention-weight intuition (dot product similarity + softmax)
import math

q = [1.0, 0.0]
keys = [[1.0, 0.0], [0.0, 1.0]]
scores = [sum(qi * ki for qi, ki in zip(q, k)) / math.sqrt(len(q)) for k in keys]
exp_s = [math.exp(s) for s in scores]
weights = [round(e / sum(exp_s), 3) for e in exp_s]
print("Attention weights:", weights)  # [0.67, 0.33]
```

**Hindi Summary:**
Transformers ka core **Self-Attention** hai jo saare tokens ko parallel process karta hai. Poora LLM fine-tune karne mein bahut GPU lagta hai, isliye **LoRA / QLoRA (PEFT)** use karte hain—base weights freeze rakh kar sirf chhote adapter layers train karte hain. Knowledge ke liye RAG aur style/behavior ke liye Fine-tuning best hai.