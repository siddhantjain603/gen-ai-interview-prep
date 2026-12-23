# RAG evaluation

> **Ek line me:** Retrieval aur generation ko alag naapo: kya sahi passage mila, aur kya jawab sahi aur source ke hisaab se tha.

## Definition
Retrieval metrics: Recall@k (was a relevant passage in the top k), MRR (mean reciprocal rank of the first relevant result) and nDCG. Generation metrics: faithfulness (claims supported by sources), correctness against reference answers, and behaviour on unanswerable questions. An LLM judge from a different provider scores the open-ended parts.

## Hinglish me samjho
- Pehle dekho retrieval sahi hai ya nahi. Retrieval galat to jawab sahi nahi ho sakta.
- Phir dekho jawab source ke hisaab se hai (faithful) aur sahi hai (correct).
- Unanswerable sawal bhi daalo: system ko mana karna aana chahiye.

## Examples

**Example 1: MRR ka hisaab**
3 sawal: pehla sahi passage rank 1, 3 aur 'mila hi nahi' pe. MRR = (1 + 1/3 + 0) / 3 = 0.44.

**Example 2: Evidence se match**
Retrieved tab maano jab evidence text result me ho, chunk ID se nahi, kyunki chunking badalne par ID badal jate hain.

## Why it matters
Interviewers use this to see whether you measure or guess.

## Interview questions

**Why score retrieval and generation separately?**
A wrong answer can come from bad retrieval or from a bad generator. Separate scores tell you which to fix.

**Why a judge from a different provider?**
A model tends to favour its own style and answers, so using another provider reduces self-preference bias.

## Connection to my projects
P2: dev/test split with seeded bootstrap intervals, evidence-based matching, 8 unanswerable questions, Gemini as judge.

## Sources
- [Ragas: Automated Evaluation of RAG](https://arxiv.org/abs/2309.15217) (not re-checked)
- [BEIR benchmark](https://arxiv.org/abs/2104.08663) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-vector-search-ann) | [Next](../09-grounding-citations)
