# How do you version and manage prompts, models and data?

## Why they ask
Reproducibility is a key difference between a demo and a product.

## How to structure your answer
1. Everything in version control or a registry
2. Pin model and dependency versions
3. Tie each eval result to the versions used
4. Config-driven releases
5. Changelog

## Model answer (English, say this)
Prompts live in version control like code, with a version id that is stored in every trace. I pin the model version and package versions, because a floating dependency or model can change behaviour; for example I pin LiteLLM to a known good version. Index builds are versioned with the corpus and chunking settings. Every eval result is stored with the exact prompt, model, index and code versions so I can reproduce it and compare releases. Releases are configuration changes, so rollback is one switch. I keep a changelog of what changed and what the eval showed.

## Hinglish me samjho
- Prompt = code. Version, trace me version id, eval result ke saath version.
- Model aur library pin karo.
- Release = config change, rollback ek switch.

## Follow-up questions and how to answer

**Why pin dependency versions?**
A new release can change behaviour or, in the worst case, be compromised. Pinning plus a lockfile makes builds reproducible and safer.

**How do you reproduce an old answer?**
Replay the stored trace with the same prompt, model, index and parameters. Remember that sampling can still vary unless temperature is zero.

**What goes in the registry?**
Prompts, model identifiers and settings, index builds, eval datasets and results.

## Common mistakes
- Prompts pasted into code without a version.
- Eval numbers with no record of what produced them.

## From my projects (be honest about what was and was not done)
P2 pins LiteLLM to 1.110.3 because releases 1.82.7 and 1.82.8 had a malware incident, and the eval results are stored with the run.

## My own follow-ups
- Q: 
  A: 

---
[Previous](13-self-host-vs-api.md) | [Next](15-tell-me-about-a-production-issue.md)
