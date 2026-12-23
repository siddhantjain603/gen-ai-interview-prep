# Continuous batching

> **Ek line me:** Batch fixed nahi rehta. Har decode step pe khatam hui requests nikalti hain aur nayi judti hain, GPU kabhi khaali nahi rehta.

## Definition
Also called iteration-level or in-flight batching. The scheduler decides at every decode step which requests are in the batch. A finished request leaves immediately and a waiting request takes its slot. It was introduced in the Orca paper and is used by engines such as vLLM.

## Hinglish me samjho
- Static batching me batch fix rehta hai. Continuous batching me har decode step pe batch badalta hai.
- Jo request poori ho gayi wo turant nikalti hai aur wait kar rahi nayi request uski jagah le leti hai. Bus jo har stop pe utarti aur chadhati hai, bina rukkar.
- GPU kabhi khaali nahi rehta aur chhote requests jaldi wapas aate hain.

## Examples

**Example 1: Do requests**
A ko 10 tokens chahiye, B ko 200. Static me A ka slot 190 steps tak idle. Continuous me A step 10 pe nikal jata hai aur nayi request C uski jagah aa jati hai.

**Example 2: Chat server**
Log kabhi bhi aate aur jaate hain. Continuous batching me naya user agle step pe hi shuru ho jata hai, pura batch khatam hone ka wait nahi.

## Why it matters
It removes the waiting of static batching: no padding to the longest request and no idle slots, so throughput rises a lot and queue time falls.

## Interview questions

**How is it different from static batching?**
Static batching waits for the whole batch to finish. Continuous batching changes the batch every step, so short requests return early and new ones start at once.

**What does it need from the system?**
A scheduler that tracks each request separately and memory management that can add and remove KV cache entries quickly, which is where paged attention helps.

## Sources
- [Orca: A Distributed Serving System for Transformer-Based Generative Models (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu) (opened and confirmed)
- [Efficient Memory Management for LLM Serving with PagedAttention (vLLM)](https://arxiv.org/abs/2309.06180) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../10-inter-token-latency) | [Next](../12-prefill-vs-decode)
