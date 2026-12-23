# Model weights

> **Ek line me:** Weights model ke seekhe hue numbers hain. Inka size decide karta hai ki model kitni GPU memory leta hai.

## Definition
Weights (parameters) are the learned numbers of the network. Memory for weights is roughly parameters x bytes per parameter. A 7B model in FP16 (2 bytes) needs about 14 GB. A 70B model needs about 140 GB. In 4-bit it needs roughly a quarter of that.

## Hinglish me samjho
- Weights model ka dimaag hain: billions of numbers jo training me seekhe gaye.
- Ye numbers GPU memory me rakhne padte hain. Size = parameters x bytes per number.
- FP16 me ek number 2 bytes leta hai. 4-bit me aadha byte. Isliye bada model chhoti GPU pe tabhi chalta hai jab quantize karo.

## Examples

**Example 1: 7B model, FP16**
7 billion x 2 bytes = 14 GB. 24 GB GPU me fit, par KV cache ke liye kam jagah bachti hai.

**Example 2: 70B model, 4-bit**
70 billion x 0.5 byte = 35 GB. Ek 80 GB GPU me weights fit ho jate hain. FP16 me 140 GB lagta, jo ek GPU me nahi aata.

## Why it matters
Weights must sit in GPU memory. Whatever memory is left is used for the KV cache and batching. During decode every token reads all the weights, so generation speed is limited by memory bandwidth.

## Interview questions

**Can a 70B model run on one 80 GB GPU?**
Not in FP16 (about 140 GB). In 4-bit it is about 35 GB, so the weights fit, but you still need room for the KV cache.

**Why is decode limited by memory bandwidth and not compute?**
For each new token the GPU must read all the weights once but does little math per byte read. Batching reuses one weight read for many requests, which is why it helps.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-tokens) | [Next](../03-latency)
