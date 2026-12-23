# Content filters and Prompt Shields

> **Ek line me:** Azure model ke saamne aur peeche filters lagata hai: harmful content, prompt attacks, protected material.

## Definition
Azure OpenAI deployments have content filters. Four harm categories (hate and fairness, sexual, violence, self-harm) are scored at four severity levels, and thresholds can be set separately for prompts and completions. Prompt Shields detect user prompt attacks and indirect (cross-domain) injection through documents. Groundedness detection checks whether a response is grounded in the supplied sources. Protected material detection covers known text and code. A blocked prompt returns HTTP 400 with the code content_filter, and a blocked completion has finish_reason content_filter. Filters can be customised per deployment, and turning them off needs approval.

## Hinglish me samjho
- Filter input aur output dono pe lagta hai. Prompt block hua to HTTP 400, completion block hua to finish_reason content_filter.
- Prompt Shields = injection detection. Indirect attack matlab document ke andar chhupa instruction.
- Groundedness detection hallucination check jaisa hai, par availability aur supported scenarios limited hain, docs dekho.

## Examples

**Example 1: Do filters ke saath**
User ne jailbreak try kiya, Prompt Shields ne flag kiya, request block, app ko 400 content_filter. App ko user ko saaf message dena chahiye.

**Example 2: Streaming me**
Streaming me completion beech me kat sakti hai (finish_reason content_filter). UI ko adhoora jawab handle karna aana chahiye.

## Why it matters
Interviewers ask how Azure's built-in safety fits with your own guardrails.

## Interview questions

**Are the built-in filters enough?**
They are one layer. You still need your own input guard, output validation, PII handling, least privilege for tools and approvals for risky actions.

**How do you handle a filtered response in the app?**
Check the 400 content_filter error and the finish_reason, show a clear message, log the category, and never retry the same input blindly.

## Connection to my projects
Compare with my own guard in P3 resume-guard, which is rules based and evaluated with a red team.

## Sources
- [Microsoft Learn: Content filtering](https://learn.microsoft.com/azure/ai-foundry/openai/concepts/content-filter) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-quotas-and-429s) | [Next](../05-azure-ai-search-hybrid)
