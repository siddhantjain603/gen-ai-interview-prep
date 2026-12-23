# API Management as an LLM gateway

> **Ek line me:** Apps ke aur Azure OpenAI ke beech ek gateway: limits, load balancing, usage logs, ek hi jagah.

## Definition
Azure API Management can sit in front of Azure OpenAI deployments as a gateway. It can enforce per-client token limits, emit token-usage metrics for chargeback, load balance across several backends or regions with retry and circuit breaking, and centralise authentication. Specific policy names for token limits and metrics have changed over time, so check the current docs.

## Hinglish me samjho
- Gateway ek jagah hai jahan limit, logging aur failover lagta hai, har app me alag code nahi.
- Token limit per team: ek team saara quota nahi kha sakti.
- Ek backend 429 de to doosre backend ko traffic bhejo.

## Examples

**Example 1: Team budget**
Team A ko 100K TPM, team B ko 50K TPM. Gateway har key pe limit lagata hai aur token usage log karta hai.

**Example 2: Failover**
Region 1 ki deployment 429 de rahi hai. Gateway request ko region 2 ki deployment pe bhej deta hai.

## Why it matters
The 'multi-tenant LLM gateway' idea comes up in design rounds.

## Interview questions

**Why a gateway instead of limits in each app?**
One enforcement point means consistent limits, shared failover, central logging and cost attribution, and no secrets spread across apps.

**What are the downsides?**
Another hop of latency, another component to run and secure, and a possible single point of failure unless it is highly available.

## Connection to my projects
In P2 I use LiteLLM for fallback inside the app, which is a small, in-process version of the same idea.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../08-cost-and-capacity) | [Next](../10-observability-evaluation)
