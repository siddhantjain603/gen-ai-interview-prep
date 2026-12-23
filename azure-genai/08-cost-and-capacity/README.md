# Cost and capacity management

> **Ek line me:** Azure pe cost ke levers: deployment type, model size, tokens, caching, batch, budgets.

## Definition
Costs come mainly from tokens. Levers: pick the cheapest model that passes the eval, shorten prompts and retrieved context, cache repeated work, use batch deployments for offline jobs (about half the Global Standard price), use provisioned capacity only for steady high volume, set budgets and alerts in Azure Cost Management, and attribute usage per team or feature through a gateway or tagging.

## Hinglish me samjho
- Sabse bada lever: chhota model jo eval pass kare, aur kam tokens.
- Offline kaam batch me, steady bada load provisioned me, bursty kaam standard me.
- Budget aur alert lagao, aur team-wise usage dikhao.

## Examples

**Example 1: Batch**
Nightly summary job Global Batch me daalo, 50% sasta, jawab kal subah tak chalega.

**Example 2: Provisioned kab**
Call volume din bhar steady hai aur latency predictable chahiye to PTU reserve karo. Spiky traffic pe PTU idle reh kar paisa jalata hai.

## Why it matters
Shows you think about money, not only accuracy.

## Interview questions

**How do you attribute cost to teams?**
Route calls through a gateway that logs tokens per team or key, or use separate deployments and tags, then report from those logs.

**Provisioned vs pay-per-token break-even?**
Depends on sustained utilisation. If the reserved capacity stays well used, provisioned is cheaper and more predictable; at low or spiky utilisation pay-per-token wins.

## Sources
- [Microsoft Learn: Deployment types](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-azure-rag-architecture) | [Next](../09-api-management-gateway)
