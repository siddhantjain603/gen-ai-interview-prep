# ReAct: reason and act

> **Ek line me:** Agent sochta hai, tool chalata hai, result dekhta hai, phir agla kadam leta hai. Ye loop chalta rehta hai.

## Definition
ReAct interleaves reasoning and acting: the model writes a thought, chooses an action (a tool call), the system runs it and returns an observation, and the loop repeats until the model gives a final answer or a limit is reached.

## Hinglish me samjho
- Thought: mujhe kya chahiye? Action: tool chalao. Observation: tool ka result. Phir se.
- Isse model ko asli data milta hai, sirf andaza nahi lagana padta.
- Loop ko hamesha limit do (max steps), warna agent atak kar paisa jalata hai.

## Examples

**Example 1: Weather**
Sawal: 'Kal Delhi me chhata chahiye?' Thought: forecast chahiye. Action: weather(Delhi, kal). Observation: 70% baarish. Final: haan le jao.

**Example 2: Limit**
Max 15 steps rakho. Agent 15 steps me jawab na de to saaf error ke saath ruk jaye.

## Why it matters
It is the base pattern behind most tool-using agents.

## Interview questions

**What can go wrong in a ReAct loop?**
Infinite loops, repeated identical tool calls, wrong tool arguments, and cost growth. Fix with step limits, token budgets, argument validation and loop detection.

**ReAct vs plan-and-execute?**
ReAct decides one step at a time and adapts to results. Plan-and-execute makes a plan first, which is cheaper and more predictable but less flexible when the world surprises it.

## Connection to my projects
P4 apply-agent runs a plan/act loop with MAX_STEPS 15 and a token budget.

## Sources
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-tool-calling)
