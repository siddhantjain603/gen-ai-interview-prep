# Disaggregated serving

> **Ek line me:** Prefill aur decode ko alag GPU pools pe chalana, taaki ek doosre ko slow na kare.

## Definition
Prefill and decode run on separate groups of GPUs. A request is prefilled on a prefill GPU, then its KV cache is sent to a decode GPU that generates the tokens. Each pool can use its own hardware, parallelism setting and scaling. Research systems include DistServe and Splitwise.

## Hinglish me samjho
- Prefill aur decode ko alag GPU pools pe chalao. Restaurant me kitchen aur serving counter ki alag teams.
- Prefill GPU prompt padhta hai, phir KV cache decode GPU ko bhejta hai, jo tokens banata hai.
- Fayda: dono ek doosre ko slow nahi karte aur har pool apne hisaab se tune hota hai. Kharcha: KV cache ko GPUs ke beech bhejna padta hai.

## Examples

**Example 1: Alag scaling**
Prefill ke liye 4 GPUs ka pool, decode ke liye 8 GPUs ka pool. Jis pool ki zarurat badhe, sirf usko scale karo.

**Example 2: Interference nahi**
Ek user ne bahut lamba prompt bheja. Ek hi GPU pe hota to doosre users ke tokens atak jaate. Alag pools me decode chalta rehta hai.

## Why it matters
On shared GPUs, long prefills delay decode steps and spoil ITL, and one setting cannot suit both phases. Separating them lets you meet TTFT and ITL targets together and often raises goodput.

## Interview questions

**What is the main cost?**
The KV cache must be moved between GPUs after prefill, so you need fast interconnects, and the system is more complex to operate.

**When is it worth it?**
At large scale with long prompts and strict latency targets. For small deployments a single pool with chunked prefill is simpler.

**Which problem does it fix?**
Prefill-decode interference: long prefills stalling other users' token generation.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)
- [Splitwise: Efficient Generative LLM Inference Using Phase Splitting](https://arxiv.org/abs/2311.18677) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../16-speculative-decoding) | [Next](../18-kv-aware-routing)
