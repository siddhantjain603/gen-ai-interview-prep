# Expert parallelism

> **Ek line me:** Mixture-of-Experts models me alag alag 'experts' alag GPUs pe rakhna. Har token sirf kuch experts ke paas jata hai.

## Definition
A Mixture-of-Experts (MoE) layer has many expert networks, and a router picks a few (top-k) for each token. Expert parallelism places different experts on different GPUs, and tokens are sent to the right GPU and back with an all-to-all exchange. Only a small fraction of the parameters is active per token, so a MoE model has a large total size but modest compute per token.

## Hinglish me samjho
- MoE (Mixture of Experts) model me kai experts hote hain aur router har token ke liye sirf kuch (top-k) chunta hai.
- Expert parallelism me alag alag experts alag GPUs pe rakhte hain. Token ko sahi GPU tak bhejna padta hai (all-to-all communication).
- Hospital me alag specialists: har patient ko sirf 2 relevant doctors dikhao, sabko nahi. Total parameters bade, par har token pe kaam kam.

## Examples

**Example 1: Top-2 routing**
8 experts hain aur top-2 routing. Har token sirf 2 experts se guzarta hai, baaki 6 us token ke liye use nahi hote.

**Example 2: 8 GPUs**
Har GPU pe 1 expert. Token apne chune hue 2 experts ke GPUs tak jata hai aur result wapas aata hai. Agar zyada tokens ek hi expert chunein to wo GPU bottleneck ban jata hai.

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

## Sources
- [Mixtral of Experts](https://arxiv.org/abs/2401.04088) (not re-checked)
- [Switch Transformers](https://arxiv.org/abs/2101.03961) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../18-kv-aware-routing) | [Next](../20-goodput)
