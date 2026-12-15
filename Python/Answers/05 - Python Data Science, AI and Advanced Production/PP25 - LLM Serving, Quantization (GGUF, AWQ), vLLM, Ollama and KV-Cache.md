# PP25. LLM Serving, Quantization (GGUF, AWQ), vLLM, Ollama and KV-Cache

**Interview Answer (Simple):**
Serving LLMs in production is memory-bandwidth bound during token-by-token autoregressive generation. To speed this up and fit large models on fewer GPUs, engineers use **Quantization**—reducing weights from 16-bit (`FP16`/`BF16`) to 8-bit or 4-bit (**AWQ**, **GPTQ**, **bitsandbytes** for GPUs; **GGUF** via `llama.cpp` for CPU/Apple Silicon/hybrid). During inference, **KV-Cache** stores past Key/Value attention tensors so earlier tokens aren't recomputed at every step. Production servers like **vLLM** (using **PagedAttention** and continuous batching) and **TGI** deliver 10x+ higher throughput than naive HuggingFace `.generate()`, while **Ollama** makes local open-weight model serving effortless.

**Key Points:**
- **KV-Cache:** Avoids $O(n^2)$ recomputation during decoding by caching Keys and Values of previous tokens—this is why long context windows consume large GPU VRAM.
- **vLLM & PagedAttention:** Eliminates KV-cache memory fragmentation (inspired by OS virtual memory paging) and uses **continuous batching** to maximize GPU utilization.
- **Quantization Formats:** `GGUF` (CPU/local via `llama.cpp`/Ollama), `AWQ` / `GPTQ` (fast 4-bit GPU serving with vLLM).
- **OpenAI-Compatible Serving:** Both `vLLM` and `Ollama` expose an OpenAI-compatible `/v1/chat/completions` API, so your Python `openai` SDK works with zero code rewrite.

**Example:**
```python
# Calling local Ollama or production vLLM using the standard OpenAI Python SDK
# Start vLLM:   vllm serve Qwen/Qwen2.5-7B-Instruct --quantization awq
# Start Ollama: ollama run llama3.2

# from openai import OpenAI
# client = OpenAI(
#     base_url="http://localhost:8000/v1",  # 8000 for vLLM, 11434/v1 for Ollama
#     api_key="not-needed",
# )
# resp = client.chat.completions.create(
#     model="Qwen/Qwen2.5-7B-Instruct",
#     messages=[{"role": "user", "content": "Explain PagedAttention in 1 line"}],
# )
# print(resp.choices[0].message.content)

# Quick VRAM estimation formula for model weights:
# VRAM (GB) ≈ (Params_in_Billions * Bits_per_Weight) / 8
params_b = 7
print("FP16 weights GB:", (params_b * 16) / 8)  # 14.0 GB
print("4-bit weights GB:", (params_b * 4) / 8)  # 3.5 GB
```

**Hindi Summary:**
LLM serving fast karne ke liye **KV-Cache** (purane tokens recompute nahi hote) aur **Quantization** (16-bit se 4-bit `AWQ`/`GGUF` mein VRAM kam karna) use hota hai. Production mein **vLLM (PagedAttention + continuous batching)** aur local testing ke liye **Ollama** sabse popular hain.