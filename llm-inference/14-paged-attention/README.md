# Paged attention

> **Simple me:** KV cache ko OS ki virtual memory ki tarah chhote blocks me baantna, taaki memory waste na ho.

## What it is
Introduced with vLLM. Instead of reserving one big contiguous memory area per request for its maximum possible length, the KV cache is split into fixed-size blocks that can sit anywhere in memory, with a table that maps a request's tokens to blocks. This is like paging in an operating system.

## Why it matters
Contiguous reservation wastes memory through fragmentation and over-reservation. Paging wastes very little, so more requests fit in a batch and throughput rises. Blocks can also be shared between requests, which is what makes prefix caching cheap.

## Interview questions

**What problem does it solve?**
Memory waste in the KV cache. Requests have unknown final lengths, so reserving the maximum for each one leaves much memory unused.

**How does it relate to prefix caching?**
Shared prefixes can point to the same blocks, so many requests use one copy of the prefix's KV cache.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../13-prefix-caching) | [Next](../15-tensor-parallelism)
