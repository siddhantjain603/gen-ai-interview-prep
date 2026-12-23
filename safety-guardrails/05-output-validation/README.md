# Output validation and retries

> **Ek line me:** Model ka output code se jaancho (schema, source, rules), galat ho to bounded retry ya saaf failure.

## Definition
Output validation checks structure (schema), semantics (values allowed and grounded in the input) and policy (no PII, no unsafe content). On failure the system retries with the error message up to a limit, then fails safe. Decide per feature whether to fail closed (block) or open (pass with a warning).

## Hinglish me samjho
- Model ka output trusted nahi hota. Code se check karo.
- Retry me error message do. Limit rakho.
- Fail closed: block kar do (payments). Fail open: warning ke saath dikhao (search results). Feature ke hisaab se.

## Examples

**Example 1: Fail open**
Grounding checker khud fail hua. Jawab dikhao aur 'unknown' mark karo, chhupao mat.

**Example 2: Fail closed**
Extraction ne 3 retry ke baad bhi schema galat diya. Record reject karo aur saaf error do, galat data aage mat bhejo.

## Why it matters
The glue between a probabilistic model and a deterministic system.

## Interview questions

**How many retries?**
A small fixed number, often 1 to 3. More rarely helps and costs tokens and latency.

**What do you log?**
The failure reason and attempt count, so you can see which validations fail most and fix the prompt or schema.

## Connection to my projects
P3 has validation with retries; P2 returns unknown when the grounding check fails.

## Sources
- [Pydantic documentation](https://docs.pydantic.dev) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-jailbreaks) | [Next](../06-red-teaming)
