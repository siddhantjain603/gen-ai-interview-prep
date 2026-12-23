# Prompt engineering

> **Ek line me:** Prompt model ko kaam samjhane ka brief hai. Saaf brief aur 2-3 examples, to output behtar.

## Definition
Prompt engineering is designing the input so the model behaves reliably: clear instructions, role and context, examples (few-shot), required output format, delimiters around data, and, for non-reasoning models, step-by-step reasoning (chain of thought). Changes are judged with an evaluation set, not by eye.

## Hinglish me samjho
- Vague prompt = vague jawab. Kaam, audience, length aur format likho.
- Few-shot: asli sawal se pehle 2-3 solved examples do, model pattern pakad leta hai.
- Prompt badalne ke baad ek fixed dev set pe dobara naapo, warna ek case theek karte karte doosre bigad jate hain.

## Examples

**Example 1: Vague vs specific**
Vague: 'Summarize this.' Specific: 'Summarize in 3 bullets for a manager, max 15 words each, no jargon.'

**Example 2: Few-shot**
Ticket classification se pehle do examples do: 'App crashes on login' -> bug, 'How do I export data?' -> question. Phir asli ticket.

## Why it matters
Cheapest lever to improve quality, but only if changes are measured.

## Interview questions

**Zero-shot vs few-shot vs chain of thought?**
Zero-shot gives only instructions. Few-shot adds examples. Chain of thought asks for intermediate reasoning, which helps on multi-step problems but costs tokens and is less needed with reasoning models.

**How do you know a prompt change is better?**
Run old and new prompts on the same dev set, compare the metric and check for regressions per category. Keep a held-out test set untouched.

## Sources
- [Chain-of-Thought Prompting Elicits Reasoning](https://arxiv.org/abs/2201.11903) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../06-rlhf-dpo) | [Next](../08-structured-outputs)
