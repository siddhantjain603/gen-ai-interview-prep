# Prefill vs decode

> **Ek line me:** Prefill: poora prompt ek saath process hota hai (compute-heavy). Decode: ek ek token banta hai (memory-heavy).

## Definition
Prefill processes all prompt tokens in parallel, builds the KV cache and produces the first token. It is compute-bound. Decode generates one token per step, reading all the weights and the cache each time. It is memory-bandwidth-bound.

## Hinglish me samjho
- Prefill = sawal padhna. Poora prompt ek saath process hota hai, GPU ki compute ka zyada kaam. Pehla token yahi se aata hai.
- Decode = jawab likhna. Ek ek token banta hai aur har baar saare weights padhne padte hain. Yahan memory bandwidth bottleneck hai.
- Dono ki zarooraten alag hain, isliye metrics bhi alag: prefill ka TTFT, decode ka ITL.

## Examples

**Example 1: 1,000 token prompt, 100 token jawab**
Prefill: 1,000 tokens ek hi step me parallel. Decode: 100 alag steps, har step me ek token.

**Example 2: Dono ek GPU pe**
Ek user ka bahut lamba prompt prefill me aaya. Us dauran doosre users ka decode ruk jata hai aur unka ITL spike karta hai.

## Why it matters
The two phases stress different resources, so they have different metrics (TTFT for prefill, ITL for decode) and they interfere when mixed on one GPU. This is the reason for chunked prefill and disaggregated serving.

## Interview questions

**Why is prefill compute-bound and decode memory-bound?**
Prefill does large matrix multiplications on many tokens at once, so the GPU's compute is busy. Decode works on one token per request, so it does little math per byte of weights read.

**What happens when a long prefill runs next to decode requests?**
Decode steps stall behind it and ITL spikes. Chunked prefill splits the prompt into pieces, and disaggregation moves prefill to separate GPUs.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)
- [SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills](https://arxiv.org/abs/2308.16369) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../11-continuous-batching) | [Next](../13-prefix-caching)
