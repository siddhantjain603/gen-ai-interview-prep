# Regression testing for prompts and models

> **Ek line me:** Har change pe eval chalao, taaki ek cheez sudharte hue doosri na bigde.

## Definition
Regression testing re-runs a fixed evaluation set after every prompt, model, retrieval or code change, compares against a baseline and blocks the change if a metric drops below a threshold. Cheap deterministic checks run on every commit; expensive model-based evals run on a schedule or on demand.

## Hinglish me samjho
- Prompt me ek line badli to 3 cases theek, 2 bigad sakte hain. Eval se pata chalta hai.
- Sasta test har commit pe, mehnga model eval kabhi kabhi ya manually.
- Thresholds likho: 'faithful 0.95 se neeche gaya to merge nahi'.

## Examples

**Example 1: CI**
Har PR pe unit tests aur lint. Model wala eval GitHub Actions me manual trigger se chalta hai aur results ek alag branch pe publish hote hain.

**Example 2: Threshold**
Baseline correct 0.97. Naya prompt 0.90 deta hai. Gate fail, merge band.

## Why it matters
It is how teams change LLM systems safely.

## Interview questions

**Why not run the full eval on every commit?**
Model calls cost money and time and hit rate limits. Split into fast deterministic checks per commit and heavier evals on demand.

**What if the model provider updates the model?**
Pin versions where possible and run the eval regularly, because behaviour can drift.

## Connection to my projects
P2 runs long evaluations on GitHub Actions and publishes results to an eval-results branch.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-bootstrap-confidence-intervals) | [Next](../06-ab-testing)
