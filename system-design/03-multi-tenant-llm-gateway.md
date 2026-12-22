# Design a multi-tenant LLM gateway

## Why they ask
Tests platform thinking: shared infrastructure, fairness, cost control, failover and observability.

## Clarifying questions to ask first
- Who are the tenants (teams, products, external customers)?
- Which providers and models must be supported?
- Required features: budgets, rate limits, fallback, caching, logging, guardrails?
- Latency overhead allowed and availability target?
- Data rules: can prompts be logged, any regional restrictions?

## Requirements
- One API in front of several providers and models
- Per-tenant keys, rate limits and budgets
- Fallback and load balancing across deployments
- Usage and cost attribution
- Low added latency, high availability

## Estimates (say them aloud)
- Example (made-up): 20 teams and 2 million requests a day is about 23 requests per second on average (2,000,000 / 86,400), with bursts several times higher.
- Gateway overhead budget: a few milliseconds to tens of milliseconds, small next to a model call of seconds.
- Usage records: one record per request with tenant, model, tokens, latency and status; 2 million rows a day is easy for a columnar store or a time-series database.

## Architecture
1. Gateway layer: authenticates the tenant key, normalises the request to one schema, applies guardrails and policy, checks rate limit and budget.
2. Router: picks provider and model by rule (tenant plan, task type, health), with retries, backoff and fallbacks.
3. Cache: exact cache and optionally a semantic cache per tenant.
4. Provider adapters translate to each vendor's API.
5. Usage pipeline: stream request metadata to a queue and store, power dashboards, alerts and billing.
6. Control plane: manage keys, quotas and routing config without redeploying.

```
Tenant app -> Gateway (auth, schema, guard) -> Limits/Budget -> Cache
      -> Router -> Provider A / Provider B / Self-hosted
      -> response (stream) -> Usage events -> Queue -> Store -> Dashboards, billing
Control plane: tenants, keys, quotas, routes
```

## Key decisions and trade-offs
- Token-based limits (tokens per minute) rather than request counts, because cost follows tokens.
- Per-tenant budgets with soft alerts and hard stops.
- Circuit breaker per provider and weighted routing for gradual shifts.
- Streaming pass-through to avoid buffering and added latency.
- Logging prompts only where policy allows; redact PII by default.

## Failure modes
- A provider outage: circuit breaker opens and traffic moves to the fallback; the fallback must be evaluated for that tenant's task.
- A noisy tenant: per-tenant limits and queues so one team cannot starve others.
- Gateway down: run several replicas behind a load balancer and keep it stateless; store counters in a fast shared store.
- Key leaks: short-lived or scoped keys, rotation, anomaly alerts on usage.

## Evaluation and monitoring
- Request rate, error rate by provider and tenant, fallback rate, latency overhead of the gateway, token usage and spend by tenant, budget alerts, cache hit rate.

## Cost levers
- Caching, routing easy requests to cheaper models, batch routes for offline jobs, committed capacity for steady load.

## Follow-up questions and how to answer

**Why count tokens and not requests for limits?**
One request can use 100 tokens or 100,000. Provider limits and cost are token based.

**How do you do streaming with token accounting?**
Count input tokens up front and accumulate output tokens from the stream, then record the final usage when the stream ends. Handle clients that disconnect early.

**Build or buy?**
Start with an existing gateway or open source proxy and add policies. Build custom only for requirements that existing tools cannot meet.

## Hinglish me samjho
- Gateway = ek jagah jahan auth, limit, budget, fallback aur logging lagte hain.
- Token-based limits, per-tenant budgets, circuit breaker per provider.
- Control plane alag rakho taaki config badalne par redeploy na ho.
- Failover model ko bhi eval karo.

## From my projects (be honest)
P2's LiteLLM fallback chain is a small in-process version. It has no budgets or tenants, so present the gateway as design knowledge.

## My own notes
- 

---
[Previous](02-document-qa-1m-documents.md) | [Next](04-agent-with-human-approval.md)
