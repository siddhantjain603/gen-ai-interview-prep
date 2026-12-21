# Expert parallelism

> **Simple me:** Mixture-of-Experts models me alag alag 'experts' alag GPUs pe rakhna. Har token sirf kuch experts ke paas jata hai.

## What it is
A Mixture-of-Experts (MoE) layer has many expert networks, and a router picks a few (top-k) for each token. Expert parallelism places different experts on different GPUs, and tokens are sent to the right GPU and back with an all-to-all exchange. Only a small fraction of the parameters is active per token, so a MoE model has a large total size but modest compute per token.

## Why it matters
MoE models give large-model quality at a lower compute cost, but all experts must still sit in memory, and serving needs communication and load balancing.

## Interview questions

**What is the main difficulty in serving MoE models?**
All-to-all communication between GPUs and load imbalance: if many tokens pick the same experts, those GPUs become the bottleneck.

**Total parameters vs active parameters?**
Total is every expert in memory. Active is what one token actually uses. Memory follows the total, compute per token follows the active part.

**How is it different from tensor parallelism?**
Tensor parallelism splits every layer's matrices across GPUs. Expert parallelism splits whole experts across GPUs.

## Connection to my projects
P2: the gpt-oss models behind the Groq fallback chain are MoE models.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../18-kv-aware-routing) | [Next](../20-goodput)
