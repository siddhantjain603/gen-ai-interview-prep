# Gen AI interview prep

My notes for Generative AI engineering interviews. One folder per topic, each with a short explanation, likely interview questions with answers, and a section for my own questions.

Each topic has an English definition (for interviews), a Hinglish explanation and two worked examples (for quick revision).

## Topics

| Area | Folder | Topics |
|---|---|---|
| LLM inference | [`llm-inference/`](llm-inference/README.md) | 20 topics: tokens, KV cache, batching, quantization, speculative decoding, disaggregated serving, goodput and more |

More areas will be added here (RAG, agents, evaluation, guardrails, system design).

## How to add a question

1. Open the topic folder and its `README.md`.
2. Add the question under **My own questions** (or under **Interview questions** once you have a good answer).
3. For a new topic, copy [`_template`](_template/README.md) (it has the same sections) into the right area folder and number it.

## Notes

- Answers are meant to be checked, not memorised. Where a number or a claim matters, verify it against a primary source (paper or docs) before using it in an interview.
- The first topic list comes from a short video on AI inference by @vishakha.sadhwani. The explanations are written separately.
- Related projects: [semantic-cache-assistant](https://github.com/siddhantjain603/semantic-cache-assistant), [hybrid-rag-assistant](https://github.com/siddhantjain603/hybrid-rag-assistant), [resume-guard](https://github.com/siddhantjain603/resume-guard), [apply-agent](https://github.com/siddhantjain603/apply-agent).
