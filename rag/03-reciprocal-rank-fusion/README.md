# Reciprocal rank fusion (RRF)

> **Ek line me:** Alag alag search ki lists ko ranks ke basis pe milana, scores ko compare kiye bina.

## Definition
RRF scores each document as the sum over result lists of 1 / (k + rank), with k usually 60. Documents ranked high in several lists rise to the top. It uses ranks only, so BM25 scores and cosine scores never need to be normalised.

## Hinglish me samjho
- BM25 ka score 12.4 aur cosine ka 0.71 seedha compare nahi hote.
- RRF sirf rank dekhta hai: jo dono list me upar hai wo jeetta hai.
- k=60 bade ranks ka asar thoda dheema karta hai.

## Examples

**Example 1: Dono list me upar**
Document A BM25 me rank 1 aur dense me rank 3: 1/61 + 1/63 = 0.0164 + 0.0159 = 0.0323.

**Example 2: Sirf ek list me**
Document B sirf ek list me rank 2: 1/62 = 0.0161. Isliye dono list me achha document, ek list me bahut achhe document se aage nikalta hai.

## Why it matters
Simple, robust fusion with no tuning, which is why it is the default in hybrid search.

## Interview questions

**Why RRF and not a weighted sum?**
Scores from different systems are on different scales. A weighted sum needs normalisation and tuning. RRF needs neither and is robust.

**What does k do?**
It dampens the advantage of the very top ranks, so one list's first place does not dominate.

## Connection to my projects
P2 uses RRF with k=60 to merge the top 50 of BM25 and dense into the top 20.

## Sources
- [Microsoft Learn: Relevance scoring in hybrid search using RRF](https://learn.microsoft.com/azure/search/hybrid-search-ranking) (opened and confirmed)
- Cormack, Clarke, Buettcher (SIGIR 2009): Reciprocal Rank Fusion outperforms Condorcet and individual rank learning methods (no link; not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-hybrid-search) | [Next](../04-reranking)
