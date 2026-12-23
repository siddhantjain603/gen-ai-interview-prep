# Grounding and citations

> **Ek line me:** Jawab sirf diye gaye sources se aaye, [Source n] cite kare, nahi mile to mana kare.

## Definition
Grounding means the answer is supported by the retrieved passages. Practical steps: a cite-or-abstain prompt, numbered sources, ignoring instructions found inside sources, and an optional second check that labels the answer grounded, partial or unsupported. Only unsupported answers are withheld.

## Hinglish me samjho
- Prompt me bolo: sirf sources se jawab do, [Source n] likho, na mile to 'nahi mila' bolo.
- Doosra check: ek aur call jo dekhta hai ki jawab ka har claim source me hai ya nahi.
- Check khud fail ho jaye to jawab chhupao mat, 'unknown' mark karo.

## Examples

**Example 1: Verdicts**
Jawab ke sabhi claims source me: grounded. Kuch claims source me nahi: partial (warning). Jawab source se alag: unsupported (rok do).

**Example 2: P2 stress test**
30 fabricated jawab: 30 pakde gaye. 30 wrong-source: 25 unsupported. 30 clean me se 3 par false alarm.

## Why it matters
A concrete, measurable answer to 'how do you stop hallucinations'.

## Interview questions

**What are the limits of an LLM grounding check?**
It can miss subtle wrong-source answers (5 of 30 in my stress test) and can falsely flag good answers (3 of 30). It adds latency, about 335 to 415 ms median in P2.

**What should happen if the checker itself fails?**
Keep the answer and mark it unknown. A failing checker must not silently hide answers.

## Connection to my projects
P2 implements this and reports both strengths and misses.

## Sources
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../08-rag-evaluation)
