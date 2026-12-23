# KV cache

> **Ek line me:** Pehle tokens ke key/value tensors store karke rakhte hain, taaki har naye token pe sab kuch dobara compute na karna pade.

## Definition
In attention every token produces a key and a value vector. For generation, the keys and values of all earlier tokens are stored (the KV cache) so each new token only computes its own and attends to the stored ones. Rough size: 2 x layers x KV heads x head dimension x sequence length x bytes per value, per request.

## Hinglish me samjho
- Attention me har token ke liye key aur value tensors bante hain. Pichhle tokens ke ye kabhi badalte nahi.
- To unhe store kar lo (KV cache), aur naye token ke liye sirf uska apna K aur V banao. Class notes jaise: har baar poori kitaab dobara padhne ki jagah notes dekh lo.
- Dikkat memory ki hai: cache context aur users ke saath badhta hai, aur aksar batch size ko wahi rokta hai.

## Examples

**Example 1: Bina cache vs cache ke saath**
Prompt me 100 tokens hain aur tum 101va token bana rahe ho. Bina cache ke 100 tokens ke K, V dobara compute honge. Cache ke saath sirf 1 naya token compute hoga.

**Example 2: Memory ka andaza (ek example model)**
32 layers, 8 KV heads, head dimension 128, FP16. Per token = 2 x 32 x 8 x 128 x 2 bytes = 128 KB. 4,096 tokens ke ek request ka cache = 128 KB x 4096 = 512 MB. 20 users = lagbhag 10 GB.

## Why it matters
Without it each step would recompute the whole sequence. With it, memory becomes the issue: the cache grows with context length and with the number of concurrent users, and often limits batch size more than the weights do.

## Interview questions

**Why does the KV cache speed up generation?**
Earlier tokens' keys and values never change, so they are computed once and reused instead of being recomputed for every new token.

**What limits how many users one GPU can serve?**
Often the KV cache. Each user's cache grows with their context, so memory runs out before compute does.

**How can you shrink the KV cache?**
Grouped-query or multi-query attention (fewer KV heads), quantising the cache, shorter contexts, and smarter memory management such as paged attention.

## Sources
- [Efficient Memory Management for LLM Serving with PagedAttention (vLLM)](https://arxiv.org/abs/2309.06180) (opened and confirmed)
- [GQA: Training Generalized Multi-Query Transformer Models](https://arxiv.org/abs/2305.13245) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-batching) | [Next](../08-quantization)
