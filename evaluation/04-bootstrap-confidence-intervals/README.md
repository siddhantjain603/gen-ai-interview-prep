# Confidence intervals and bootstrap

> **Ek line me:** Chhote dataset pe ek number kaafi nahi. Uske saath ek range batao jisme asli value hone ki sambhavna ho.

## Definition
A confidence interval shows the uncertainty of a metric from a finite sample. A bootstrap resamples the questions with replacement many times, recomputes the metric each time and uses the middle 95% of the results as the interval. Wide intervals mean small gaps between systems are not meaningful.

## Hinglish me samjho
- 30 sawal me 28 sahi = 0.93. Par agle 30 sawal me 0.80 bhi aa sakta hai. Range batati hai ki number kitna pakka hai.
- Bootstrap: sawal me se random uthao (wapas daalke), metric nikalo, 1000 baar karo, beech ka 95% lo.
- Seed fix karo taaki result dobara wahi aaye.

## Examples

**Example 1: Ek 28/30 ka range**
28 sahi 30 me (0.93). Ek standard (Wilson) interval lagbhag 0.79 se 0.98 deta hai. Isliye 0.93 aur 0.97 me fark batana mushkil hai.

**Example 2: Do systems**
System A MRR 0.66 (interval 0.51 se 0.80), system B 0.70. Intervals overlap karte hain, to B behtar hai ye claim nahi kar sakte.

## Why it matters
It separates people who report numbers from people who understand them.

## Interview questions

**Why not just report the average?**
It hides how uncertain it is on a small dataset and invites over-claiming.

**What is a limitation of the bootstrap here?**
It only reflects the sample you have. If the questions are not like real traffic, the interval does not capture that.

## Connection to my projects
P2 and P3 report seeded bootstrap intervals.

## Sources
- Efron (1979): Bootstrap Methods: Another Look at the Jackknife (no link; not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-golden-datasets) | [Next](../05-regression-testing)
