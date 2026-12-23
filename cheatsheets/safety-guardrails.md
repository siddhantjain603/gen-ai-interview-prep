# Cheat sheet: Safety and guardrails

One page for last-minute revision. Details are in [`safety-guardrails/`](../safety-guardrails/README.md).

| Topic | Ek line me | Say this (definition) | Be ready for |
|---|---|---|---|
| [Prompt injection](../safety-guardrails/01-prompt-injection/README.md) | Data ke andar chhupa instruction jo model ko apna kaam chhodkar kuch aur karne bolta hai. | Prompt injection is text that tries to override the developer's instructions. | Can prompt injection be fully prevented? |
| [Indirect and hidden-text attacks](../safety-guardrails/02-indirect-injection/README.md) | Attack user se nahi, us file ya page se aata hai jo system padhta hai. | Indirect injection places instructions in third-party content that the application ingests. | Why is RAG exposed to this? |
| [PII detection and masking](../safety-guardrails/03-pii-masking/README.md) | Model ko bhejne se pehle naam, email, phone jaisi personal cheezein chhupa do. | PII masking replaces personal data (emails, phone numbers, links, names) with placeholders before text is sent to a model or logged. | Why measure recall rather than accuracy? |
| [Jailbreaks](../safety-guardrails/04-jailbreaks/README.md) | User model ko uske safety rules todne ke liye role-play ya trick se manata hai. | A jailbreak tries to make a model produce content its safety training should refuse, using role-play, hypotheticals, encodings, many-shot examples or adversarial strings. | Jailbreak vs prompt injection? |
| [Output validation and retries](../safety-guardrails/05-output-validation/README.md) | Model ka output code se jaancho (schema, source, rules), galat ho to bounded retry ya saaf failure. | Output validation checks structure (schema), semantics (values allowed and grounded in the input) and policy (no PII, no unsafe content). | How many retries? |
| [Red teaming](../safety-guardrails/06-red-teaming/README.md) | Apne hi system pe attacks chalao aur naapo ki kitne safe nikle. | Red teaming systematically attacks your own system with a catalogue of techniques, runs them at different defence levels and measures attack success rate with a judge, preferably plain code. | How do you avoid fooling yourself? |
