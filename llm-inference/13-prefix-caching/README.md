# Prefix caching

> **Simple me:** Agar prompt ka shuruaati hissa same hai (system prompt, docs), to uska KV cache dobara use hota hai. TTFT aur cost dono girte hain.

## What it is
If many requests share the same start of the prompt, the engine keeps the KV cache of that shared prefix and skips its prefill. The match must be exact and from the first token. Hence the rule: put stable content (system prompt, examples, documents) first and the changing part (user question) last. Hosted APIs offer the same idea as prompt caching, usually with discounted cached tokens.

## Why it matters
It cuts TTFT and cost for chat with long system prompts, few-shot prompts, agents with long tool descriptions and RAG over a fixed document.

## Interview questions

**Why does prompt order matter for caching?**
Only an identical prefix can be reused. One changed token early in the prompt invalidates everything after it.

**How is prefix caching different from semantic caching?**
Prefix caching reuses computation for an identical prompt start but still generates a new answer. Semantic caching skips the model entirely when a similar question was already answered, which is risky if two questions only look similar.

## Connection to my projects
P1 is a semantic cache. P2 uses a semantic cache too. Prefix caching is a different layer and could be combined with them.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../12-prefill-vs-decode) | [Next](../14-paged-attention)
