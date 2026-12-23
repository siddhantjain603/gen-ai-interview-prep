# Offline vs online evaluation

> **Ek line me:** Offline: release se pehle fixed dataset pe. Online: asli users ke saath release ke baad.

## Definition
Offline evaluation runs the system on a fixed labelled dataset before release and gives repeatable numbers. Online evaluation measures real usage: user feedback, task success, escalations, cost and latency, often through an A/B test or canary. You need both.

## Hinglish me samjho
- Offline sasta aur repeatable hai par asli users ki bhasha poori nahi pakadta.
- Online asli signal deta hai par risky aur dheema hai.
- Pehle offline gate, phir chhota canary, phir online monitoring.

## Examples

**Example 1: Release flow**
Offline dev set pass, phir 5% traffic pe canary, quality aur latency theek to 100% pe.

**Example 2: Gap**
Offline me correct 0.97, par users ke sawal alag type ke nikle (spelling mistakes, mixed language). Online logs se naye test cases offline set me add karo.

## Why it matters
Shows you understand the full evaluation lifecycle.

## Interview questions

**Why can offline and online results disagree?**
The dataset may not match real traffic, and online metrics include behaviour such as user patience that datasets cannot capture.

**How do online failures improve offline evals?**
Sample failed or low-rated production cases, label them and add them to the offline set so the same failure is caught next time.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-llm-as-judge) | [Next](../03-golden-datasets)
