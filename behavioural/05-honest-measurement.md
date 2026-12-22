# Tell me about a time you had to be careful with data or results.

## What they look for
Integrity: not overfitting to the test set, and stating what was tuned.

## STAR story
**Situation.** My projects have dev and test splits, and the test split is meant to be run once.

**Task.** Report numbers that can be trusted.

**Action.**
- I tuned only on the dev split and ran the test split once at the end.
- Before the test run in my RAG project I improved the HyDE prompt and fixed an empty-passage bug using dev results, so I wrote that in the README instead of leaving it out.
- In the resume guard project, while debugging I accidentally saw the offline guard numbers for the test split once. I deleted that output, tuned nothing based on it, and will still run the test split once at the end.

**Result.** The README says exactly what was tuned and when, and reported guard improvements are marked as in-sample.

## Spoken version (60 to 90 seconds)
My rule is to tune on dev and run the test split once. In my RAG project I improved a prompt and fixed a bug after seeing dev results but before the test run, so I stated that in the README. In another project I accidentally saw some test-split numbers while debugging; I discarded them, did not tune on them, and still plan to run the test split once. I also label results from rules I wrote after seeing the attacks as in-sample. It costs some polish but it keeps the numbers believable.

## Hinglish tips
- Dev/test discipline aur disclosure, dono bolo.
- Accident ko chhupao mat, bata do ki kya kiya.
- In-sample vs held-out ka fark batao.

## Likely follow-ups
- Why does it matter?
- What would you do if the test result disappointed you?

## Note
Say the resume-guard story only as it really happened for you.

## My own version
Write it in your own words here.

- 

---
[Previous](04-technical-challenge.md) | [Next](06-owning-a-gap.md)
