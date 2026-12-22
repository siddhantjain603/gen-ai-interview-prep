# How do you handle data privacy and compliance in an LLM app?

## Why they ask
Enterprise interviewers care a lot about this, especially in HR, finance and healthcare.

## How to structure your answer
1. Minimise data sent to models
2. Mask PII, also in logs
3. Know where data goes: provider terms, retention, region
4. Access control and encryption
5. Auditability and deletion

## Model answer (English, say this)
I start with data minimisation: send the model only what the task needs and mask PII such as emails, phone numbers and names before the call and in logs. I check where data is processed, provider retention and training policies, and region requirements, and use enterprise endpoints or self-hosting where required. Retrieval applies document-level access control so users only see what they may see. Data is encrypted in transit and at rest, secrets are in a secret manager, and logs have retention limits. I keep audit trails of who accessed what, support deletion requests, and use synthetic data for development and testing. For regulated domains I involve legal and security early.

## Hinglish me samjho
- Kam data bhejo, mask karo, jaano data kahan jata hai.
- Access control retrieval me lagao, model par nahi chhodo.
- Development me synthetic data.

## Follow-up questions and how to answer

**Can you un-mask after the model call?**
Yes, if you keep a secure mapping of placeholders to values, so the model never sees the real data.

**What about logging prompts?**
Log with PII redacted, limit retention and restrict access. Logs are often the biggest leak.

**How is this different on Azure OpenAI or a private deployment?**
You get tenant controls, regional deployment and no training on your data by contract, but you still need masking, access control and logging hygiene.

## Common mistakes
- Sending raw personal data to a public API 'for testing'.
- Forgetting that logs and caches also hold the data.

## From my projects (be honest about what was and was not done)
P3 uses synthetic resumes only and masks PII. Say that the demo is not meant for real resumes.

## My own follow-ups
- Q: 
  A: 

---
[Previous](10-quality-suddenly-dropped.md) | [Next](12-human-in-the-loop-agents-production.md)
