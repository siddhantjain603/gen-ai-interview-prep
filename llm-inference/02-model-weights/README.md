# Model weights

> **Simple me:** Weights model ke seekhe hue numbers hain. Inka size decide karta hai ki model kitni GPU memory leta hai.

## What it is
Weights (parameters) are the learned numbers of the network. Memory for weights is roughly parameters x bytes per parameter. A 7B model in FP16 (2 bytes) needs about 14 GB. A 70B model needs about 140 GB. In 4-bit it needs roughly a quarter of that.

## Why it matters
Weights must sit in GPU memory. Whatever memory is left is used for the KV cache and batching. During decode every token reads all the weights, so generation speed is limited by memory bandwidth.

## Interview questions

**Can a 70B model run on one 80 GB GPU?**
Not in FP16 (about 140 GB). In 4-bit it is about 35 GB, so the weights fit, but you still need room for the KV cache.

**Why is decode limited by memory bandwidth and not compute?**
For each new token the GPU must read all the weights once but does little math per byte read. Batching reuses one weight read for many requests, which is why it helps.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-tokens) | [Next](../03-latency)
