# An agent keeps calling the same tool. How do you stop the bill from climbing?

## Why they ask
Every agent loop can run away. They want hard limits, loop detection, and a graceful failure that tells the user what happened. See [`agents/01-react-pattern`](../agents/01-react-pattern/README.md) and [`production-genai/03`](../production-genai/03-reduce-llm-cost.md).

## How to structure your answer
1. Hard budgets per run: steps, tool calls, tokens, money, wall-clock time
2. Loop detection: same tool with the same arguments and the same result
3. Stop cleanly: save the trace, return a useful message
4. Find the cause: why did it loop
5. Alerts on cost per run

## Model answer (English, say this)
I would cap every run on several axes: maximum steps, maximum tool calls, a token and cost budget, and a timeout, because any one of them can be the one that fails. On top of the caps I detect loops: if the same tool is called with the same arguments and returns the same result, there is no progress, so I stop early instead of waiting for the cap. When a limit is hit, the run does not just crash. It saves the full trace, returns what it has so far, and tells the user which step failed and why, so they can retry or take over. Then I use the trace to fix the cause, which is usually a vague tool description, a tool that returns an error the model cannot act on, or a missing "I cannot do this" exit. Finally I monitor cost per run and alert on outliers, so a loop that slips through shows up on a dashboard before it shows up on the invoice.

## Hinglish me samjho
- Teen limit: kitne steps, kitna paisa/tokens, kitna time. Koi ek bhi hit ho to rok do.
- Same tool + same arguments + same result = koi progress nahi, turant ruko.
- Rukne par trace save karo aur user ko batao kaunsa step fail hua.
- Asli fix: tool ka description ya error message sudharo, kyunki model usi se confuse hota hai.

## Follow-up questions and how to answer

**What limit do you pick?**
Look at real runs: set the limit just above the 99th percentile of successful runs, then review the runs that hit it.

**Why not just retry until it works?**
Blind retries multiply cost. Retry only transient errors, with a bound, and give the model a different instruction on the second try rather than the same one.

**What does the user see?**
A short message: what it tried, where it stopped, and what they can do. Not a stack trace and not silence.

**How do you test this?**
A scripted fake model that always asks for the same tool, and a test that the run stops at the limit with the right message.

## Common mistakes
- Only a step limit, with no cost or time limit.
- No early loop detection, so every loop burns the full budget.
- Crashing with an error instead of returning a partial result.
- Fixing the symptom (a higher limit) and not the tool description.

## From my projects (be honest about what was and was not done)
github-assistant-mcp has a recursion limit of 12, a 90-second timeout per request and a capped history, and a test shows the agent returns a graceful message at the limit. It has no cost budget per run and no same-call loop detection. Say that, and say how you would add them.

## My own follow-ups
- Q: 
  A: 

---
[Previous](01-secure-internal-api-via-mcp.md) | [Next](03-nightly-fixed-width-file.md)
