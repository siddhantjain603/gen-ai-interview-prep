# Should we self-host an open model or use a hosted API?

## Why they ask
A trade-off question: they want criteria, not a fixed answer.

## How to structure your answer
1. Quality needs on your task
2. Cost at your volume
3. Latency and throughput control
4. Privacy and compliance
5. Operations effort and risk

## Model answer (English, say this)
It depends on the task and volume, so I compare on an evaluation set. Hosted APIs give top quality, no ops work and elastic capacity, but pay-per-token cost, rate limits, data leaving your boundary and dependence on the vendor. Self-hosting gives data control, predictable cost at high steady volume, the freedom to quantise, fine-tune and tune latency, but needs GPUs, an inference engine, monitoring, scaling and on-call work. I would start with an API to learn what the product needs, evaluate open models on the same eval set, and move specific high-volume or sensitive workloads to self-hosting when the numbers and requirements justify the operations cost. A gateway layer lets me switch per route.

## Hinglish me samjho
- Eval set pe compare karo: quality, cost, latency, privacy, ops.
- Chhote volume pe API sasti padti hai, bade steady volume pe self-host.
- Beech ka rasta: gateway se alag routes alag models.

## Follow-up questions and how to answer

**When does self-hosting win on cost?**
At high, steady volume where GPUs stay well utilised. At low or spiky volume, idle GPUs make it more expensive than pay-per-token.

**What do you need to run it?**
GPUs, an inference engine with continuous batching, monitoring, autoscaling, model updates and security patches.

**What is a hybrid approach?**
Route sensitive or high-volume tasks to a self-hosted model and the hardest requests to a hosted frontier model.

## Common mistakes
- Choosing based on hype or on cost per token alone.
- Ignoring the engineering time to operate GPUs.

## From my projects (be honest about what was and was not done)
P2 uses hosted free-tier models via LiteLLM with a fallback chain, which is a small version of the gateway idea.

## My own follow-ups
- Q: 
  A: 

---
[Previous](12-human-in-the-loop-agents-production.md) | [Next](14-versioning-prompts-models-data.md)
