# A/B tests and online metrics

> **Ek line me:** Do versions ko asli users ke alag alag hisson pe chalao aur dekho kaun behtar hai.

## Definition
An A/B test splits live traffic between a control and a variant and compares pre-chosen metrics with enough samples. For LLM apps useful metrics are task success or resolution, thumbs up or down, escalation rate, edit distance of drafts, latency and cost, with guardrail metrics that must not get worse.

## Hinglish me samjho
- Pehle metric tay karo, phir test chalao. Baad me metric chunne se galat conclusion milta hai.
- Sample size kaafi ho, warna fark shor ho sakta hai.
- Guardrail metric: quality badhe par cost ya safety na bigde.

## Examples

**Example 1: Draft app**
Variant B ke drafts me user kam edit karta hai (edit distance kam), par latency 2x. Product decide karta hai ki trade-off sahi hai ya nahi.

**Example 2: Canary**
5% users ko naya model, error rate aur thumbs-down dekho. Theek to badhao, warna rollback.

## Why it matters
Closes the loop between offline numbers and real impact.

## Interview questions

**What can go wrong with LLM A/B tests?**
Too few samples, novelty effects, non-stationary traffic, and choosing metrics after seeing results.

**Which metrics beyond thumbs up?**
Task completion, escalation to humans, retries, time to resolution and cost per resolved task.

## Sources
- Kohavi, Tang, Xu: Trustworthy Online Controlled Experiments (book) (no link; not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-regression-testing)
