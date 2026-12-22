# How do you monitor an LLM application in production?

## Why they ask
Checks whether you know LLM apps fail silently: no exception, just a worse answer.

## How to structure your answer
1. System metrics: latency percentiles, error rate, rate-limit hits, cost
2. Traces: per-stage timing, inputs, retrieved passages, model, tokens
3. Quality: sampled human or judge review, user feedback
4. Safety: guard flags, injection blocks, PII leaks
5. Drift and alerts: thresholds and on-call

## Model answer (English, say this)
I monitor on three levels. System level: request rate, error rate, p50/p95/p99 latency, time to first token, token usage and cost per request, and provider errors such as rate limits. Pipeline level: a trace for each request with retrieval results, prompt version, model used, fallback taken and per-stage latency. Quality level: a sampled slice of production traffic scored by an LLM judge from another provider plus periodic human review, user thumbs and escalation rate, because quality failures raise no exceptions. I add safety signals such as how often the guard flags content. Alerts fire on thresholds, for example p95 latency, error rate, a rise in abstentions or a fall in the judge score, and every alert links to the traces needed to debug it.

## Hinglish me samjho
- LLM app aksar bina error ke kharab jawab deta hai, isliye quality ko alag se naapna padta hai.
- Teen level: system, pipeline (trace), quality.
- Alert ke saath trace ka link ho, warna debug mushkil.

## Follow-up questions and how to answer

**What goes in a trace?**
Request id, prompt and index versions, retrieved passage ids and scores, model and fallback used, token counts, per-stage latency and the final answer. Redact PII in logs.

**How do you know quality dropped without labels?**
Score a sample with a judge, watch proxy signals such as abstention rate, thumbs down, retries and escalations, and compare to the baseline from your offline eval.

**Which tools?**
Any tracing or observability stack works (OpenTelemetry-based tools, LangSmith, Langfuse or your own logs). The design matters more than the vendor.

## Common mistakes
- Monitoring only uptime and latency.
- Logging raw user data with PII.
- No baseline to compare against.

## From my projects (be honest about what was and was not done)
P2 returns a per-stage latency trace and the grounding verdict with every answer. Production-style sampling and alerting is not built, so describe it as a design.

## My own follow-ups
- Q: 
  A: 

---
[Previous](01-rag-prototype-to-production.md) | [Next](03-reduce-llm-cost.md)
