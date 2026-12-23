# Inter-token latency (ITL)

> **Ek line me:** Pehle token ke baad har agle token ke beech ka gap. Ye jawab ke 'streaming speed' ko decide karta hai.

## Definition
ITL (also called time per output token) is the average gap between consecutive output tokens during decode. About 30 ms per token is roughly 33 tokens per second, comfortably faster than reading speed. Total time is about TTFT + (n - 1) x ITL: for TTFT 0.5 s and 200 tokens at 30 ms, that is about 6.5 s.

## Hinglish me samjho
- ITL = pehle token ke baad har agle token ke beech ka gap. Ye jawab ki streaming speed hai.
- TTFT acha ho par ITL kharab ho to jawab beech me atakta hua lagta hai.
- Bade batches ya kisi doosre ki lambi prefill se ITL badh sakta hai.

## Examples

**Example 1: ITL se speed**
30 ms per token = lagbhag 33 tokens per second. Ye padhne ki speed se tez hai.

**Example 2: Total time**
TTFT 0.5 s aur 200 tokens ka jawab, ITL 30 ms. Total = 0.5 + 199 x 0.03 = lagbhag 6.5 s.

## Why it matters
It is the second half of the user experience. A good TTFT with a slow ITL feels like a stall mid-answer. ITL rises when batches get large or when long prefills of other requests interrupt decode.

## Interview questions

**What is the difference between TTFT and ITL?**
TTFT covers waiting and prefill until the first token. ITL is the steady gap between tokens afterwards. Prefill is compute-bound and decode is memory-bound, so they are tuned differently.

**What makes ITL spike?**
Very large batches, a heavy prefill scheduled in the same step, memory pressure or cache eviction.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../09-time-to-first-token) | [Next](../11-continuous-batching)
