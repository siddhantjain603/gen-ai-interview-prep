# What are the weaknesses of your projects?

## What they look for
Self-awareness. A mature engineer names limits first.

## STAR story
**Situation.** Every project has known limits.

**Task.** Show that I know them and have a plan.

**Action.**
- Semantic cache: 13-query threshold set, linear scan, cache key is only the question.
- RAG assistant: small custom set with wide intervals, the grounding check misses 5 of 30 wrong-source answers, no API auth.
- Resume guard: synthetic data, rule-based guard, model-backed evaluation pending.
- Apply agent: built and tested offline with fake models, real runs pending.

**Result.** Each limit has a next step.

## Spoken version (60 to 90 seconds)
I would rather tell you the limits. My cache threshold was tuned on only 13 queries and uses a linear scan. My RAG evaluation set is small, so intervals are wide, and the grounding check missed 5 of 30 wrong-source answers. The resume guard works on synthetic data and its rules can miss new attack styles. The agent has only run with fake models so far. For each I know the next step: more real questions, intervals, a held-out attack set and real-API runs.

## Hinglish tips
- Limits khud pehle bolo.
- Har limit ke saath next step.
- Kuch 'fake' ya 'offline' hai to wahi bolo.

## Likely follow-ups
- Which is the most serious?
- What would you do first?

## My own version
Write it in your own words here.

- 

---
[Previous](08-why-switch.md) | [Next](10-using-ai-to-build.md)
