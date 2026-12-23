# Tool calling (function calling)

> **Ek line me:** Model sirf bolta hai 'ye tool ye arguments ke saath chalao'. Chalata app hai, model nahi.

## Definition
The model receives tool descriptions with JSON schemas and replies with a structured call (name and arguments). The application validates the arguments, executes the tool, and feeds the result back. The model never runs code itself.

## Hinglish me samjho
- Tool ka naam, kaam aur arguments schema model ko dikhao.
- Model JSON deta hai, app usse validate karke tool chalata hai. Model ke arguments pe bharosa mat karo.
- Tool fail ho to exception mat phenko, saaf error result wapas do taaki agent sambhal sake.

## Examples

**Example 1: Ek call**
{"name": "search_jobs", "args": {"query": "python backend"}}. App search chalata hai aur jobs ki list result me wapas bhejta hai.

**Example 2: Galat argument**
Model ne match_job ko resume id ki jagah naam bhej diya. Validation ek saaf error deta hai, agent agle step me sahi id ke saath dobara try karta hai.

## Why it matters
Tool use is what turns a chat model into a system that acts.

## Interview questions

**How do you make tool calls safe?**
Validate arguments against the schema, give each tool the least privilege, require approval for irreversible actions, and never put secrets in tool descriptions.

**What if a tool returns huge output?**
Store it outside the prompt and give the model a short handle or summary, so the context window does not fill up.

## Connection to my projects
P4 has a tool registry whose calls never raise, and approval-gated tools.

## Sources
- [OpenAI docs: Function calling](https://platform.openai.com/docs/guides/function-calling) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-react-pattern) | [Next](../03-planning-reflection)
