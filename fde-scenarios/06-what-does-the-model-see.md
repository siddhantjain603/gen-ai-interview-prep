# The customer's security chief asks: "What exactly does the model see, and where does that data go?"

## Why they ask
In enterprise deals this question decides whether the project goes live. They want a concrete, checkable answer, not a policy slide. See also [`production-genai/11`](../production-genai/11-data-privacy-compliance.md).

## How to structure your answer
1. Trace one real request end to end
2. Show the actual payload, redacted
3. List every copy of the data: where it lives, who can access it, how long it stays
4. State what leaves the customer's boundary: provider, region, retention
5. Controls: redaction, access control, encryption, deletion
6. Offer evidence: a diagram and logs they can inspect

## Model answer (English, say this)
I would not answer in general terms. I would take one real request and trace it: the user's question, what retrieval pulls from the document store, what I add as instructions, and exactly what is sent to the model. I would show a redacted copy of that actual payload, so they see the real text and not a description. Then I list every place the data is copied: the vector index, the application logs, traces, the model provider's service, any caches, and backups. For each copy I say who can access it, where it is stored, and when it is deleted. I state clearly what leaves their boundary: which provider and region process the prompt, and what the provider's terms say about retention and training use, which I would confirm in the provider's current documentation and contract and not from memory. On the controls side: sensitive fields are masked before they reach the model or the logs, retrieval respects each user's document permissions, data is encrypted in transit and at rest, and there is a deletion path. I would finish by offering a data-flow diagram and a test they can run themselves.

## Hinglish me samjho
- Policy mat sunao. Ek asli request lo aur uska poora raasta dikhao.
- Redacted payload dikhao: model ko exactly kya jaata hai.
- Har copy ki list: index, logs, traces, provider, cache, backup. Kaun access kar sakta hai, kitne din rehti hai.
- Provider ki retention aur training policy docs/contract se confirm karo, yaad se mat bolo.
- Masking, permission filter, encryption, delete ka tareeka.

## Follow-up questions and how to answer

**Is our data used to train the model?**
Check the provider's current terms and your contract for that service and tier, and quote them. Do not promise from memory.

**Can you keep data inside our region or network?**
Depends on the provider and the deployment type. Name the options (regional deployments, private networking) and verify what is available for the exact service before committing.

**What do your logs contain?**
Define it explicitly: either redacted prompts with short retention, or only metadata such as IDs, token counts and latency. Raw prompts in logs are often the biggest privacy gap.

**How do you delete a user's data?**
List each copy (index entries, logs, caches, backups) and show the deletion path and timing for each.

## Common mistakes
- Answering with "we are compliant" and no trace of real data.
- Forgetting copies in logs, traces and caches.
- Promising provider retention or training behaviour without checking current terms.
- Sending full documents when a few passages would do.

## From my projects (be honest about what was and was not done)
My projects use synthetic or public data on purpose. P3 resume-guard masks emails and phone numbers before the text reaches the model, so the model never sees them, and its trace records only counts. brand-guardian and github-assistant-mcp keep secrets out of logs and responses (health shows only names of missing settings). None of them has formal retention rules, document-level access control or a deletion workflow; say so, and describe what you would add.

## My own follow-ups
- Q: 
  A: 

---
[Previous](05-slow-flaky-soap-service.md)
