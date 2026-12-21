# Latency

> **Simple me:** Ek request ko poora jawab milne me kitna time lagta hai. User ko yahi 'slow' ya 'fast' lagta hai.

## What it is
Latency is the time for one request. End to end it is queue time + prefill time (up to the first token) + decode time (tokens x time per token). Report percentiles (p50, p95, p99), not only the average, because the slow tail is what users notice.

## Why it matters
It is the user-facing metric. It trades off against throughput: bigger batches raise total throughput but make each request wait longer.

## Interview questions

**Why look at p95 or p99 instead of the average?**
A few very slow requests hide inside a good average. Tail latency shows what the unluckiest users get.

**What are the parts of LLM latency?**
Queueing, prefill (time to first token), then decode, which is the number of output tokens times the time per token.

## Connection to my projects
P2: the answer carries a per-stage latency trace (retrieval, generation, check), and the grounding check costs about 335 to 415 ms at the median.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-model-weights) | [Next](../04-throughput)
