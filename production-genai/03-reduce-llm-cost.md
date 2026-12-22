# How would you reduce LLM cost without hurting quality?

## Why they ask
Tests whether you know where the cost comes from and can trade it off using evidence.

## How to structure your answer
1. Measure first: cost per request and per stage
2. Send fewer tokens: shorter prompts, better retrieval, prefix caching
3. Avoid calls: semantic and exact caching
4. Use cheaper models where quality allows: routing or cascades
5. Cap and monitor: budgets, limits, alerts

## Model answer (English, say this)
I start by measuring cost per request and which stage and prompt dominate it. Then, in order of safety: send fewer tokens, with tighter retrieval, reranking so fewer passages are needed, shorter system prompts and prefix caching for the stable part. Next, avoid calls entirely with a cache; a semantic cache can answer repeated questions, but I tune the distance threshold on hard negatives because a false hit is a wrong answer. Then route simple requests to a smaller model and escalate hard ones, and check the quality impact on my eval set before switching. Finally I set per-request token budgets and cost alerts. Every change is checked against the offline eval so I know quality did not drop.

## Hinglish me samjho
- Pehle naapo kahan kharcha ho raha hai.
- Order: kam tokens, call bachao (cache), sasta model, aur budget limit.
- Har change ke baad eval, warna 'sasta par kharab' ho jata hai.

## Follow-up questions and how to answer

**What are the risks of semantic caching?**
False hits: a similar-looking question with a different answer. Use hard negatives to set the threshold, key by tenant and context, add TTL and bypass for sensitive queries.

**How do you decide when to use a smaller model?**
Define a task-level quality bar on the eval set, test the smaller model, and route only the categories that meet it. Optionally escalate when a confidence or check signal is low.

**Is prompt caching the same as semantic caching?**
No. Prompt (prefix) caching reuses computation for an identical prompt start but still generates a new answer. Semantic caching skips the model when a similar question was answered.

## Common mistakes
- Switching to a cheaper model without evaluating.
- Caching without thinking about stale or wrong hits.
- Ignoring embedding and judge costs.

## From my projects (be honest about what was and was not done)
P1 is a semantic cache with a threshold chosen on hard negatives (0.25, F1 0.83). Its test set is small (13 queries), so call the result a method demonstration.

## My own follow-ups
- Q: 
  A: 

---
[Previous](02-monitoring-llm-app.md) | [Next](04-reduce-latency.md)
