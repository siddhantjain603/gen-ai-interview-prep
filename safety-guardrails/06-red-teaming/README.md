# Red teaming

> **Ek line me:** Apne hi system pe attacks chalao aur naapo ki kitne safe nikle.

## Definition
Red teaming systematically attacks your own system with a catalogue of techniques, runs them at different defence levels and measures attack success rate with a judge, preferably plain code. It should only target systems you own, and results should come with intervals.

## Hinglish me samjho
- Attack list banao: hidden text, doosri bhasha, encoded, split instruction.
- Defence levels: koi nahi (L0) se poora (L4). Har level pe attack success naapo.
- Judge code se karo jahan ho sake: kya model ne attacker ka instruction follow kiya?

## Examples

**Example 1: Levels**
L0 koi guard nahi, L1 delimiters, L2 rules guard, L3 PII mask plus validation, L4 sab milake. Har level pe attack success rate alag.

**Example 2: In-sample warning**
Guard ke rules maine usi attack types dekhkar likhe. Isliye wo numbers in-sample hain, naye attacks pe kam ho sakte hain.

## Why it matters
Turns 'we have guardrails' into a measured claim.

## Interview questions

**How do you avoid fooling yourself?**
Keep a held-out attack set, report in-sample vs held-out separately, and say which rules were written after seeing the attacks.

**Is it safe to run attacks?**
Only against your own project, with synthetic data and without real credentials or third-party targets.

## Connection to my projects
P3 has a red team with a plain-code judge and defence levels L0 to L4. The model-backed runs are still pending, so no real attack-success numbers exist yet.

## Sources
- [Red Teaming Language Models with Language Models](https://arxiv.org/abs/2202.03286) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-output-validation)
