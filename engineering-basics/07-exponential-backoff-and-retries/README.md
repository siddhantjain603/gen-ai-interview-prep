# Exponential backoff and retries

> **Ek line me:** Temporary error pe dobara try karo, par har baar pehle se zyada wait karke aur thoda random wait jodkar, taaki server ko saans mile.

## Definition
A retry re-sends a failed request in the hope that the failure was temporary. Exponential backoff increases the wait between attempts (for example 1s, 2s, 4s, 8s). Jitter adds randomness to each wait so that many clients do not retry at the same moment. A good policy also has a maximum number of attempts, a maximum delay, and respects the server's `Retry-After` header.

## Hinglish me samjho
- Timeout, 429 (rate limit), 5xx jaise errors aksar temporary hote hain. Dobara try karne se chal sakte hain.
- 400, 401, 403, 404, 422 retry se theek nahi hote, kyunki request hi galat hai.
- Backoff: wait 1s, 2s, 4s, 8s... Har baar double.
- Jitter: wait me random hissa. Bina jitter ke hazaron clients ek saath retry karte hain (thundering herd).
- Limits: max attempts, max delay cap, total timeout. `Retry-After` aaye to wahi follow karo.

## Jitter ka example
100 users ek saath fail hue (server 1 second ke liye atka).
- **Bina jitter:** sab 1s baad retry karte hain, to server pe ek saath 100 requests. Server phir atakta hai. Sab 2s baad phir ek saath 100. Har baar wahi bheed.
- **Jitter ke saath:** har user 1s ke aas-paas random wait karta hai (0.5s se 1.5s ke beech). Kuch 0.6s pe, kuch 0.9s pe, kuch 1.4s pe aate hain. Requests 1 second me phail jaati hain, server ek saath nahi, thoda-thoda sambhalta hai.
- Cinema ki exit ki tarah: sab ek saath dhakke maarein to gate jam, thoda-thoda nikle to aaram se.

```python
import random, time

def call_with_retry(fn, max_attempts=4, base=1.0, cap=30.0):
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except TransientError:
            if attempt == max_attempts:
                raise
            delay = min(cap, base * 2 ** (attempt - 1))
            time.sleep(random.uniform(0, delay))  # full jitter
```

## Dhyan dene wali baatein
- **Retry storm:** agar client, gateway aur service teeno 3 baar retry karein to ek request 27 calls ban sakti hai. Retry ek hi layer me rakho.
- **Sirf idempotent calls retry karo** (ya idempotency key ke saath). Dekho [Idempotency](../06-idempotency/README.md).
- **Circuit breaker:** agar service lagatar fail ho rahi hai to kuch der retry band karke seedha error do.
- **LLM apps:** 429 aur 5xx aam hain. Fallback model rakho. Streaming me beech me fail ho jaye to aadha jawab user ko ja chuka hota hai, to dhyan se handle karo.
- Retry ke saath **timeout** bhi zaroori hai, warna ek atki call retry tak pahunchti hi nahi.

## Why it matters
Bina retry ke chhoti temporary failures user ko error bana dete hain. Galat retry (turant, bina limit, bina jitter) chhoti dikkat ko bada outage bana sakta hai, aur LLM calls me paisa bhi jalata hai.

## Interview questions

**What is exponential backoff and why add jitter?**
Backoff doubles the wait after each failure so a struggling server gets time to recover. Jitter randomises the wait so many clients do not retry in lockstep and create synchronized spikes (a thundering herd).

**Which errors do you retry and which not?**
Transient ones: timeouts, connection errors, 429 and 5xx. Not client errors like 400, 401, 403, 404 or 422, since the same request will fail again.

**How do you handle a 429 from an LLM API?**
Respect `Retry-After` if present, otherwise use exponential backoff with jitter, cap the attempts, and consider a fallback model or queueing the work.

**What is a retry storm?**
When several layers each retry, the number of calls multiplies and overloads a service that is already struggling. I retry in one layer, with a cap, and add a circuit breaker.

**Is it safe to retry any request?**
No. Only idempotent operations, or ones with an idempotency key, because the first attempt may have succeeded even if the response was lost.

**What is a circuit breaker?**
It stops calling a dependency for a while after repeated failures, returns a fast error or fallback, then probes carefully to see whether it has recovered.

## Connection to my projects
Honest status, checked in the code:
- **brand-guardian:** the Azure OpenAI client is created with `max_retries=2` and a 120s timeout, so the SDK retries transient errors itself. The auditor also re-asks the model once if its reply is not valid JSON (that is a validation retry, not a network retry). I have not added my own backoff, jitter or a circuit breaker.
- **resume-guard and apply-agent:** the Groq client is created with `max_retries=0`, so there is no automatic network retry. resume-guard has a validation retry loop (bad model output is sent back with the errors), which is a different thing from network backoff.
- **semantic-cache-assistant:** retries are configurable through `GROQ_MAX_RETRIES` in settings.
- **system-design-mentor:** has its own rate limiter that returns 429 with `retry_after_seconds`, which is the server side of this topic.
- Gap I can say plainly: I rely on SDK retries in places and have none in others, and I have not written a custom backoff-with-jitter wrapper or tested behaviour under real 429s.

## Sources
- [AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) (found through search, not read in full)
- [MDN: Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After) (found through search, not read in full)
- Circuit breaker pattern, LLM provider retry behaviour and the "full jitter" variant: written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-idempotency/README.md) | [Next](../08-semantic-caching/README.md)
