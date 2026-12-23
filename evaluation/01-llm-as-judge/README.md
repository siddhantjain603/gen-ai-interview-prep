# LLM-as-judge

> **Ek line me:** Ek LLM doosre LLM ke jawab ko score karta hai. Tez aur sasta, par biases hote hain.

## Definition
An LLM judge scores outputs against a rubric or reference, such as faithfulness or correctness. Known biases: favouring its own outputs, longer answers, and the first option. Mitigations: a judge from a different provider, a clear rubric, scoring in code where possible, and checking agreement with human labels on a sample.

## Hinglish me samjho
- Insaan se har jawab check karwana mehnga hai, isliye LLM judge use hota hai.
- Judge bhi galat ho sakta hai. Alag provider ka judge lo taaki apna hi jawab na pasand kare.
- Jo code se naap sakte ho (abstain kiya ya nahi) wo code se naapo, judge se nahi.

## Examples

**Example 1: Alag provider**
Generator Groq ka gpt-oss hai, judge Gemini hai. Model apna kaam khud grade nahi karta.

**Example 2: Agreement**
Made-up example: 50 jawab pe insaan ne bhi label kiye. Judge aur insaan 45 pe sahmat, to agreement 90%. P2 me ye abhi naapa nahi gaya, ye ek known limit hai.

## Why it matters
Judge quality limits how much any LLM evaluation can be trusted.

## Interview questions

**How do you validate a judge?**
Compare it with human labels on a sample, report agreement, and review the disagreements.

**What is position bias?**
When comparing two answers, judges often prefer the one shown first. Randomise the order.

## Connection to my projects
P2 uses a Gemini judge for faithfulness and correctness; abstentions are scored in plain code.

## Sources
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-offline-vs-online)
