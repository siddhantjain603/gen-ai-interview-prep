# How would you scale an LLM service to many concurrent users?

## Why they ask
Checks whether you understand where the bottleneck is: provider limits, GPU memory or your own code.

## How to structure your answer
1. Find the bottleneck
2. Stateless API, async I/O, queues
3. Reduce work: caching, batching, shorter prompts
4. If self-hosting: continuous batching, KV cache memory, parallelism
5. Limits and autoscaling

## Model answer (English, say this)
First I find the bottleneck. With a hosted API it is usually provider rate limits and latency, so I keep the service stateless and async, add queues, per-user limits and caching, and negotiate or spread capacity. With self-hosting, GPU memory and the KV cache limit concurrency, so I use an engine with continuous batching and paged attention, quantisation where quality allows, prefix caching, and tensor parallelism if the model does not fit on one GPU; at larger scale I consider separating prefill and decode and routing requests to replicas that already hold their prefix cache. In both cases I autoscale on queue depth or latency, set timeouts, and measure goodput, the throughput that meets the latency targets.

## Hinglish me samjho
- Bottleneck pehle: hosted API ho to rate limit, self-host ho to GPU memory.
- Async, queue, cache, batching.
- Metric: goodput, sirf throughput nahi.

## Follow-up questions and how to answer

**What limits concurrency on one GPU?**
Often the KV cache memory, which grows with context length and the number of users.

**Why goodput instead of throughput?**
Throughput counts slow requests too. Goodput counts only those that meet the latency targets, so it reflects useful work.

**How does a cache help scaling?**
Every avoided call saves provider quota, cost and latency, but needs care about stale or false hits.

## Common mistakes
- Scaling the web servers when the provider limit is the bottleneck.
- Ignoring queueing and backpressure.

## From my projects (be honest about what was and was not done)
See the llm-inference folder for batching, KV cache, paged attention and goodput.

## My own follow-ups
- Q: 
  A: 

---
[Previous](08-secure-llm-app.md) | [Next](10-quality-suddenly-dropped.md)
