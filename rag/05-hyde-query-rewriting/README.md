# HyDE and query rewriting

> **Ek line me:** Search se pehle sawal ko behtar banao: ya to nakli jawab likhwao (HyDE) ya sawal ko dobara likho.

## Definition
HyDE (hypothetical document embeddings): the LLM writes a hypothetical answer passage and its embedding is used for dense search. Query rewriting and multi-query expansion rephrase the question or split it into several. All add an LLM call before retrieval.

## Hinglish me samjho
- HyDE me LLM ek guess-jawab likhta hai aur us guess ke jaisa document dhundhte hain. Chhote technical sawal me madad karta hai.
- Agar guess corpus ki bhasha se bhatak jaye to galat documents aate hain.
- Extra LLM call = extra latency aur cost.

## Examples

**Example 1: P2 SciFact**
HyDE ne recall sabse behtar diya (0.79).

**Example 2: P2 custom corpus**
HyDE ne recall 0.85 se 0.68 kar diya. Isliye HyDE optional hai, default nahi.

## Why it matters
Shows that clever techniques need evidence on your own data.

## Interview questions

**When does HyDE hurt?**
When the model's guessed answer uses different vocabulary or wrong facts compared to the corpus, so the search moves away from the right passages.

**What is multi-query?**
Generate several rewrites of the question, retrieve for each, and merge the results to improve recall.

## Connection to my projects
P2 uses HyDE for dense search only; BM25 keeps the original question.

## Sources
- [Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE)](https://arxiv.org/abs/2212.10496) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-reranking) | [Next](../06-parent-child-retrieval)
