# How do you handle hallucinations in production?

## Why they ask
A layered, measured answer is expected, not 'use a better prompt'.

## How to structure your answer
1. Prevent: retrieval and grounding prompt
2. Detect: grounding check, judge sampling
3. Contain: abstain, warn, citations, human review for risky domains
4. Measure: faithfulness metrics and stress tests
5. Learn: feed failures into the eval set

## Model answer (English, say this)
I use layers. To prevent: retrieve relevant sources, use a cite-or-abstain prompt, low temperature and instructions to ignore commands inside sources. To detect: a second check labels the answer as grounded, partial or unsupported against the sources, and a sample of traffic is scored by a judge from a different provider. To contain: unsupported answers are replaced with an abstention, partial ones carry a warning, and every claim has citations so users can verify; for high-risk domains a human reviews. To measure: I track faithfulness and false-abstention rates on a labelled set, and I stress test the checker with answers that are wrong on purpose so I know what it catches. Real failures go back into the eval set.

## Hinglish me samjho
- Rokne ki 5 layers: prevent, detect, contain, measure, learn.
- Checker ko bhi test karo: jaan-bujhkar galat jawab do aur dekho kitne pakde.
- Checker ki limits batao, wo bhi 100% nahi hai.

## Follow-up questions and how to answer

**What are the limits of the check?**
It can miss subtle errors and can raise false alarms, and it adds latency and cost. In my stress test it missed 5 of 30 wrong-source answers and falsely flagged 3 of 30 clean ones.

**Why not just abstain more?**
Over-abstaining makes the product useless. Track false abstention alongside faithfulness.

**What if the checker fails?**
Keep the answer and mark it unknown. A broken checker should not hide answers silently.

## Common mistakes
- Claiming hallucination is solved.
- Reporting faithfulness without false-abstention rate.

## From my projects (be honest about what was and was not done)
P2: grounding check and stress test (fabricated 30/30 flagged, wrong-source 25/30, clean 3/30 false alarms), dev and test numbers in the README.

## My own follow-ups
- Q: 
  A: 

---
[Previous](06-safe-rollout-prompt-model-change.md) | [Next](08-secure-llm-app.md)
