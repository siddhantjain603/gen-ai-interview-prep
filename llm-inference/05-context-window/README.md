# Context window

> **Ek line me:** Model ek baar me kitne tokens dekh sakta hai. Input aur output dono isi me aate hain.

## Definition
The context window is the maximum number of tokens the model can handle in one request, input plus output. Example for a 128K window: system prompt and tools 8K, conversation so far 71K, new message 4K, reserved for the reply 8K, leaving 37K free.

## Hinglish me samjho
- Context window = model ek baar me kitne tokens dekh sakta hai, input aur output dono milake. Ise model ki table ka size samjho.
- Table jitni badi, utna zyada saamaan, par kharcha bhi zyada: prefill slow, KV cache me zyada memory, aur beech ki baatein model bhool bhi sakta hai.
- Reply ke liye jagah pehle se chhodni padti hai.

## Examples

**Example 1: 128K window ka hisaab**
System + tools 8K, purani baatcheet 71K, naya message 4K, reply ke liye 8K. Kul 91K use hua, 128K - 91K = 37K free.

**Example 2: Document window se bada hai**
Document 200K tokens ka hai aur window 128K. Poora nahi bhej sakte. RAG se sirf kaam ke chunks bhejo, ya summary banao.

## Why it matters
A bigger window costs more. Prefill compute grows quickly with length, the KV cache grows linearly with length, and quality can drop for facts in the middle of a long prompt.

## Interview questions

**What happens when a conversation exceeds the window?**
You must shorten it: drop old turns, summarise them, or retrieve only the relevant parts (RAG). Which one to pick depends on whether old details still matter.

**Why not always fill the window?**
Cost and latency rise, the KV cache takes more GPU memory, and models can miss information buried in the middle. Shorter, relevant context is often better.

**Why reserve tokens for the reply?**
Output counts toward the same limit. If the prompt fills the window, the reply gets cut short.

## Connection to my projects
P2: RAG sends only 5 reranked passages, and parent-child retrieval has a 2000-token budget, so the prompt stays small.

## Sources
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-throughput) | [Next](../06-batching)
