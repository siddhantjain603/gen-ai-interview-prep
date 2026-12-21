# Time to first token (TTFT)

> **Simple me:** Request bhejne se pehla token aane tak ka time. Chat me yahi 'response shuru hone' ka feel deta hai.

## What it is
TTFT is the time from sending the request to receiving the first output token. It is queue time plus prefill time, so it grows with prompt length and with load. Streaming the answer lets users read while the rest is generated.

## Why it matters
It decides how responsive a chat or voice product feels, even when the full answer takes several seconds.

## Interview questions

**What affects TTFT?**
Prompt length (prefill work), queueing when the system is busy, and whether a prefix cache already holds part of the prompt.

**How do you lower TTFT?**
Shorter prompts, prefix caching, chunked prefill, more capacity or smarter routing, and a smaller or quantised model.

## Connection to my projects
P2: tracing is per stage today; TTFT is not measured separately and could be added to the API response.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../08-quantization) | [Next](../10-inter-token-latency)
