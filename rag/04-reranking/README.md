# Reranking with cross-encoders

> **Ek line me:** Pehle tez search se 20 candidates lo, phir ek dheema par sahi model unhe dobara sort kare.

## Definition
A bi-encoder embeds query and passage separately, which is fast. A cross-encoder reads query and passage together and scores their relevance, which is slower but more accurate. Reranking applies it only to the top candidates from the first stage.

## Hinglish me samjho
- Pehla stage sasta aur tez hai, doosra stage mehnga par sahi. Isliye sirf top 20 pe lagate hain.
- Cross-encoder sawal aur passage ko saath padhta hai, isliye subtle farq pakadta hai.
- Har data pe madad nahi karta. Naapo.

## Examples

**Example 1: P2 custom corpus (test)**
Hybrid-rrf MRR 0.66. TinyBERT rerank ke saath MRR 0.81, lagbhag 70 ms extra.

**Example 2: P2 SciFact**
Reranking se faida nahi mila. Documents poore abstracts the aur pehla stage pehle se achha tha.

## Why it matters
It is the highest-impact retrieval upgrade in many systems, but the P2 results show it is data dependent.

## Interview questions

**Why not use the cross-encoder on every document?**
It must run once per query-document pair, which is far too slow over a whole corpus. So it only reranks a short list.

**Why can reranking fail to help?**
If the first stage already ranks the right passage near the top, or the documents are long and the reranker truncates them, the gain is small. I would test the cause, not assume it.

## Connection to my projects
P2: FlashRank TinyBERT is the default, MiniLM-L12 is better on the custom set but about 12x slower.

## Sources
- [Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-reciprocal-rank-fusion) | [Next](../05-hyde-query-rewriting)
