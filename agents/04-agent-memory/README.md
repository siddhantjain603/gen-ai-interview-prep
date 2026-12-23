# Agent memory

> **Ek line me:** Short-term: abhi ki baatcheet aur state. Long-term: baad ke liye store kiya hua (DB ya vector store).

## Definition
Short-term memory is what is in the current context and graph state. Long-term memory is stored outside the context (database, vector store, summaries) and retrieved when needed. Large objects can live in a workspace and be referred to by name.

## Hinglish me samjho
- Context window chhoti hai, isliye sab kuch prompt me nahi daal sakte.
- Purani baatein summary ya vector store me rakho aur zarurat pe wapas lao.
- Bade documents ko naam do ($resume) aur prompt me sirf naam rakho.

## Examples

**Example 1: Short vs long**
Aaj ki chat ke messages short-term. 'User ko Python backend roles pasand hain' jaisi baat long-term me store.

**Example 2: Naam wale objects**
Resume 5,000 tokens ka hai. Har step me paste karne ki jagah '$resume' naam rakho aur tool ko naam do. Prompt chhota rehta hai.

## Why it matters
Memory design decides cost, privacy and how well an agent handles long tasks.

## Interview questions

**What are the risks of long-term memory?**
Stale or wrong facts, privacy (what you store and for how long), and prompt injection saved into memory. Add expiry, user control and validation.

**Why not just use a bigger context window?**
Cost and latency grow, and models can miss details in the middle. Retrieval of the relevant memory is usually better.

## Connection to my projects
P4 keeps a shelf of named objects ($resume, $job:id, $match:id, $draft:id).

## Sources
- [MemGPT](https://arxiv.org/abs/2310.08560) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-planning-reflection) | [Next](../05-langgraph)
