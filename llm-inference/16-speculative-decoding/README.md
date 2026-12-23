# Speculative decoding

> **Ek line me:** Chhota 'draft' model kai tokens guess karta hai, bada model unhe ek saath verify karta hai. Output wahi, speed zyada.

## Definition
A small draft model proposes several next tokens. The large target model checks all of them in a single forward pass and accepts the longest correct prefix, plus one token of its own. With the right acceptance rule the output distribution is the same as the target model alone. Variants avoid a separate draft model (for example Medusa, EAGLE, n-gram lookup).

## Hinglish me samjho
- Ek chhota draft model kai tokens guess karta hai. Bada model unhe ek hi forward pass me verify karta hai.
- Intern draft likhta hai aur senior sirf check karke sign karta hai. Sahi tokens rakh liye, jahan galti hui wahin se senior khud likhta hai.
- Output wahi rehta hai jo bade model se aata, sirf speed badhti hai. Speedup is par depend karta hai ki draft kitna sahi guess karta hai.

## Examples

**Example 1: Ek step me kai tokens**
Draft ne 5 tokens guess kiye. Bade model ne verify kiya: 4 sahi, 5va galat. Us step me 4 tokens plus bade model ka apna 1 token mile, yaani ek step me 5 tokens.

**Example 2: Jab fayda nahi**
Draft ke guess aksar galat ho (acceptance rate kam) to bade model ka kaam bekar jata hai aur speedup nahi milta.

## Why it matters
Decode is memory-bound, so verifying several tokens costs about the same as generating one. When the draft is often right, you get several tokens per large-model step.

## Interview questions

**Does speculative decoding change the output quality?**
No, with correct verification the output follows the target model's distribution. It only changes speed.

**When does it help most?**
At low batch sizes, where the GPU has spare compute, and on predictable text such as code. With very large batches the gain shrinks.

**What decides the speedup?**
The acceptance rate of the draft's tokens and the cost of running the draft.

## Sources
- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) (opened and confirmed)
- [Accelerating LLM Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318) (not re-checked)
- [Medusa](https://arxiv.org/abs/2401.10774) (not re-checked)
- [EAGLE](https://arxiv.org/abs/2401.15077) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../15-tensor-parallelism) | [Next](../17-disaggregated-serving)
