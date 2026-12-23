# Planning and reflection

> **Ek line me:** Planning: pehle kadam soch lo. Reflection: apna kaam jaanch ke galti sudharo.

## Definition
Planning breaks a goal into steps before or during execution. Reflection has the model (or a separate check) critique a result and retry. Both can improve success on complex tasks, but cost extra calls and can loop without limits.

## Hinglish me samjho
- Planning se agent bhatakta kam hai, par plan purana ho sakta hai agar duniya badal jaye.
- Reflection: 'kya ye jawab sahi hai?' puchna aur phir sudharna. Zyada calls, zyada cost.
- Dono me limit zaroori hai.

## Examples

**Example 1: Plan**
Goal: 'jobs dhundho aur 1 ke liye draft likho.' Plan: 1) jobs search, 2) resume se match, 3) best job chuno, 4) draft likho.

**Example 2: Reflection**
Draft ke baad check: har claim resume me hai? Nahi hai to draft sudharo. Max 2 baar.

## Why it matters
Shows you understand reliability and cost of agent loops.

## Interview questions

**When is reflection worth it?**
When errors are costly and checkable, such as code that can be tested or text that can be compared with a source. For subjective tasks the extra calls often do not help.

**How do you stop runaway loops?**
Max steps, token and time budgets, repeated-call detection, and a clear failure state.

## Connection to my projects
P4 has a grounding check on drafts and step and token budgets.

## Sources
- [Reflexion](https://arxiv.org/abs/2303.11366) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-tool-calling) | [Next](../04-agent-memory)
