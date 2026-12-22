# How would you reduce latency in a RAG or agent application?

## Why they ask
Looks for a stage-wise approach and knowledge of TTFT vs total time.

## How to structure your answer
1. Measure per stage and look at p95
2. Cut work: fewer or shorter calls, parallelise independent steps
3. Make each call faster: smaller or quantised model, shorter prompt, prefix cache
4. Hide the wait: streaming
5. Remove the slow tail: timeouts, fallbacks

## Model answer (English, say this)
I measure each stage, retrieval, reranking, generation and any check, at p50 and p95, and fix the biggest first. I cut work: skip optional stages such as HyDE when not needed, rerank fewer candidates, run independent calls in parallel and keep prompts short. For the model call I use a faster or smaller model where the eval allows, a prefix cache for the stable system prompt, and streaming so the user sees the first token early, since time to first token drives perceived speed. For the tail I set timeouts and a fallback model so one slow provider call does not stall the request. I re-check quality after each change.

## Hinglish me samjho
- Pehle stage-wise naapo, andaze se mat optimise karo.
- Perceived speed ke liye streaming aur TTFT.
- Tail latency (p95) ke liye timeout aur fallback.

## Follow-up questions and how to answer

**TTFT vs total latency?**
TTFT is the wait until the first token (queue plus prefill). Total latency adds decode time for every output token. Streaming improves how fast it feels without changing total time.

**What makes the grounding check expensive and how do you mitigate it?**
It is an extra model call. Run it only when needed, use a cheaper model, or run it in parallel and stream with a late warning where acceptable.

**Where does the time go in a typical RAG call?**
Usually the generation call dominates, with reranking and optional query rewriting next. Measure to confirm.

## Common mistakes
- Quoting averages instead of percentiles.
- Optimising retrieval when generation is the bottleneck.

## From my projects (be honest about what was and was not done)
P2 reports per-stage latency; the reranker costs about 70 ms and the grounding check about 335 to 415 ms at the median.

## My own follow-ups
- Q: 
  A: 

---
[Previous](03-reduce-llm-cost.md) | [Next](05-provider-outages-rate-limits.md)
