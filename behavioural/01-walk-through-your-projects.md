# Walk me through your best project.

## What they look for
Can you explain a problem, your design choices, results with honest limits, and what you would do next, in a clear order and on time?

## STAR story
**Situation.** I built four connected projects for a job switch: a semantic cache, a hybrid RAG assistant, a resume guard and an apply agent.

**Task.** Show that I can take GenAI systems from idea to something measured, not only demos.

**Action.**
- Pick one project and open with the problem and the user, in one sentence.
- Give the pipeline in 4 to 6 steps.
- Name the 2 decisions that mattered and the evidence behind each.
- Give the results with their limits.
- Say what you would do next.

**Result.** For the hybrid RAG assistant: dev and test numbers, the grounding check stress test, a Docker image that builds and runs, with the known gaps stated.

## Spoken version (60 to 90 seconds)
I will tell you about my hybrid RAG assistant. The problem: answers from a document set must be correct and traceable, and I wanted to compare retrieval strategies honestly instead of guessing. Eight variants run through one pipeline: BM25, dense, hybrid with rank fusion, reranking, HyDE and parent-child. I wrote gold questions first, tuned on a dev split and ran the test split once, with bootstrap intervals. The finding was that no strategy wins everywhere: reranking helped a lot on my custom corpus and nothing on SciFact. On top, answers cite sources and a grounding check can withhold unsupported answers. In a stress test with deliberately wrong answers it flagged all 30 fabricated ones and 25 of 30 wrong-source ones, with 3 of 30 false alarms on clean answers. Limits: the custom set is small, so intervals are wide, and there is no authentication on the API yet. Next I would add auth and rate limits and measure judge agreement with humans.

## Hinglish tips
- Problem -> pipeline -> 2 decisions -> results with limits -> next step. Bas yahi order.
- Numbers bolo par limit bhi saath me bolo, interviewer ko bharosa hota hai.
- Time 2 minute rakho. Zyada detail tabhi jab woh poochhe.

## Likely follow-ups
- Why did you choose that?
- What was hardest?
- What would you change?
- How did you test it?

## Note
Prepare the same 2-minute version for P1, P3 and P4. For P3 and P4, say 'built and tested offline' until real-API runs exist.

## My own version
Write it in your own words here.

- 

---
[Next](02-decision-with-data.md)
