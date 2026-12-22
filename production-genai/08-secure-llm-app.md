# How do you secure an LLM application?

## Why they ask
Tests threat modelling for prompt injection, data leaks and tool misuse.

## How to structure your answer
1. Treat model input and retrieved text as untrusted
2. Limit capabilities (least privilege)
3. Approval for irreversible actions, enforced in code
4. Protect data: PII masking, access control, secrets, logging hygiene
5. Test: red team, monitor

## Model answer (English, say this)
I assume any text the model reads can contain instructions. So I layer defences: scan inputs and files, including hidden text, with a guard; wrap data in delimiters and tell the model to treat it as data; validate outputs against a schema and against the source. The strongest control is limiting capability: tools run with least privilege and anything irreversible, such as sending email, needs approval enforced in code and bound to the exact content, or is removed altogether, for example draft-only. For data I mask PII before calling a model and in logs, apply document-level access control in retrieval, keep secrets in a secret manager, and avoid sending sensitive data to providers I do not trust. I test with a red-team set at different defence levels and monitor guard flags in production.

## Hinglish me samjho
- Model jo padhta hai wo sab untrusted hai.
- Sabse majboot: power kam do (least privilege) aur approval code me enforce karo.
- Secrets, logs aur PII ka dhyan.

## Follow-up questions and how to answer

**Can you stop prompt injection completely?**
No. You reduce its likelihood and, more importantly, its impact.

**Where do API keys go?**
Environment variables or a secret manager, never in code or the repository, and each project uses its own key.

**How do you test security?**
A labelled attack set, run against each defence level with a plain-code judge, reported with intervals and with in-sample versus held-out results separated.

## Common mistakes
- Relying only on a system prompt that says 'ignore malicious instructions'.
- Giving the agent more tool permissions than the task needs.

## From my projects (be honest about what was and was not done)
P3 has a guard, PII masking and a red team; P4 has hash-bound approval and no send capability. The model-backed security runs are not done yet, so do not quote attack success numbers.

## My own follow-ups
- Q: 
  A: 

---
[Previous](07-handle-hallucinations-production.md) | [Next](09-scaling-many-users.md)
