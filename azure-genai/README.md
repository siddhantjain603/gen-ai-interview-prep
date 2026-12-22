# Azure GenAI

Building and running GenAI apps on Azure: Foundry and Azure OpenAI, deployments and quotas, AI Search, security, gateways and observability. Product names were checked against Microsoft docs on 2026-12-22 and change often, so verify before an interview.

| # | Topic | Ek line me |
|---|---|---|
| 1 | [Microsoft Foundry and Azure OpenAI](01-foundry-and-azure-openai/README.md) | Azure AI Foundry ka naam ab Microsoft Foundry hai. Azure OpenAI uska model access ka hissa hai. |
| 2 | [Deployment types and data residency](02-deployment-types/README.md) | Model deploy karte time chunna padta hai: Global, Data Zone ya Regional, aur Standard, Provisioned ya Batch. |
| 3 | [Quotas, TPM and 429 errors](03-quotas-and-429s/README.md) | Har deployment ka quota tokens per minute (TPM) me hota hai. Zyada bhejoge to 429 aata hai. |
| 4 | [Content filters and Prompt Shields](04-content-filters-prompt-shields/README.md) | Azure model ke saamne aur peeche filters lagata hai: harmful content, prompt attacks, protected material. |
| 5 | [Azure AI Search: hybrid and semantic ranker](05-azure-ai-search-hybrid/README.md) | Azure AI Search me keyword (BM25) aur vector search ek query me chalte hain, results RRF se merge hote hain. |
| 6 | [Managed identity, Key Vault and private networking](06-identity-secrets-network/README.md) | Keys code me mat rakho. Managed identity se access lo, secrets Key Vault me, aur network private rakho. |
| 7 | [RAG architecture on Azure](07-azure-rag-architecture/README.md) | Documents se jawab tak ka poora Azure rasta: storage, ingestion, index, API, model, security. |
| 8 | [Cost and capacity management](08-cost-and-capacity/README.md) | Azure pe cost ke levers: deployment type, model size, tokens, caching, batch, budgets. |
| 9 | [API Management as an LLM gateway](09-api-management-gateway/README.md) | Apps ke aur Azure OpenAI ke beech ek gateway: limits, load balancing, usage logs, ek hi jagah. |
| 10 | [Observability and evaluation on Azure](10-observability-evaluation/README.md) | Azure me tracing, logs aur eval: Application Insights, OpenTelemetry aur Foundry ke built-in tools. |

## Sources checked
- Microsoft Learn: Deployment types (Foundry Models)
- Microsoft Learn: Relevance scoring in hybrid search using RRF (Azure AI Search)
- Microsoft Learn: What is Microsoft Foundry
- Microsoft Learn: Content filtering (Azure OpenAI in Foundry)

Things I wrote from general knowledge and did not re-check: quota is per subscription, region and model in TPM, managed identity role names, API Management gateway features, observability tooling. Verify them before relying on details.
