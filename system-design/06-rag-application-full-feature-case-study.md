# Design a RAG application with all the features (case study)

> **Ek line me:** Pehle requirements poochho, phir ek skeleton do (ingest, retrieve, generate, evaluate), aur har feature ke saath uska tradeoff aur apne project ka sach reference.

## Step 0: Clarify (1 minute)
Poochho: kitna data, kitne users, multi-tenant hai ya nahi, kis tarah ke sawal (FAQ, policy, ID wale lookups), latency aur accuracy target, aur kya sensitive data hai?

## Step by step answer

| # | Step | What to say | My project reference (honest) |
|---|---|---|---|
| 1 | Ingestion | Parse, clean, mask PII, chunk. Store metadata per chunk: source, page, tenant_id, access group, version. | resume-guard masks emails and phone numbers before text reaches the model. brand-guardian indexes with stable chunk keys, so re-indexing does not duplicate. |
| 2 | Chunking | Small child chunks for retrieval, larger parent for the LLM context. | hybrid-rag-assistant: parent-child scored best on my custom corpus (Recall@5 0.95, MRR@5 0.89). |
| 3 | Retrieval | Hybrid: BM25 plus dense, merged with RRF. **Metadata pre-filter** for tenant and access group. | hybrid-rag-assistant implements BM25, dense and RRF. Metadata filtering is **not implemented** in my repos; say "I would design it this way". |
| 4 | Query improvement | HyDE only for short or vague queries, not on by default. | In my eval HyDE helped on SciFact (Recall@5 0.79) but was worst on my custom corpus (0.68), so I would not enable it blindly. |
| 5 | Reranking | Cross-encoder on top 20 to 30, send top 3 to 5 to the LLM. Costs latency. | Custom corpus Recall@5 went from 0.85 (hybrid RRF) to 0.90 (TinyBERT) and 0.92 (MiniLM-L12). |
| 6 | Generation | Retrieved text goes in as untrusted data inside delimiters, ask for citations, answer "not found" when context lacks it. | brand-guardian uses untrusted-content delimiters. hybrid-rag-assistant has unanswerable questions in its eval set. |
| 7 | Semantic cache | Cache FAQ-type questions. Bypass personal, live and ID or SKU queries. Filter lookups by tenant, model, prompt version. | semantic-cache-assistant: threshold 0.25 chosen on hard negatives (F1 0.83, 13 queries). It has no tenant isolation yet. |
| 8 | Reliability | Timeouts, retry transient errors with backoff and jitter in one layer, fallback model, streaming for first-token latency. | brand-guardian Azure client has `max_retries=2` and a 120s timeout. No custom backoff or circuit breaker. |
| 9 | Scale | Heavy work in background workers or a queue, non-blocking API, idempotency keys on writes, shared state in Redis. | brand-guardian uses a threadpool and a concurrency limit that is per process, so it multiplies with more workers. |
| 10 | Evaluation | Retrieval: Recall@k, MRR, nDCG on a dev/test split, test run once. Generation: correctness and faithfulness with a judge from another provider. Production: hit rate, false-hit rate, latency, cost. | hybrid-rag-assistant has this with bootstrap confidence intervals. Strongest point. |
| 11 | Security and cost | Tenant isolation, auth, secrets in env only, rate limits, per-tenant cost tracking, no PII in logs. | brand-guardian: optional API key, URL validation, input limits. system-design-mentor: rate limiter. |

## Closing (30 seconds)
"The flow is secure ingestion, hybrid retrieval with a metadata pre-filter, reranking, grounded generation, selective caching, reliable calls, and evaluation at every layer. In my projects hybrid retrieval, reranking, evaluation and cache thresholds are measured. Multi-tenant filtering, shared rate limits and custom backoff are design-level for me today, and they are what I would build next."

## Mistakes to avoid
1. Listing every feature at once. Give the skeleton first, go deep when asked.
2. Naming features without trade-offs. For each one say when not to use it (HyDE, cache, reranker latency).
3. Hiding gaps. "I have not implemented this, here is how I would" sounds stronger than a bluff.

## Likely follow-ups
- How do you stop one tenant seeing another tenant's documents? (pre-filter, see [metadata filtering](../engineering-basics/09-metadata-filtering/README.md))
- How do you know retrieval is the problem and not generation? (separate retrieval and generation evals)
- What do you cut if latency must halve? (reranker size, HyDE off, cache, smaller top-k)
- How do you keep the index fresh? (re-index by stable key, delete by source ID)

## Related topics
[Idempotency](../engineering-basics/06-idempotency/README.md), [Retries](../engineering-basics/07-exponential-backoff-and-retries/README.md), [Semantic caching](../engineering-basics/08-semantic-caching/README.md), [Concurrency and scaling](../engineering-basics/04-concurrency-and-scaling/README.md)
