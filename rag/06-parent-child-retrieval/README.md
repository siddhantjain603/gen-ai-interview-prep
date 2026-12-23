# Parent-child retrieval

> **Ek line me:** Chhote tukdon pe search karo (precise), par LLM ko bade tukde (context) do.

## Definition
Documents are split twice: small child chunks are indexed and searched, but the larger parent chunk containing the match is returned to the LLM. Parents are deduplicated and fitted into a token budget.

## Hinglish me samjho
- Chhota chunk match accha karta hai, bada chunk jawab ke liye context deta hai. Dono ka fayda.
- Search child pe, jawab parent se.
- Do chunks ek hi parent ke hon to parent ek baar hi bhejo.

## Examples

**Example 1: Sizes**
Child lagbhag 200 tokens, parent lagbhag 600 tokens. Search 'refund within 7 days' wale child ko pakadta hai, LLM ko poora refund-policy section milta hai.

**Example 2: Dedup**
Top 5 children me se 3 ek hi parent ke hain. LLM ko wo parent ek hi baar milta hai, tokens bachte hain.

## Why it matters
A cheap way to get both precision and context.

## Interview questions

**Why not just use large chunks?**
Large chunks blur the match score, so the right section ranks lower.

**What is the catch in evaluation?**
The parent row is scored on parents, not children, so its numbers are not directly comparable to the others.

## Connection to my projects
P2 has a parent-child variant with a 2000-token budget.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-hyde-query-rewriting) | [Next](../07-vector-search-ann)
