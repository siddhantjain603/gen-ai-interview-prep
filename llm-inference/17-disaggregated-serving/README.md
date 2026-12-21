# Disaggregated serving

> **Simple me:** Prefill aur decode ko alag GPU pools pe chalana, taaki ek doosre ko slow na kare.

## What it is
Prefill and decode run on separate groups of GPUs. A request is prefilled on a prefill GPU, then its KV cache is sent to a decode GPU that generates the tokens. Each pool can use its own hardware, parallelism setting and scaling. Research systems include DistServe and Splitwise.

## Why it matters
On shared GPUs, long prefills delay decode steps and spoil ITL, and one setting cannot suit both phases. Separating them lets you meet TTFT and ITL targets together and often raises goodput.

## Interview questions

**What is the main cost?**
The KV cache must be moved between GPUs after prefill, so you need fast interconnects, and the system is more complex to operate.

**When is it worth it?**
At large scale with long prompts and strict latency targets. For small deployments a single pool with chunked prefill is simpler.

**Which problem does it fix?**
Prefill-decode interference: long prefills stalling other users' token generation.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../16-speculative-decoding) | [Next](../18-kv-aware-routing)
