# KV-aware routing

> **Simple me:** Load balancer dekhta hai ki kis replica ke paas is request ka prefix cache pehle se hai, aur wahin bhejta hai.

## What it is
With many replicas, round-robin sends similar requests to different machines, so each one recomputes the same prefix. A KV-aware router tracks which replica holds which cached prefixes and sends the request where the most of its prefix is already cached, while still watching load. Inference stacks such as NVIDIA Dynamo and llm-d offer this kind of routing.

## Why it matters
It raises prefix cache hits across a fleet, which lowers TTFT and GPU work. It adds a trade-off: sending everything to the cache holder can overload it.

## Interview questions

**Why is round-robin bad for prefix caching?**
It spreads requests with the same prefix over all replicas, so hit rates drop to roughly one over the number of replicas.

**What is the trade-off?**
Cache locality against load balance. The router must weigh both, or one hot replica becomes a bottleneck.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../17-disaggregated-serving) | [Next](../19-expert-parallelism)
