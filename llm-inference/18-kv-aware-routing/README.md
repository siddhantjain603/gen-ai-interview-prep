# KV-aware routing

> **Ek line me:** Load balancer dekhta hai ki kis replica ke paas is request ka prefix cache pehle se hai, aur wahin bhejta hai.

## Definition
With many replicas, round-robin sends similar requests to different machines, so each one recomputes the same prefix. A KV-aware router tracks which replica holds which cached prefixes and sends the request where the most of its prefix is already cached, while still watching load. Inference stacks such as NVIDIA Dynamo and llm-d offer this kind of routing.

## Hinglish me samjho
- Kai replicas hon to router dekhta hai ki kis replica ke paas is request ka prefix cache pehle se hai, aur wahin bhejta hai.
- Doctor ke paas patient ki file pehle se ho to usi doctor ko bhejo. Round-robin me har baar naya doctor, file dobara banani padti hai.
- Dhyan rakho ki ek replica pe sab bhej doge to wo overload ho jayega, isliye load bhi dekhna padta hai.

## Examples

**Example 1: Chat session**
Ek user ki chat replica B pe chal rahi thi. Agla message B ko bhejo, kyunki uska purana prefix wahin cached hai.

**Example 2: Round-robin ka hit rate**
3 replicas me round-robin se same prefix wale request ka cache hit lagbhag 1/3 ho jata hai. KV-aware routing me ye kaafi zyada ho sakta hai.

## Why it matters
It raises prefix cache hits across a fleet, which lowers TTFT and GPU work. It adds a trade-off: sending everything to the cache holder can overload it.

## Interview questions

**Why is round-robin bad for prefix caching?**
It spreads requests with the same prefix over all replicas, so hit rates drop to roughly one over the number of replicas.

**What is the trade-off?**
Cache locality against load balance. The router must weigh both, or one hot replica becomes a bottleneck.

## Sources
- [NVIDIA Dynamo (GitHub)](https://github.com/ai-dynamo/dynamo) (not re-checked)
- [llm-d project](https://llm-d.ai) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../17-disaggregated-serving) | [Next](../19-expert-parallelism)
