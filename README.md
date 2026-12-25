# Gen AI interview prep

My notes for Generative AI engineering interviews. One folder per area, one folder per topic inside it.

Each topic has an English definition (to say in an interview), a Hinglish explanation and two worked examples (for quick revision), why it matters, likely questions with answers, a link to my projects where it applies, and a place for my own questions.

## Start here

- [`STUDY_PLAN.md`](STUDY_PLAN.md): a 7-day plan and a one-day plan.
- [`cheatsheets/`](cheatsheets/README.md): one table per area for quick revision.
- Each topic ends with a **Sources** list. Links marked 'opened and confirmed' were opened through search; the others were added from memory and not re-checked. If a link opens something else, fix it.

## Areas

| Area | Folder | Contents |
|---|---|---|
| Behavioural | [`behavioural/`](behavioural/README.md) | 10 common questions with STAR stories from my projects and spoken versions |
| Mock interview | [`mock-interview/`](mock-interview/README.md) | 55 rapid-fire questions with a place to write your answer and rate confidence |
| System design | [`system-design/`](system-design/README.md) | 6 GenAI design questions with estimates, diagrams, trade-offs and follow-ups |
| Azure GenAI | [`azure-genai/`](azure-genai/README.md) | 10 topics: Foundry, deployment types, quotas, content filters, AI Search, identity, cost, gateway, observability |
| Engineering basics | [`engineering-basics/`](engineering-basics/README.md) | 9 topics: HTTP and APIs, databases, Python for AI engineers, concurrency and scaling, streaming, idempotency, retries and backoff, semantic caching, metadata filtering |
| FDE scenarios | [`fde-scenarios/`](fde-scenarios/README.md) | 6 enterprise and legacy-integration questions: MCP security, runaway agents, batch files, message queues, slow services, data privacy |
| Production GenAI | [`production-genai/`](production-genai/README.md) | 15 interview questions with structure, model answer, follow-ups and mistakes |
| LLM inference | [`llm-inference/`](llm-inference/README.md) | 20 topics: tokens, KV cache, batching, quantization, speculative decoding, goodput and more |
| LLM fundamentals | [`llm-fundamentals/`](llm-fundamentals/README.md) | 8 topics |
| RAG | [`rag/`](rag/README.md) | 9 topics |
| Agents | [`agents/`](agents/README.md) | 8 topics |
| Evaluation | [`evaluation/`](evaluation/README.md) | 6 topics |
| Safety and guardrails | [`safety-guardrails/`](safety-guardrails/README.md) | 6 topics |

Start with [`production-genai/`](production-genai/README.md) if the interview is for a role that ships systems. The topic folders are the building blocks its answers refer to.

## How to add a question

1. Open the topic folder and its `README.md`, and add the question under **My own questions** (or move it to **Interview questions** once you have a good answer).
2. For a new topic, copy [`_template`](_template/README.md) into the right area folder and number it.
3. For a new production question, copy [`production-genai/_template.md`](production-genai/_template.md).
4. Put ideas for later in [`BACKLOG.md`](BACKLOG.md).

## Notes

- Answers are meant to be checked, not memorised. Where a number or a claim matters, verify it against a primary source (paper or docs) before using it in an interview.
- Numbers marked "made-up" or "example" illustrate the idea and are not benchmarks.
- "From my projects" lines say what was really built and measured, and what was not. Keep that honesty in interviews.
- The first topic list (AI inference) comes from a short video by @vishakha.sadhwani. The explanations are written separately.
- Related projects: [semantic-cache-assistant](https://github.com/siddhantjain603/semantic-cache-assistant), [hybrid-rag-assistant](https://github.com/siddhantjain603/hybrid-rag-assistant), [resume-guard](https://github.com/siddhantjain603/resume-guard), [apply-agent](https://github.com/siddhantjain603/apply-agent).
