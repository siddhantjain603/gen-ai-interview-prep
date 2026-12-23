# Time to first token (TTFT)

> **Ek line me:** Request bhejne se pehla token aane tak ka time. Chat me yahi 'response shuru hone' ka feel deta hai.

## Definition
TTFT is the time from sending the request to receiving the first output token. It is queue time plus prefill time, so it grows with prompt length and with load. Streaming the answer lets users read while the rest is generated.

## Hinglish me samjho
- TTFT = request bhejne se pehla token aane tak ka time. Order dene ke baad pehli dish aane ka time.
- Ye line me intezaar + prefill hai, isliye lamba prompt = zyada TTFT.
- Chat me user ko isi se 'response shuru ho gaya' ka feel aata hai, chahe poora jawab baad me aaye.

## Examples

**Example 1: Lamba prompt (made-up numbers)**
8,000 token ka prompt: prefill lambi, TTFT 2 s. Wahi prompt prefix cache ke saath: TTFT 0.3 s, kyunki prefill ka zyada hissa pehle se ho chuka hai.

**Example 2: Streaming ka faida**
Poora jawab 6 s me aata hai, par pehla token 0.5 s me. Streaming se user padhna shuru kar deta hai aur wait kam lagta hai.

## Why it matters
It decides how responsive a chat or voice product feels, even when the full answer takes several seconds.

## Interview questions

**What affects TTFT?**
Prompt length (prefill work), queueing when the system is busy, and whether a prefix cache already holds part of the prompt.

**How do you lower TTFT?**
Shorter prompts, prefix caching, chunked prefill, more capacity or smarter routing, and a smaller or quantised model.

## Connection to my projects
P2: tracing is per stage today; TTFT is not measured separately and could be added to the API response.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../08-quantization) | [Next](../10-inter-token-latency)
