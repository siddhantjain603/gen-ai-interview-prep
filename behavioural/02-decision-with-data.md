# Tell me about a decision you made using data.

## What they look for
Do you test assumptions, and can you show a trade-off with numbers?

## STAR story
**Situation.** In my semantic cache, a cached answer is returned when a new question is close enough to a stored one. The distance threshold decides how often that happens.

**Task.** Choose a threshold that does not return wrong answers, because a wrong cached answer is worse than a missed hit.

**Action.**
- I built a small set of 13 queries: 6 real paraphrases, 5 hard negatives (similar words, different meaning, for example resetting a username versus a password) and 2 easy negatives.
- I compared thresholds 0.15, 0.25, 0.30 and 0.50 with precision, recall and F1.
- I noticed that with only easy negatives every threshold from 0.25 to 0.50 looked perfect, so the hard negatives were what showed the real trade-off.

**Result.** 0.25 gave the best F1 (0.83). At 0.30 the cache served three wrong answers. I chose 0.25 and added a UI slider so a viewer can see the effect. I also state that 13 queries show the method, not a production number.

## Spoken version (60 to 90 seconds)
My cache returns a stored answer if the new question is close enough, so the threshold is the key decision. I tested it on 13 queries, including hard negatives such as 'reset my username' versus 'reset my password'. At 0.30 the cache gave three wrong answers; 0.25 gave the best F1 at 0.83, so I chose that. The lesson was that easy negatives hide the problem: every threshold looked perfect until I added hard negatives. The honest limit is that 13 queries is small, so I would collect more real questions and report intervals.

## Hinglish tips
- Decision ka evidence do: kaun se thresholds, kaunsa metric, kya mila.
- Hard negatives wala lesson yaad rakho, ye strong point hai.
- Chhote dataset ki limit khud bolo.

## Likely follow-ups
- Why precision over recall here?
- How would you scale the evaluation?
- What if users ask in another language?

## My own version
Write it in your own words here.

- 

---
[Previous](01-walk-through-your-projects.md) | [Next](03-bug-you-found.md)
