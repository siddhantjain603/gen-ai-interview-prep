# Tell me about a production issue or bug you faced and how you fixed it.

## Why they ask
A behavioural question. They look for ownership, debugging method and honesty.

## How to structure your answer
1. Situation: one sentence of context
2. Impact: who or what was affected
3. Diagnosis: how you found the cause
4. Fix and prevention
5. What you learned

## Model answer (English, say this)
Use the STAR shape and pick an example you really lived. Below are true examples from my projects. P1: the in-memory fallback of the cache returned a field named distance while the chat service read vector_distance, so a cache hit through the API without Redis would have raised a KeyError. I found it by reading the code while writing notes, fixed the field name, added a regression test, and moved the nearest-match logic into one shared module so the two copies cannot drift. P2: the Docker image build failed on a small disk because the locked torch was the CUDA build with several GB of nvidia packages, and a recursive chown duplicated a layer. I rewrote the Dockerfile to use the CPU wheel, remove the nvidia packages in the same build step and avoid the recursive chown, then built and ran it. P2 evaluation: the free-tier daily token limit cut a run short, so I spaced calls, added progress and fail-fast behaviour and ran the splits on different days.

## Hinglish me samjho
- Real example lo, banaa ke nahi. Neeche P1, P2 ke sachche examples hain.
- STAR: situation, impact, kaise dhundha, fix, kya seekha.
- Galti ko seedha bolo aur prevention batao, ye achha impression deta hai.

## Follow-up questions and how to answer

**What would you do differently?**
Write a test for the fallback path when I first built it, and check the image size early in the Docker work.

**How did you make sure it would not happen again?**
A regression test for the bug, one shared implementation instead of two copies, and notes on the disk and build assumptions.

**What was the impact?**
Be honest: P1's live app was not affected because it used the other code path. Say that clearly rather than inflating it.

## Common mistakes
- Blaming others or the tools.
- Inflating the impact.
- No prevention step.

## From my projects (be honest about what was and was not done)
These are your real stories. Practise each in about 90 seconds.

## My own follow-ups
- Q: 
  A: 

---
[Previous](14-versioning-prompts-models-data.md)
