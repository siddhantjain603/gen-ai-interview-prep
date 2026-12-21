# KV cache

> **Simple me:** Pehle tokens ke key/value tensors store karke rakhte hain, taaki har naye token pe sab kuch dobara compute na karna pade.

## What it is
In attention every token produces a key and a value vector. For generation, the keys and values of all earlier tokens are stored (the KV cache) so each new token only computes its own and attends to the stored ones. Rough size: 2 x layers x KV heads x head dimension x sequence length x bytes per value, per request.

## Why it matters
Without it each step would recompute the whole sequence. With it, memory becomes the issue: the cache grows with context length and with the number of concurrent users, and often limits batch size more than the weights do.

## Interview questions

**Why does the KV cache speed up generation?**
Earlier tokens' keys and values never change, so they are computed once and reused instead of being recomputed for every new token.

**What limits how many users one GPU can serve?**
Often the KV cache. Each user's cache grows with their context, so memory runs out before compute does.

**How can you shrink the KV cache?**
Grouped-query or multi-query attention (fewer KV heads), quantising the cache, shorter contexts, and smarter memory management such as paged attention.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-batching) | [Next](../08-quantization)
