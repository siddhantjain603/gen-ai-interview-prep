# Speculative decoding

> **Simple me:** Chhota 'draft' model kai tokens guess karta hai, bada model unhe ek saath verify karta hai. Output wahi, speed zyada.

## What it is
A small draft model proposes several next tokens. The large target model checks all of them in a single forward pass and accepts the longest correct prefix, plus one token of its own. With the right acceptance rule the output distribution is the same as the target model alone. Variants avoid a separate draft model (for example Medusa, EAGLE, n-gram lookup).

## Why it matters
Decode is memory-bound, so verifying several tokens costs about the same as generating one. When the draft is often right, you get several tokens per large-model step.

## Interview questions

**Does speculative decoding change the output quality?**
No, with correct verification the output follows the target model's distribution. It only changes speed.

**When does it help most?**
At low batch sizes, where the GPU has spare compute, and on predictable text such as code. With very large batches the gain shrinks.

**What decides the speedup?**
The acceptance rate of the draft's tokens and the cost of running the draft.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../15-tensor-parallelism) | [Next](../17-disaggregated-serving)
