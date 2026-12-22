# Tell me about a time you found a gap in your own work and fixed it.

## What they look for
Self-critique and initiative.

## STAR story
**Situation.** My RAG project's grounding check flagged nothing on the dev split.

**Task.** Find out whether the check works at all.

**Action.**
- I realised that 'flagged nothing' could mean the answers were good or the check was useless, and the dev set could not tell the difference.
- I built a stress test: 90 cases with known labels, where answers are wrong on purpose (fabricated, or taken from the wrong source) alongside clean ones.
- I ran it with a judge from a different provider and handled rate limits, so no case was left unknown.

**Result.** The check flagged 30 of 30 fabricated answers and 25 of 30 wrong-source ones, with 3 of 30 false alarms on clean answers. It missed 5 wrong-source cases, which I report.

## Spoken version (60 to 90 seconds)
My grounding check flagged nothing on the dev set, which could mean good answers or a useless check. To find out I built a stress test of 90 cases with known labels: clean answers, deliberately fabricated answers and answers from the wrong source. The check caught all 30 fabricated ones and 25 of 30 wrong-source ones, and falsely flagged 3 of 30 clean ones. So it works, but it is not perfect, and I report both the misses and the false alarms.

## Hinglish tips
- Problem: 'kuch flag nahi hua' ka matlab kuch nahi tha.
- Solution: labelled galat jawab banao.
- Result me misses bhi batao.

## Likely follow-ups
- Why were wrong-source answers harder?
- How would you improve the check?

## My own version
Write it in your own words here.

- 

---
[Previous](05-honest-measurement.md) | [Next](07-constraints-and-tradeoffs.md)
