# Throughput

> **Ek line me:** Poora system ek second me kitna kaam nikalta hai (tokens ya requests per second), sab users milake.

## Definition
Throughput is total work per unit time across all users, usually output tokens per second or requests per second. Batching and good GPU utilisation raise it.

## Hinglish me samjho
- Throughput = sab users milake system ek second me kitna kaam nikalta hai, tokens per second me.
- Latency ek user ka time hai, throughput poore system ka. Dono me tug of war chalta hai: batch bada karo to throughput badhta hai, par har user thoda slow hota hai.
- Cost per token isi se decide hota hai.

## Examples

**Example 1: Per-user speed**
GPU total 2,000 tokens/s deta hai aur 50 users hain. Har user ko lagbhag 2000 / 50 = 40 tokens/s milta hai.

**Example 2: Batch badhane ka asar (made-up numbers)**
Batch 8 pe 600 tokens/s total, har user 75 tokens/s. Batch 32 pe 1,500 tokens/s total, par har user sirf ~47 tokens/s. System ka kaam badha, user ko slow laga.

## Why it matters
It sets cost per token. A system can have high throughput and still feel slow to each user, so it is read together with latency and goodput.

## Interview questions

**How do latency and throughput trade off?**
Larger batches use the GPU better, so throughput rises, but each request shares the GPU with more neighbours and its latency grows.

**Why is throughput alone a misleading metric?**
It counts slow requests too. A system can finish many requests that were too slow to be useful. Goodput fixes this.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)
- [Orca: A Distributed Serving System for Transformer-Based Generative Models (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-latency) | [Next](../05-context-window)
