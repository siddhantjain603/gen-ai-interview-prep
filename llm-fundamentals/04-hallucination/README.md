# Hallucination

> **Ek line me:** Model confident hokar galat bolta hai, kyunki wo agla likely shabd banata hai, fact check nahi karta.

## Definition
A hallucination is fluent output that is not supported by facts or by the provided sources. Factuality errors contradict world facts. Faithfulness errors contradict or go beyond the given context, which is the main concern in RAG.

## Hinglish me samjho
- Model ka kaam 'sahi shabd chunna' nahi, 'likely shabd chunna' hai. Isliye wo galat cheez bhi achhe se likh deta hai.
- RAG me problem aur dikhti hai: source kuch aur kehta hai, model kuch aur likh deta hai.
- Khatam nahi hoti, sirf kam hoti hai aur naapi ja sakti hai.

## Examples

**Example 1: Source ke khilaf**
Source: 'refund within 7 days.' Model: 'refund within 14 days.' Ye faithfulness error hai.

**Example 2: Nakli citation**
Model aisa research paper cite kar deta hai jo exist hi nahi karta.

## Why it matters
It is the main risk of putting LLMs in front of users, so interviewers expect a layered answer.

## Interview questions

**How do you reduce hallucinations?**
Retrieve real sources, ask the model to cite or abstain, use low temperature, add a grounding check on the answer, use tools for facts, and measure faithfulness with an independent judge.

**Can you eliminate them?**
No. You reduce them, measure the rate, and show the user when the system is unsure.

## Connection to my projects
P2 has a grounding check. In its stress test it flagged 30 of 30 fabricated answers and 25 of 30 wrong-source answers, and falsely flagged 3 of 30 clean ones.

## Sources
- [Survey of Hallucination in Natural Language Generation](https://arxiv.org/abs/2202.03629) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-sampling-temperature-top-p) | [Next](../05-lora-peft)
