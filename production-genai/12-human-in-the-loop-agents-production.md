# How would you design human-in-the-loop for an agent in production?

## Why they ask
Tests whether you can limit the blast radius of an autonomous system.

## How to structure your answer
1. Classify actions by risk
2. Gate irreversible actions in code
3. Show exactly what will happen
4. Bind approval to content and expire it
5. Audit and learn from edits

## Model answer (English, say this)
I list the agent's actions by risk. Read-only actions can run freely; writes need validation; irreversible or external actions such as sending email or payments need approval. The gate is enforced in code, not by asking the model to be careful. The approver sees the exact content and recipient, and the approval is bound to a hash of that content, so any change invalidates it. Where possible I remove the dangerous capability entirely, for example drafts only. I log every proposal, approval and rejection, and I use the edits people make as feedback to improve prompts and as new test cases. I also add budgets for steps, tokens and time so a confused agent stops by itself.

## Hinglish me samjho
- Risk ke hisaab se actions baanto.
- Gate code me, model ke bharose nahi.
- Approval content ke hash se bandhi, aur jahan ho sake capability hata do.

## Follow-up questions and how to answer

**What if reviewers just click approve?**
Show a clear diff, require approval only for high-impact actions, sample and audit approved items.

**How do you handle an agent that loops?**
Max steps, token and time budgets, repeated-call detection, and a clear failed state with a log.

**Where is state stored while waiting for approval?**
In a persistent run store so the run survives restarts and can resume after approval or rejection.

## Common mistakes
- Approval in the prompt only.
- Approvals that stay valid after the content changes.

## From my projects (be honest about what was and was not done)
P4 apply-agent: draft-only Gmail, approval bound to a content hash, user-typed recipient, SQLite run store. It has run only with fake models so far.

## My own follow-ups
- Q: 
  A: 

---
[Previous](11-data-privacy-compliance.md) | [Next](13-self-host-vs-api.md)
