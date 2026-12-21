# Prefill vs decode

> **Simple me:** Prefill: poora prompt ek saath process hota hai (compute-heavy). Decode: ek ek token banta hai (memory-heavy).

## What it is
Prefill processes all prompt tokens in parallel, builds the KV cache and produces the first token. It is compute-bound. Decode generates one token per step, reading all the weights and the cache each time. It is memory-bandwidth-bound.

## Why it matters
The two phases stress different resources, so they have different metrics (TTFT for prefill, ITL for decode) and they interfere when mixed on one GPU. This is the reason for chunked prefill and disaggregated serving.

## Interview questions

**Why is prefill compute-bound and decode memory-bound?**
Prefill does large matrix multiplications on many tokens at once, so the GPU's compute is busy. Decode works on one token per request, so it does little math per byte of weights read.

**What happens when a long prefill runs next to decode requests?**
Decode steps stall behind it and ITL spikes. Chunked prefill splits the prompt into pieces, and disaggregation moves prefill to separate GPUs.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../11-continuous-batching) | [Next](../13-prefix-caching)
