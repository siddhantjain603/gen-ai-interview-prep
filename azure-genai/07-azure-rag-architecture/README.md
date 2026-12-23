# RAG architecture on Azure

> **Ek line me:** Documents se jawab tak ka poora Azure rasta: storage, ingestion, index, API, model, security.

## Definition
A typical Azure RAG flow: documents in Blob Storage or another source, an ingestion job (Function or pipeline) that parses, chunks and embeds them with an Azure OpenAI embedding deployment, an Azure AI Search index holding text, vectors and metadata (including access groups), an API (Functions, Container Apps or App Service) that retrieves with hybrid search, builds the prompt and calls Azure OpenAI, and monitoring through Azure Monitor and Application Insights. Access is controlled with managed identities and, where needed, per-user filters on retrieval.

## Hinglish me samjho
- Do raste: ingestion (offline: parse, chunk, embed, index) aur query (online: retrieve, prompt, answer).
- Index me metadata rakho: source, page, access group. Retrieval me user ke group se filter lagao.
- Embedding model badla to poora index dobara banana padta hai, isliye index versioned rakho.

## Examples

**Example 1: Ingestion**
PDF Blob me aayi -> Function trigger -> text nikalo -> 200 token chunks -> embeddings -> AI Search index me upsert.

**Example 2: Query**
User sawal -> embedding -> hybrid search (user ke group filter ke saath) -> top 5 -> prompt -> Azure OpenAI -> jawab plus citations.

## Why it matters
The common system-design question for Azure GenAI roles.

## Interview questions

**How do you keep documents in sync?**
Incremental ingestion on change events or a schedule, deletes propagated to the index, and versioned indexes so a bad build can be rolled back.

**How do you enforce per-user access?**
Store access control metadata with each chunk and filter retrieval by the user's groups before anything reaches the prompt.

## Connection to my projects
My Enterprise RAG project follows this shape with a 9-stage LangGraph pipeline.

## Sources
- [Microsoft Learn: Relevance scoring in hybrid search using RRF](https://learn.microsoft.com/azure/search/hybrid-search-ranking) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-identity-secrets-network) | [Next](../08-cost-and-capacity)
