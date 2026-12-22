# How would you take a RAG prototype to production?

## Why they ask
They want to see if you think beyond the notebook: quality gates, reliability, security, cost, monitoring and rollout.

## How to structure your answer
1. Quality: build a labelled eval set and set pass thresholds
2. Reliability: timeouts, retries, fallbacks, rate limits
3. Security and privacy: injection, PII, access control, secrets
4. Cost and latency: budgets, caching, smaller models
5. Observability: traces, metrics, quality sampling
6. Rollout: canary, versioning, rollback

## Model answer (English, say this)
First I would freeze a labelled evaluation set, with dev and test splits, hard negatives and unanswerable questions, and set pass thresholds for retrieval recall, faithfulness and abstention. Then I harden the service: timeouts, bounded retries with backoff, a model fallback chain and rate limits, inside an API with health checks and a container image. For security I treat retrieved text as untrusted, mask PII, keep secrets out of code and apply access control on documents. For cost and latency I set per-request token budgets, add a cache, and measure each stage. In production I log traces per stage, track latency percentiles, cost and quality on a sampled set, and alert on drops. I release behind a canary with versioned prompts and indexes and a rollback path. Finally I feed real failures back into the eval set.

## Hinglish me samjho
- Yaad rakho 6 cheezein: quality, reliability, security, cost/latency, observability, rollout.
- Notebook me chalna production nahi hota. Eval set aur thresholds pehle.
- Har cheez ke liye ek concrete example do (timeout, fallback, canary), sirf naam mat ginao.

## Follow-up questions and how to answer

**What would you measure before launch?**
Recall@k and MRR for retrieval, faithfulness and correctness for answers, abstention on unanswerable questions, plus p50 and p95 latency and cost per request, each with confidence intervals.

**How do you handle document updates?**
Re-index incrementally with versioned indexes, keep the old index until the new one passes the eval, and invalidate caches that depend on changed documents.

**What about access control?**
Filter retrieval by the user's permissions before passages reach the prompt. Never rely on the model to hide documents.

## Common mistakes
- Describing only the happy path and no failure handling.
- Saying 'we will evaluate' without naming metrics or thresholds.
- Forgetting document-level access control and cache invalidation.

## From my projects (be honest about what was and was not done)
P2 has an eval set, a fallback chain, a latency trace, a FastAPI service and a Docker image. It has no auth or rate limit yet; say that and name it as the next step.

## My own follow-ups
- Q: 
  A: 

---
[Next](02-monitoring-llm-app.md)
