# Design a customer-support RAG chatbot

## Why they ask
The most common GenAI design question. It tests retrieval, grounding, escalation, safety and measurement together.

## Clarifying questions to ask first
- Which channels (web chat, WhatsApp, email) and which languages?
- How many users and conversations per day, and peak?
- What is the knowledge source (help articles, past tickets, product docs) and how often does it change?
- Can the bot take actions (refund, cancel) or only answer?
- What is the cost of a wrong answer, and what is the target containment (share solved without a human)?

## Requirements
- Answer from company knowledge with citations
- Hand over to a human when unsure, on request or on sensitive topics
- Latency: first token under about 2 s
- No leaking of personal data; no made-up policies
- Measure resolution and quality continuously

## Estimates (say them aloud)
- Example load (made-up): 50,000 conversations a day, 4 turns each = 200,000 model calls a day, about 2.3 per second on average (200,000 / 86,400) and maybe 12 per second at peak.
- Per call: about 2,000 input tokens (system prompt 500, retrieved passages 1,200, history 300) and 250 output tokens. Per day: 400 million input and 50 million output tokens.
- At made-up prices of $0.5 per million input and $2 per million output tokens: $200 + $100 = about $300 a day. Use it to show how you would estimate, not as a real price.

## Architecture
1. Ingestion: collect help articles and docs, clean, chunk by headings (about 200 to 400 tokens), embed, store with metadata (product, language, version, access).
2. Query: classify intent and safety, rewrite the question using chat history, hybrid retrieval (BM25 + dense, fused with RRF), rerank, build a prompt with numbered sources.
3. Generate with a cite-or-abstain prompt, check that the answer is grounded, stream the answer.
4. Escalate to a human with the conversation summary when confidence is low, the user asks, or the topic is sensitive.
5. Log traces, collect feedback, sample for review, and feed failures back into the eval set.

```
User -> API (auth, rate limit) -> Guard (PII, injection) -> Intent/rewrite
     -> Hybrid retrieval -> Rerank -> LLM (cite or abstain) -> Grounding check
     -> Answer (stream) or Escalate to human
Offline: Docs -> Parse -> Chunk -> Embed -> Index (versioned)
Side: Cache, Tracing, Eval and feedback store
```

## Key decisions and trade-offs
- Hybrid retrieval over dense only: support text has product names and error codes that BM25 catches.
- Abstain and escalate rather than guess: a wrong refund policy costs more than a handover.
- Semantic cache for frequent questions, with a strict threshold tuned on hard negatives and a TTL when policies change.
- Small model for routing and rewriting, larger model for the final answer, chosen by eval.
- Actions (refunds) behind tools with approval and least privilege, never by the model alone.

## Failure modes
- Stale or conflicting articles: version the index and show the article date.
- Prompt injection through user messages or ingested tickets: guard inputs, treat retrieved text as data.
- Provider outage or 429: fallback model, then retrieved articles only.
- User asks something out of scope: detect and decline politely or route.

## Evaluation and monitoring
- Offline: labelled questions with expected articles (Recall@k, MRR), answer faithfulness and correctness, unanswerable cases, with dev and test splits.
- Online: containment rate, escalation rate, thumbs, repeat contacts, latency percentiles, cost per resolved conversation.
- Safety: PII leaks, guard flags, grounding verdict distribution.

## Cost levers
- Prefix caching for the stable system prompt, shorter retrieval context, semantic cache, smaller model for easy intents, budgets per conversation.

## Follow-up questions and how to answer

**How do you handle multiple languages?**
Use a multilingual embedding model or translate the question, keep language in metadata, and evaluate each language separately because quality differs.

**How do you prevent leaking another customer's data?**
Never put customer records in the shared index. Fetch account data through authenticated tools scoped to the current user and mask what is not needed.

**How would you launch it?**
Shadow mode on real tickets, then a small canary share, comparing containment and quality against the baseline before widening.

## Hinglish me samjho
- Pehle clarify karo: channels, load, knowledge source, actions, galti ki cost.
- Flow: guard -> rewrite -> hybrid retrieval -> rerank -> cite-or-abstain -> grounding check -> answer ya human ko escalate.
- Numbers estimate karo (calls per second, tokens per day) aur 'made-up' keh do.
- Eval aur monitoring ka alag section bolo, ye design ko complete banata hai.

## From my projects (be honest)
P2 builds retrieval, grounding and evaluation for a document Q&A; P1 builds the semantic cache. Neither has a human-handover flow, so describe that part as design.

## My own notes
- 

---
[Next](02-document-qa-1m-documents.md)
