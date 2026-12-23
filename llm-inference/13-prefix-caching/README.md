# Prefix caching

> **Ek line me:** Agar prompt ka shuruaati hissa same hai (system prompt, docs), to uska KV cache dobara use hota hai. TTFT aur cost dono girte hain.

## Definition
If many requests share the same start of the prompt, the engine keeps the KV cache of that shared prefix and skips its prefill. The match must be exact and from the first token. Hence the rule: put stable content (system prompt, examples, documents) first and the changing part (user question) last. Hosted APIs offer the same idea as prompt caching, usually with discounted cached tokens.

## Hinglish me samjho
- Agar kai requests ka shuru ka hissa same hai (system prompt, examples, document), to uska KV cache ek baar banao aur baar baar use karo.
- Match exact aur pehle token se hona chahiye. Isliye same rehne wali cheezein pehle, badalne wali (user ka sawal) baad me.
- TTFT aur cost dono girte hain. Hosted APIs ise prompt caching kehti hain.

## Examples

**Example 1: Lamba system prompt**
3,000 token ka system prompt aur 20 token ka user sawal. 1,000 requests me wo 3,000 token ka prefill baar baar nahi, ek baar compute hota hai.

**Example 2: Galat vs sahi order**
Galat: user sawal pehle, system prompt baad me. Pehla hi token alag, to cache miss. Sahi: system prompt pehle, sawal baad me, to prefix match hota hai.

## Why it matters
It cuts TTFT and cost for chat with long system prompts, few-shot prompts, agents with long tool descriptions and RAG over a fixed document.

## Interview questions

**Why does prompt order matter for caching?**
Only an identical prefix can be reused. One changed token early in the prompt invalidates everything after it.

**How is prefix caching different from semantic caching?**
Prefix caching reuses computation for an identical prompt start but still generates a new answer. Semantic caching skips the model entirely when a similar question was already answered, which is risky if two questions only look similar.

## Connection to my projects
P1 is a semantic cache. P2 uses a semantic cache too. Prefix caching is a different layer and could be combined with them.

## Sources
- [vLLM docs: Automatic Prefix Caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html) (not re-checked)
- [SGLang (RadixAttention)](https://arxiv.org/abs/2312.07104) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../12-prefill-vs-decode) | [Next](../14-paged-attention)
