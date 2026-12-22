# Quality suddenly dropped in production. What do you do?

## Why they ask
Incident-handling mindset and ability to debug a non-deterministic system.

## How to structure your answer
1. Confirm and scope: what, since when, which users
2. Check recent changes: prompt, model, index, code, provider
3. Reproduce with traces and the eval set
4. Mitigate: rollback or fallback
5. Fix, add a regression test, write the post-mortem

## Model answer (English, say this)
First I confirm the drop with data, how large it is, since when and for which segment of traffic, using judge scores, feedback and abstention rate. Then I look at what changed around that time: prompt version, model or provider update, index or document changes, code deploys and traffic mix. I use traces to inspect failing examples, see retrieved passages, the model used and whether a fallback was taken, and I rerun the offline eval on the current system to see if it reproduces. If I find a bad change, I roll back first and investigate later. Then I fix the cause, add the failing cases to the regression set and write a short post-mortem with prevention steps such as better monitoring.

## Hinglish me samjho
- Pehle confirm: kitna, kab se, kis segment me.
- Kya badla? prompt, model, index, code, provider, traffic.
- Pehle rollback karke user bachao, phir root cause.

## Follow-up questions and how to answer

**The provider silently updated a model. How would you notice?**
Scheduled eval runs against a fixed set show a shift, and traces show unchanged inputs with different outputs. Pin the model version if the provider allows it.

**How do you tell retrieval problems from generation problems?**
Check whether the relevant passage was retrieved. If not, it is retrieval; if it was retrieved and the answer ignored it, it is generation.

**What goes into the post-mortem?**
Timeline, impact, root cause, what detected it, what fixed it, and actions to prevent or detect it sooner.

## Common mistakes
- Changing several things at once while debugging.
- No traces, so nothing to inspect.

## From my projects (be honest about what was and was not done)
Use a real example from your projects, like the one in 'tell me about a production issue' in this folder.

## My own follow-ups
- Q: 
  A: 

---
[Previous](09-scaling-many-users.md) | [Next](11-data-privacy-compliance.md)
