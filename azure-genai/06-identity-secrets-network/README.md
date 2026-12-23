# Managed identity, Key Vault and private networking

> **Ek line me:** Keys code me mat rakho. Managed identity se access lo, secrets Key Vault me, aur network private rakho.

## Definition
Instead of API keys, an Azure service such as a Function, Container App or App Service gets a managed identity and authenticates to Azure OpenAI and AI Search through Microsoft Entra ID with role-based access control (for example the Cognitive Services OpenAI User role). Remaining secrets live in Key Vault. Private endpoints and disabled public network access keep traffic on the private network. DefaultAzureCredential in the SDK picks the right credential locally and in Azure.

## Hinglish me samjho
- Key leak ho sakti hai, identity token short-lived hota hai aur role se control hota hai.
- App ko sirf wahi role do jo chahiye (least privilege).
- Production me public access band, private endpoint chalu.

## Examples

**Example 1: Key vs identity**
Key: kisi ne repo me daal di to sab kuch khula. Managed identity: sirf wahi app, sirf role ke andar, aur rotate karne ki jhanjhat nahi.

**Example 2: Local development**
DefaultAzureCredential laptop pe 'az login' ki credentials use karta hai, Azure me managed identity. Same code dono jagah.

## Why it matters
Security is a standard section of Azure interviews.

## Interview questions

**Why prefer Entra ID auth to API keys?**
Keys are long-lived shared secrets that leak and are hard to rotate and audit. Identities give per-app access, short-lived tokens, RBAC and audit logs.

**What does a private endpoint do?**
It gives the service a private IP in your virtual network so traffic does not cross the public internet, and you can switch public access off.

## Connection to my projects
In my own projects keys stay in environment variables or secret stores and never in git.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-azure-ai-search-hybrid) | [Next](../07-azure-rag-architecture)
