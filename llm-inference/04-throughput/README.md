# Throughput

> **Simple me:** Poora system ek second me kitna kaam nikalta hai (tokens ya requests per second), sab users milake.

## What it is
Throughput is total work per unit time across all users, usually output tokens per second or requests per second. Batching and good GPU utilisation raise it.

## Why it matters
It sets cost per token. A system can have high throughput and still feel slow to each user, so it is read together with latency and goodput.

## Interview questions

**How do latency and throughput trade off?**
Larger batches use the GPU better, so throughput rises, but each request shares the GPU with more neighbours and its latency grows.

**Why is throughput alone a misleading metric?**
It counts slow requests too. A system can finish many requests that were too slow to be useful. Goodput fixes this.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-latency) | [Next](../05-context-window)
