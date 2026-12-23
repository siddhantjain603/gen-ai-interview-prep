# Quotas, TPM and 429 errors

> **Ek line me:** Har deployment ka quota tokens per minute (TPM) me hota hai. Zyada bhejoge to 429 aata hai.

## Definition
Azure OpenAI quota is assigned per subscription, region and model deployment type, measured in tokens per minute (TPM), and you divide it among your deployments. Exceeding it returns HTTP 429 with a retry-after hint. Provisioned deployments use PTUs instead of TPM. Quota is a capacity limit you request and manage, separate from the bill.

## Hinglish me samjho
- TPM = ek minute me kitne tokens ka budget. Input aur output dono ginte hain.
- 429 aaye to retry-after ka respect karo, exponential backoff aur jitter lagao, aur kuch time baad dobara.
- Bahut zyada traffic ho to quota badhwao, ya doosre region/deployment me load baanto.

## Examples

**Example 1: 429 handle**
429 aaya, header me retry-after 5 s. 5 s ruko (thoda jitter), phir retry. Max 3 baar, uske baad fallback deployment ya saaf error.

**Example 2: Quota baantna**
Ek subscription me 3 deployments hain. Chatbot ko zyada TPM do, nightly job ko kam. Kisi ek ne saara quota kha liya to baaki ruk jate hain.

## Why it matters
Rate limits are the most common production problem on Azure OpenAI.

## Interview questions

**How do you handle 429s in production?**
Respect the retry-after header, use exponential backoff with jitter and a retry cap, queue non-urgent work, spread load across deployments or regions, and alert on the 429 rate.

**Why can adding more keys not help?**
Limits apply to the deployment and quota, not to the key. The fix is more quota, more deployments or a different deployment type.

## Connection to my projects
P2 uses a fallback chain across providers for the same reason: free-tier daily limits.

## Sources
- [Microsoft Learn: Quotas and limits](https://learn.microsoft.com/azure/foundry/openai/quotas-limits) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-deployment-types) | [Next](../04-content-filters-prompt-shields)
