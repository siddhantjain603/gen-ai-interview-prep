# Deployment types and data residency

> **Ek line me:** Model deploy karte time chunna padta hai: Global, Data Zone ya Regional, aur Standard, Provisioned ya Batch.

## Definition
A deployment type sets where requests may be processed and how you are billed. Global (for example Global Standard) routes traffic across Azure's global infrastructure with the highest default quota. Data Zone (US, EU or APAC) keeps processing inside a Microsoft-defined zone. Standard (regional) keeps processing inside one Azure geography. Standard variants are pay-per-token. Provisioned variants reserve capacity in PTUs (provisioned throughput units) for predictable throughput. Batch variants run asynchronous jobs with a 24-hour target and a 50% discount on the Global Standard price.

## Hinglish me samjho
- Do sawal: data kahan process ho sakta hai (global / data zone / geography) aur payment kaise (per token / reserved PTU / batch).
- EU data EU me hi rehna chahiye to Data Zone EU ya regional chuno. Global me data kisi bhi Azure region me jaa sakta hai.
- Batch me jawab turant nahi, 24 ghante tak. Bade offline kaam ke liye sasta.

## Examples

**Example 1: Compliance wala client**
EU bank ko data EU me rakhna hai. Global Standard nahi, Data Zone Standard (EU) chuno.

**Example 2: Offline kaam**
10,000 documents ki summary raat bhar me chahiye. Global Batch use karo, Global Standard se 50% sasta, par turnaround 24 ghante tak.

## Why it matters
Choosing the wrong deployment type breaks compliance or budgets.

## Interview questions

**When do you use Provisioned instead of Standard?**
When the workload is steady and high volume and you need predictable latency and throughput. Standard fits low or bursty usage because you pay only for tokens.

**Does Global Standard keep data in my region?**
No. Requests can be processed in any Azure region. Use Data Zone or regional deployments if residency is required.

## Connection to my projects
Source: Microsoft Learn, 'Deployment types' page.

## Sources
- [Microsoft Learn: Deployment types](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-foundry-and-azure-openai) | [Next](../03-quotas-and-429s)
