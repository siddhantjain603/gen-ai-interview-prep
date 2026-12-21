# Continuous batching

> **Simple me:** Batch fixed nahi rehta. Har decode step pe khatam hui requests nikalti hain aur nayi judti hain, GPU kabhi khaali nahi rehta.

## What it is
Also called iteration-level or in-flight batching. The scheduler decides at every decode step which requests are in the batch. A finished request leaves immediately and a waiting request takes its slot. It was introduced in the Orca paper and is used by engines such as vLLM.

## Why it matters
It removes the waiting of static batching: no padding to the longest request and no idle slots, so throughput rises a lot and queue time falls.

## Interview questions

**How is it different from static batching?**
Static batching waits for the whole batch to finish. Continuous batching changes the batch every step, so short requests return early and new ones start at once.

**What does it need from the system?**
A scheduler that tracks each request separately and memory management that can add and remove KV cache entries quickly, which is where paged attention helps.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../10-inter-token-latency) | [Next](../12-prefill-vs-decode)
