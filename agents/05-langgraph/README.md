# LangGraph and state machines

> **Ek line me:** Agent ko graph ki tarah likho: nodes (kaam), edges (agla kadam), aur ek shared state.

## Definition
LangGraph models an agent as a graph of nodes that read and update a typed shared state, connected by edges including conditional edges and loops. It supports checkpointing and human interrupts. Compared with a simple chain it makes loops, branching and recovery explicit.

## Hinglish me samjho
- Node = ek kaam (plan, act). Edge = agla kaam kaun sa. State = sabka shared notebook.
- Conditional edge: 'tool call hai to act pe jao, nahi to END'.
- Graph hone se loop aur retry saaf dikhte hain aur test karna asaan hota hai.

## Examples

**Example 1: Plan/act graph**
plan -> (tool call?) -> act -> plan ... -> END. Planner galat reply de to wapas plan pe loop, END pe nahi.

**Example 2: Recursion limit**
LangGraph ka default recursion limit 25 hai. Lambe runs ke liye limit apne max steps ke hisaab se badhao, warna run beech me kat jaata hai.

## Why it matters
LangGraph is a core skill for agent engineering roles.

## Interview questions

**Why a graph and not a plain while loop?**
State, branching, retries, checkpoints and human interrupts become explicit and testable instead of buried in loop code.

**What is checkpointing for?**
Saving state so a run can pause for approval, survive a crash and resume later.

## Connection to my projects
P4 is built on a LangGraph plan/act loop. For persistence I used my own SQLite run store rather than LangGraph's checkpointer, and documented why.

## Sources
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-agent-memory) | [Next](../06-mcp)
