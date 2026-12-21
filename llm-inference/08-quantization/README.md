# Quantization

> **Simple me:** Weights ko kam precision (jaise 16-bit se 4-bit) me store karna. Memory aur time bachta hai, thodi quality ja sakti hai.

## What it is
Quantization stores weights (and sometimes activations or the KV cache) with fewer bits, for example FP16 to INT8, FP8 or 4-bit. Common methods include GPTQ and AWQ, and the GGUF format used by llama.cpp.

## Why it matters
Smaller weights need less GPU memory and, because decode is memory-bound, also run faster. The cost is a possible small quality loss, which depends on the model, the method and the task.

## Interview questions

**Why does quantization speed up decode?**
Decode is limited by reading weights from memory. Fewer bits per weight means less data to read per token.

**What is the risk?**
Quality can drop, especially at 4-bit or lower or on tasks needing precise reasoning. You must measure it on your own task, not trust a general benchmark.

**Is quantizing weights the same as quantizing the KV cache?**
No. Weight quantization saves model memory. KV cache quantization saves per-request memory and lets you serve longer contexts or more users.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-kv-cache) | [Next](../09-time-to-first-token)
