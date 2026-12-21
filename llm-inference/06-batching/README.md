# Batching

> **Simple me:** Kai requests ko ek saath GPU pe chalana, taaki weights ek baar padhke sabke kaam aayein.

## What it is
Batching runs several requests together in one forward pass. Weights are read from memory once and reused for every request in the batch. In static batching the batch is fixed: it starts together and finishes only when the longest request is done, so short requests wait and the GPU idles.

## Why it matters
It is the main way to raise throughput, because decode is memory-bound and a bigger batch adds little time per step. The weakness of static batching is why continuous batching exists.

## Interview questions

**Why does batching help decode so much?**
Decode is limited by reading weights. One read can serve many requests, so tokens per second rise with little extra time per step.

**What is the problem with static batching?**
Short requests wait for the longest one and new requests wait for the whole batch to finish, wasting GPU time.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-context-window) | [Next](../07-kv-cache)
