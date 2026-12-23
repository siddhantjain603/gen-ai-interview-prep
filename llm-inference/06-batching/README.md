# Batching

> **Ek line me:** Kai requests ko ek saath GPU pe chalana, taaki weights ek baar padhke sabke kaam aayein.

## Definition
Batching runs several requests together in one forward pass. Weights are read from memory once and reused for every request in the batch. In static batching the batch is fixed: it starts together and finishes only when the longest request is done, so short requests wait and the GPU idles.

## Hinglish me samjho
- Batching = kai requests ko ek saath GPU pe chalana. Bus me ek ek sawari ki jagah 16 sawari ek saath.
- Weights ko memory se padhna sabse mehnga hai. Ek baar padho, 16 users ka token ban jata hai.
- Static batching me bus tab tak rukti hai jab tak sabse lamba safar wala utar na jaye. Isliye chhote requests wait karte hain. Iska ilaaj continuous batching hai.

## Examples

**Example 1: Ek weight read, kai tokens**
Har step me 14 GB weights padhne padte hain. Batch 1 me 1 token milta hai. Batch 16 me wahi read 16 tokens deta hai.

**Example 2: Static batching ki dikkat**
4 requests ke jawab 10, 20, 50 aur 200 tokens ke hain. Batch 200 steps tak chalta hai. 10 token wala request pehle 10 steps me ready ho gaya, par uska slot 190 steps tak khaali padha rehta hai.

## Why it matters
It is the main way to raise throughput, because decode is memory-bound and a bigger batch adds little time per step. The weakness of static batching is why continuous batching exists.

## Interview questions

**Why does batching help decode so much?**
Decode is limited by reading weights. One read can serve many requests, so tokens per second rise with little extra time per step.

**What is the problem with static batching?**
Short requests wait for the longest one and new requests wait for the whole batch to finish, wasting GPU time.

## Sources
- [Orca: A Distributed Serving System for Transformer-Based Generative Models (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-context-window) | [Next](../07-kv-cache)
