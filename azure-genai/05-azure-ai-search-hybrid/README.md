# Azure AI Search: hybrid and semantic ranker

> **Ek line me:** Azure AI Search me keyword (BM25) aur vector search ek query me chalte hain, results RRF se merge hote hain.

## Definition
Azure AI Search can run a full-text (BM25) query and one or more vector queries in parallel and merge the ranked lists with Reciprocal Rank Fusion: each list contributes 1 / (rank + k) per document, with k set to about 60, and the scores are summed. Vector queries can carry weights. The semantic ranker is an optional reranking step that runs after RRF and produces a separate reranker score from 0 to 4.

## Hinglish me samjho
- Hybrid = keyword + vector, dono ek hi request me. Merge RRF se, wahi formula jo P2 me hai.
- Semantic ranker = cross-encoder jaisa reranker, RRF ke baad chalta hai. Alag score (0 se 4).
- Filters aur security trimming (user ko sirf uske documents) index me metadata se lagte hain.

## Examples

**Example 1: RRF hisaab**
Document A keyword me rank 1 aur vector me rank 3: 1/61 + 1/63 = 0.0323. Document B sirf vector me rank 2: 1/62 = 0.0161.

**Example 2: Pipeline**
Query -> BM25 + vector -> RRF -> (semantic ranker) -> top passages -> LLM. P2 ka hybrid-rrf plus rerank ka hi managed version.

## Why it matters
Azure AI Search is the default retrieval layer for Azure RAG.

## Interview questions

**Why hybrid instead of vector only?**
Vector search can miss exact terms such as codes and names. BM25 catches those, and fusion combines both.

**Where does the semantic ranker sit?**
After the fused ranking. It reranks the top results and its score does not change the RRF score.

## Connection to my projects
My P2 hybrid-rag-assistant builds the same pipeline by hand (BM25, dense, RRF, FlashRank), so I can explain what the managed service does.

## Sources
- [Microsoft Learn: Relevance scoring in hybrid search using RRF](https://learn.microsoft.com/azure/search/hybrid-search-ranking) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-content-filters-prompt-shields) | [Next](../06-identity-secrets-network)
