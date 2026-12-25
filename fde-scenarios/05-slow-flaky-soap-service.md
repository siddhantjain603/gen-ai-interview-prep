# A SOAP service takes eight seconds and often fails at month-end. How should the agent respond?

## Why they ask
A slow, flaky dependency is normal in enterprises. They want to see timeouts, failure containment and honest communication with the user, not a chatbot that hangs.

## How to structure your answer
1. Do not block the conversation: run slow calls in the background, show status
2. Timeouts, and retries only where safe
3. Circuit breaker after repeated failures
4. Fallback: a dated snapshot, clearly labelled
5. Protect the service: rate limit and queue at peak times
6. Tell the user the truth

## Model answer (English, say this)
First, I would not make the user stare at a spinner for eight seconds. The agent starts the call in the background, tells the user it is checking, and shows a pending status. I set a firm timeout, and I retry only calls that are safe to repeat, with a short bounded backoff and jitter, because retries at month-end make an overloaded service worse. After a number of consecutive failures a circuit breaker opens: for a while the agent stops calling the service at all and fails fast. For read requests like a balance lookup I can offer a fallback, a snapshot from a cache, but I always label it with its date and say it may be out of date. For writes I never fall back to a cache. I also rate-limit and queue my own calls at peak times so the agent does not add to the load. Throughout, the user gets plain messages about what is happening and what they can do next.

## Hinglish me samjho
- Slow call ko background me chalao, user ko "pending" dikhao.
- Timeout fix, retry sirf safe calls pe (aur thoda wait + jitter). Month-end me retry service ko aur girata hai.
- Baar baar fail ho to circuit breaker: kuch der call hi mat karo.
- Read ke liye purana snapshot de sakte ho, par date ke saath "historical" likh ke. Write ke liye kabhi nahi.

## Follow-up questions and how to answer

**Which calls are safe to retry?**
Reads, and writes that carry an idempotency key. A plain "create payment" is not safe.

**What does the circuit breaker do after it opens?**
It rejects calls right away for a cool-down period, then lets one test call through. If that succeeds, it closes.

**What if the stale snapshot misleads the user?**
That is why every fallback answer carries the as-of date and a plain warning, and why high-stakes actions (like a transfer) require a live check.

**How do you know it is the service and not the agent?**
Trace each tool call with its latency and status, and alert on p95 latency and error rate per dependency.

## Common mistakes
- Retrying immediately and repeatedly, which causes a retry storm.
- Showing cached data without saying it is old.
- Hiding the failure, so the user thinks the answer is current.
- Letting the agent call the failing service in a loop (see [runaway agents](02-runaway-agents.md)).

## From my projects (be honest about what was and was not done)
brand-guardian does the "tell the truth" part: it uses request timeouts, a polling deadline, a separate ERROR status that is never reported as a compliance FAIL, and returns 429 when too many audits are running. It has no circuit breaker or cache fallback.

## My own follow-ups
- Q: 
  A: 

---
[Previous](04-ibm-mq-as-agent-tool.md) | [Next](06-what-does-the-model-see.md)
