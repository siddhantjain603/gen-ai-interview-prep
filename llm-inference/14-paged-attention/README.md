# Paged attention

> **Ek line me:** KV cache ko OS ki virtual memory ki tarah chhote blocks me baantna, taaki memory waste na ho.

## Definition
Introduced with vLLM. Instead of reserving one big contiguous memory area per request for its maximum possible length, the KV cache is split into fixed-size blocks that can sit anywhere in memory, with a table that maps a request's tokens to blocks. This is like paging in an operating system.

## Hinglish me samjho
- KV cache ko ek bade tukde me rakhne ki jagah chhote fixed blocks (pages) me baanto, jaise OS ki virtual memory.
- Pehle har request ke liye maximum length ki jagah reserve hoti thi, aur zyadatar waste jaati thi. Ab jitni zarurat utne blocks.
- Isse zyada requests ek saath fit hote hain, aur same prefix wale requests blocks share kar sakte hain.

## Examples

**Example 1: Waste ka example**
Har request ke liye 4,096 token reserve kiya, par jawab sirf 300 token ka. Baaki memory bekar. Paged me 16 tokens per block: 300 / 16 = 19 blocks hi lagte hain.

**Example 2: Sharing**
100 requests ka system prompt same hai. Uske blocks ek hi baar memory me rehte hain aur sab requests unhe point karte hain.

## Why it matters
Contiguous reservation wastes memory through fragmentation and over-reservation. Paging wastes very little, so more requests fit in a batch and throughput rises. Blocks can also be shared between requests, which is what makes prefix caching cheap.

## Interview questions

**What problem does it solve?**
Memory waste in the KV cache. Requests have unknown final lengths, so reserving the maximum for each one leaves much memory unused.

**How does it relate to prefix caching?**
Shared prefixes can point to the same blocks, so many requests use one copy of the prefix's KV cache.

## Sources
- [Efficient Memory Management for LLM Serving with PagedAttention (vLLM)](https://arxiv.org/abs/2309.06180) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../13-prefix-caching) | [Next](../15-tensor-parallelism)
