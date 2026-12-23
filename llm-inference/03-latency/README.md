# Latency

> **Ek line me:** Ek request ko poora jawab milne me kitna time lagta hai. User ko yahi 'slow' ya 'fast' lagta hai.

## Definition
Latency is the time for one request. End to end it is queue time + prefill time (up to the first token) + decode time (tokens x time per token). Report percentiles (p50, p95, p99), not only the average, because the slow tail is what users notice.

## Hinglish me samjho
- Latency matlab ek request ko poora jawab milne me kitna time laga. Restaurant me order dene se khana table pe aane tak ka time.
- Total = line me intezaar + prefill (prompt padhna) + decode (har token ka time x tokens).
- Average se dhokha hota hai. p95 / p99 dekho, kyunki wahi slow users ki kahani batate hain.

## Examples

**Example 1: Total time**
Queue 0.1 s + prefill 0.4 s + 200 tokens x 30 ms (= 6 s) = 6.5 s.

**Example 2: Average vs p99**
Average 2 s dikh raha hai, par p99 15 s hai. Matlab har 100 me se 1 user ko 15 s wait karna pad raha hai.

## Why it matters
It is the user-facing metric. It trades off against throughput: bigger batches raise total throughput but make each request wait longer.

## Interview questions

**Why look at p95 or p99 instead of the average?**
A few very slow requests hide inside a good average. Tail latency shows what the unluckiest users get.

**What are the parts of LLM latency?**
Queueing, prefill (time to first token), then decode, which is the number of output tokens times the time per token.

## Connection to my projects
P2: the answer carries a per-stage latency trace (retrieval, generation, check), and the grounding check costs about 335 to 415 ms at the median.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-model-weights) | [Next](../04-throughput)
