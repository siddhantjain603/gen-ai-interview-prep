# Design a document Q&A system for 1 million documents

## Why they ask
Tests scale thinking: ingestion pipelines, index size, ANN search, freshness and access control.

## Clarifying questions to ask first
- What are the documents (PDFs, scans, tables) and how large?
- How often do they change and how fresh must answers be?
- Who can see which documents (access control)?
- Query volume and latency target?
- Do answers need exact citations (page, line)?

## Requirements
- Search and answer over 1 million documents with citations
- Incremental updates without rebuilding everything
- Per-user access control
- Latency: retrieval under a few hundred milliseconds
- Reproducible index builds

## Estimates (say them aloud)
- Example sizing (made-up): 1 million documents averaging 5,000 tokens each is 5 billion tokens. In chunks of about 300 tokens that is roughly 16.7 million chunks (5,000,000,000 / 300).
- Vector storage: 384-dimension float32 vectors take 1,536 bytes, so 16.7 million vectors need about 25.6 GB. At 1,024 dimensions (4,096 bytes) it is about 68 GB. An ANN index such as HNSW adds overhead on top.
- At a made-up embedding price of $0.02 per million tokens, embedding 5 billion tokens costs about $100, but parsing scanned documents (OCR) is often the larger cost and the slowest step.

## Architecture
1. Ingestion pipeline: queue of documents, parse (OCR for scans, table extraction), clean, chunk with structure, attach metadata (source, page, ACL groups, version), embed in batches, upsert into the index.
2. Index: a vector and keyword search service (managed or self-run) with sharding, replicas and metadata filters.
3. Query path: embed the question, hybrid retrieval with an ACL filter, rerank the top candidates, build the prompt, answer with citations.
4. Updates: change events trigger re-ingestion of the affected documents; deletes are propagated; embedding model changes mean a new versioned index built in the background and swapped in after eval.
5. Optional two-stage retrieval: find the right documents first (document-level summaries or metadata), then the right chunks inside them.

```
Sources -> Queue -> Parse/OCR -> Chunk -> Embed (batch) -> Index shards (vectors + BM25 + ACL metadata)
Query -> Embed -> Hybrid search (ACL filter) -> Rerank -> LLM -> Answer + citations
Control plane: change events, versioned indexes, backfills, eval gate
```

## Key decisions and trade-offs
- ANN (for example HNSW) instead of exact search, trading a little recall for speed; sharding when one node's memory is not enough.
- Smaller embedding dimensions or quantised vectors to cut memory, checked on the eval set.
- Hybrid search with metadata filters so queries can be narrowed (product, date, department).
- Versioned indexes with a blue-green swap, so a bad build can be rolled back.

## Failure modes
- Embedding model upgrade needs full re-embedding: plan it as a background job with a cutover.
- Ingestion backlog or poison documents: queue with retries, dead-letter queue, per-document status.
- Access changes: document ACL updates must reach the index quickly, or users see too much or too little.
- Hot shards or slow queries: replicas, caching and timeouts.

## Evaluation and monitoring
- Retrieval quality on a labelled set per document type (Recall@k, MRR), answer faithfulness, ingestion success rate, index freshness lag, query latency percentiles, and cost per query.

## Cost levers
- Quantised vectors, tiered storage for rarely used documents, caching frequent queries, batch embedding, and limiting reranking to the top candidates.

## Follow-up questions and how to answer

**Why not put the 1 million documents into a long context?**
Cost, latency and quality: you would pay for millions of tokens per query and models miss details in very long inputs. Retrieval keeps the prompt small and citable.

**How do you enforce access control?**
Store ACL groups as metadata, filter in the retrieval query by the user's groups, and test with users who must not see a given document.

**How do you evaluate at this scale?**
Sample documents by type, write or generate questions with known evidence, measure retrieval and answers per type, and add production failures over time.

## Hinglish me samjho
- Pehle sizing: documents -> tokens -> chunks -> vectors -> GB. Ye interviewer ko pasand aata hai.
- Offline ingestion aur online query alag samjhao.
- Updates, deletes aur embedding model change ka plan zaroor batao.
- ACL filter retrieval me, model par nahi chhodna.

## From my projects (be honest)
P2 is the single-node, small-corpus version: heading-aware chunking, BM25 + dense + RRF + rerank, evidence-based eval. It has no ACLs or sharding; say that the scale parts are design knowledge.

## My own notes
- 

---
[Previous](01-customer-support-rag-chatbot.md) | [Next](03-multi-tenant-llm-gateway.md)
