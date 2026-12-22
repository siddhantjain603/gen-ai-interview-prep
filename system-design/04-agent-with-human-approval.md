# Design an agent that drafts emails or takes actions for a user

## Why they ask
Tests agent design with safety: tools, state, approval, injection and failure handling.

## Clarifying questions to ask first
- Which actions are allowed and which are irreversible?
- Who is the user and what accounts does the agent touch?
- What inputs can an attacker influence (emails, web pages, documents)?
- Latency and cost per task, and how long can a task run?
- How should errors and timeouts be shown to the user?

## Requirements
- Plan and run multi-step tasks with tools
- Never take irreversible actions without explicit approval
- Pause and resume across restarts
- Full audit trail
- Bounded cost and time per run

## Estimates (say them aloud)
- Example (made-up): a run uses up to 15 steps and a 60,000-token budget. At an assumed average of 3,000 tokens per step, 15 steps are about 45,000 tokens, within budget. At a made-up $1 per million tokens that is about $0.05 per run.
- Run state is small (JSON), so a SQLite or Postgres table handles thousands of runs a day.

## Architecture
1. Planner and tool loop: the model chooses the next tool call or a final answer; the app validates arguments and executes the tool.
2. Tool registry: each tool has a schema, a risk level and a permission; calls never raise, they return structured errors.
3. Workspace: large objects (resume, job text, draft) are stored under names and passed by name, keeping prompts small.
4. Guard: scan untrusted text (emails, web pages, documents) before it reaches the planner.
5. Approval gate: risky tools need approval bound to the hash of the exact content; the recipient is entered by the user; the strongest option is to not provide a send tool at all (draft only).
6. Run store: persist every step so a run can pause for approval and resume after a restart.
7. Budgets: max steps, token and time limits, repeated-call detection.

```
User task -> Planner (LLM) <-> Tool registry (validate, risk, approval)
                  |                          |
              Workspace (named objects)    Tools: search, match, draft, save draft
Guard on untrusted text -> Planner
Run store (steps, state) <-> Approval UI (diff, approve/reject)
Trace and audit log
```

## Key decisions and trade-offs
- Single agent first; add a supervisor and specialists only when one prompt or tool set becomes too large.
- Own run store versus a framework checkpointer: own store gives control over the data model; checkpointers give resume for free.
- Approval enforced in code, not by prompting the model to be careful.
- Draft-only integration where possible, so the dangerous capability does not exist.

## Failure modes
- Prompt injection through content the agent reads: guard, delimiters, least privilege, approval.
- Loops or repeated calls: step and token budgets, loop detection, a failed state.
- Tool errors or invalid model output: structured errors and a bounded retry, then stop with a clear message.
- Crash during approval: persisted state lets the run resume.

## Evaluation and monitoring
- Task success on a scripted task set (search, match, draft, safety, injection, failure cases), safety checks (no unapproved action ever), cost and steps per run, and approval edit rate in production.

## Cost levers
- Step and token budgets, a smaller model for simple steps, short prompts through named objects.

## Follow-up questions and how to answer

**How do you stop the model from sending an email?**
There is no send capability. The mail integration only creates drafts, and a test scans the source to confirm no send call exists.

**How do you test an agent?**
Scripted tasks with fake models for the harness, real model runs on a dev and test split for results, and explicit safety tests such as a fully fooled planner that still cannot save an unapproved draft.

**When would you go multi-agent?**
When specialised prompts or tools conflict, subtasks run in parallel, or independent review adds value, accepting more cost and harder debugging.

## Hinglish me samjho
- Tools, state, approval, guard, budgets: ye 5 cheezein bolo.
- Approval hash se bandhi aur code me enforce.
- Draft-only: bhejne ka code hi nahi.
- Run store se pause/resume.

## From my projects (be honest)
This is P4 apply-agent. It is built and tested with fake models; the real-API runs are pending, so say 'built and tested offline'.

## My own notes
- 

---
[Previous](03-multi-tenant-llm-gateway.md) | [Next](05-llm-evaluation-platform.md)
