# Multi-agent patterns

> **Ek line me:** Ek bade kaam ko kai specialist agents me baanto, aur ek supervisor unhe sambhale.

## Definition
Multi-agent systems split work between agents with their own prompts and tools. Common patterns: supervisor and workers, hand-offs between specialists, parallel workers whose results are merged, and critic or debate setups. They add coordination cost and failure modes.

## Hinglish me samjho
- Supervisor kaam baantta hai, workers (search, match, draft) apna kaam karte hain.
- Fayda: har agent ka prompt aur tools chhote aur focused. Nuksan: zyada calls, debug mushkil.
- Pehle single agent banao. Multi-agent tab jab single agent sach me limit pe aaye.

## Examples

**Example 1: Supervisor**
Supervisor 'jobs dhundho' search agent ko deta hai, 'match karo' match agent ko, 'draft likho' writer agent ko.

**Example 2: Kab nahi**
Kaam sequential hai aur ek hi tool set kaafi hai: ek agent kaafi hai aur sasta bhi.

## Why it matters
Interviewers check that you know the cost of multi-agent designs, not only the buzzwords.

## Interview questions

**When is multi-agent better than one agent?**
When tools or instructions conflict or are too many for one prompt, when subtasks can run in parallel, or when independent review adds value.

**What are the downsides?**
More latency and cost, error propagation between agents, harder debugging and evaluation.

## Connection to my projects
P4 v1 is a single agent on purpose; a multi-agent version is planned after it.

## Sources
- [AutoGen](https://arxiv.org/abs/2308.08155) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-mcp) | [Next](../08-human-in-the-loop)
