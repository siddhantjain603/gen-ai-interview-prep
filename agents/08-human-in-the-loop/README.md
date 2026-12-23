# Human-in-the-loop approval

> **Ek line me:** Jo kaam wapas nahi hota (email bhejna, payment) usse pehle insaan ki manzoori lo.

## Definition
Human-in-the-loop means the agent pauses before risky or irreversible actions and a person approves, edits or rejects. A strong design binds approval to the exact content, so changing the content invalidates it, and removes the dangerous capability where possible.

## Hinglish me samjho
- Agent draft banata hai, insaan approve karta hai, tab hi aage jata hai.
- Approval content ke hash se bandhi ho: draft badla to approval khatam.
- Sabse safe: bhejne ka code hi na ho. Sirf draft save karna.

## Examples

**Example 1: Hash bound approval**
Draft ka hash H1 approve hua. Baad me text badla to hash H2. H2 approved nahi, to save nahi hoga.

**Example 2: Draft-only**
Gmail me sirf drafts.create call hai, send ka koi call nahi. Ek test source scan karke confirm karta hai ki send exist nahi karta.

## Why it matters
It is the main safety pattern for agents that touch real systems.

## Interview questions

**Why not rely on the model to ask for permission?**
A model can be fooled by injected text. The permission check must be enforced in code outside the model.

**What if approvals become routine clicking?**
Show the exact content and a clear diff, limit approvals to high-impact actions, and log them.

## Connection to my projects
P4 never sends email. Drafts need approval bound to a content hash and the recipient is typed by the user.

## Sources
- [LangGraph documentation (interrupts and persistence)](https://langchain-ai.github.io/langgraph/) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-multi-agent)
