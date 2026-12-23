# Hybrid search: BM25 and dense

> **Ek line me:** Keyword search (BM25) aur meaning search (dense) dono chalao, dono ke fayde lo.

## Definition
BM25 is keyword ranking from term frequency and rarity, strong on exact terms such as error codes. Dense retrieval compares embeddings and handles paraphrases. Hybrid search runs both and merges the lists, commonly with reciprocal rank fusion.

## Hinglish me samjho
- BM25 exact shabd pakadta hai: 'ERR_4021'. Dense matlab pakadta hai: 'cannot log in' = 'authentication failed'.
- Dono ki kamzori alag hai, isliye dono ko milao.
- Hybrid hamesha behtar nahi hota. Apne data pe naapo.

## Examples

**Example 1: Kaun kab jeetta hai**
Error code ke sawal pe BM25 jeetta hai. 'Mera account lock kyun hua?' jaise paraphrase pe dense jeetta hai.

**Example 2: P2 ke numbers (custom corpus, test)**
Recall@5: BM25 0.73, dense 0.83, hybrid-rrf 0.85. SciFact pe sirf dense-bge ka MRR hybrids se behtar nikla.

## Why it matters
It is the standard answer to 'how do you improve retrieval' and the numbers show it is not magic.

## Interview questions

**Why not only dense retrieval?**
Dense models can miss rare identifiers and exact terms. BM25 catches those.

**How do you combine the two scores?**
Their scales differ, so rank-based fusion (RRF) is simpler than a weighted sum of scores.

## Connection to my projects
P2 compares BM25, dense and hybrid with confidence intervals.

## Sources
- [BEIR benchmark](https://arxiv.org/abs/2104.08663) (not re-checked)
- [Microsoft Learn: Relevance scoring in hybrid search using RRF](https://learn.microsoft.com/azure/search/hybrid-search-ranking) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-chunking) | [Next](../03-reciprocal-rank-fusion)
