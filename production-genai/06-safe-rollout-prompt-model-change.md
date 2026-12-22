# How do you roll out a prompt or model change safely?

## Why they ask
Shows release discipline for non-deterministic systems.

## How to structure your answer
1. Version everything
2. Offline eval gate against a baseline
3. Shadow or canary release
4. Watch guardrail metrics
5. Fast rollback

## Model answer (English, say this)
I version prompts, models, retrieval settings and indexes together, so any answer can be reproduced. A change must first pass the offline eval against the current baseline with thresholds on the key metrics and no regression in important categories. Then I release gradually: shadow mode (run the new version in parallel without showing it), then a canary on a small share of traffic, watching quality samples, latency, cost, error rate and user feedback. If a guardrail metric worsens I roll back by switching the version flag, which must be one step. When a model provider updates a model, I treat it as a change too, pin versions where possible and rerun the eval regularly.

## Hinglish me samjho
- Version, eval gate, shadow/canary, guardrail metrics, rollback.
- Prompt bhi code hai: version control me rakho.
- Provider model update bhi ek change hai.

## Follow-up questions and how to answer

**What is shadow mode?**
The new version processes real requests in parallel but its output is only logged and compared, so users are not affected.

**What metrics gate a canary?**
Task success or judge score, error rate, latency percentiles, cost per request, abstention rate and user feedback. Pick them before the test.

**How do you roll back quickly?**
Keep the previous prompt, model and index versions deployable and switch by configuration, not by redeploying code.

## Common mistakes
- Editing the prompt in production without versioning.
- No baseline to compare to.

## From my projects (be honest about what was and was not done)
P2 runs evals on GitHub Actions and publishes results to a branch; version flags and canary are not built, so describe them as the design you would use.

## My own follow-ups
- Q: 
  A: 

---
[Previous](05-provider-outages-rate-limits.md) | [Next](07-handle-hallucinations-production.md)
