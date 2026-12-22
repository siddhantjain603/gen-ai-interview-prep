# How do you handle LLM provider outages and rate limits?

## Why they ask
Everyone depends on external APIs; they want to see resilience patterns.

## How to structure your answer
1. Timeouts and bounded retries with backoff and jitter
2. Fallback models or providers
3. Rate limiting and queues on your side
4. Circuit breaker and graceful degradation
5. Alerts and capacity planning

## Model answer (English, say this)
I set a timeout on every call and retry only transient errors with exponential backoff and jitter, with a small retry cap. If the primary model keeps failing or returns rate-limit errors, a fallback chain moves to a second model and then another provider; I make sure the fallback was evaluated, because a different model can behave differently. On my side I apply per-user rate limits and put heavy work in a queue so bursts do not hit the provider limit. A circuit breaker stops sending traffic to a failing provider for a short time. If everything fails, the app degrades gracefully, for example returning retrieved passages without a generated answer, and alerts the team. I also track provider limits, such as tokens per minute and per day, as capacity.

## Hinglish me samjho
- Timeout, retry with backoff, fallback, queue, circuit breaker, graceful degrade.
- Sirf transient errors retry karo. 400 error retry karne se theek nahi hota.
- Fallback model ko bhi eval karo.

## Follow-up questions and how to answer

**Why jitter?**
Without randomness many clients retry at the same moment and overload the provider again.

**What do you cache or store when a provider is down?**
Serve cached answers where safe and queue non-urgent work. Do not cache failed or empty answers.

**Limits per organisation or per key?**
Check the provider. Some limits apply per organisation, so extra keys inside the same organisation do not add capacity.

## Common mistakes
- Retrying forever.
- Retrying non-retryable errors.
- A fallback model nobody evaluated.

## From my projects (be honest about what was and was not done)
P2 has a LiteLLM fallback chain (Groq gpt-oss-120b, then gpt-oss-20b, then Gemini Flash-Lite). I hit the Groq free daily token limit during evaluation, which shaped how runs were scheduled.

## My own follow-ups
- Q: 
  A: 

---
[Previous](04-reduce-latency.md) | [Next](06-safe-rollout-prompt-model-change.md)
