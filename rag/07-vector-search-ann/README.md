# Vector search, ANN and HNSW

> **Ek line me:** Lakhon vectors me paas wale dhundhna: exact search dheema, ANN (HNSW) tez par approximate.

## Definition
Exact nearest-neighbour search compares the query to every vector, which is O(n). Approximate nearest neighbour (ANN) indexes such as HNSW (a layered graph) find very close neighbours much faster, trading a little recall for speed. Vector databases add filtering, persistence and updates.

## Hinglish me samjho
- Exact search har vector se compare karta hai. Hazaron me theek, lakhon-crores me dheema.
- HNSW ek graph banata hai jisme sirf kuch rasto se paas wale vectors tak pahunchte hain.
- ANN kabhi kabhi sabse paas wala vector chhod sakta hai. Recall aur speed ka trade-off.

## Examples

**Example 1: Linear scan**
1 million vectors, har query pe 1 million cosine distance. NumPy me kuch sau ms, aur data badhne pe aur dheema.

**Example 2: P1 ke do modes**
Portfolio cache NumPy linear scan karta hai (hazaron entries tak theek). Redis wala version RedisVL index use karta hai.

## Why it matters
The first scaling question for any retrieval system.

## Interview questions

**When is brute force fine?**
For thousands to low hundreds of thousands of vectors, where simplicity beats an index.

**What does an ANN index cost?**
Build time, memory, tuning parameters, and a small recall loss compared with exact search.

## Connection to my projects
P1 documents this as a known limit of the in-memory cache.

## Sources
- [Efficient and robust ANN search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-parent-child-retrieval) | [Next](../08-rag-evaluation)
