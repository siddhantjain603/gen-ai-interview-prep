# Structured outputs and validation

> **Ek line me:** Model se JSON lo jo schema se match kare, aur code me validate karo. Galat ho to bounded retry.

## Definition
Getting machine-readable output from a model: ask for JSON matching a schema (prompt, JSON mode, schema-constrained decoding or function calling), then validate with a library such as Pydantic. If validation fails, retry with the error message, up to a fixed limit.

## Hinglish me samjho
- Syntax sahi JSON ka matlab values sahi nahi. Isliye schema validation zaroori hai.
- Retry me model ko batao kya galat tha. Limit rakho, warna cost badhti rahegi.
- Jo value input text me hai hi nahi, wo model ne banayi ho sakti hai. Isliye grounding check bhi.

## Examples

**Example 1: Validation retry**
Schema: name (str), skills (list of str). Model ne skills ko ek string bhej diya. Validation error aaya, error message ke saath retry, ab list mili.

**Example 2: Grounding**
Resume me 'Python' likha hi nahi, par model ne skills me daal diya. Check karo ki har skill input text me hai.

## Why it matters
Every pipeline that feeds model output into code needs this.

## Interview questions

**Why validate even with JSON mode?**
JSON mode guarantees syntax, not that fields exist, have the right types or are true to the source.

**Why cap retries?**
Each retry costs tokens and latency, and a stuck case would loop. After the limit, fail clearly instead.

## Connection to my projects
P3 resume-guard has strict-JSON extraction with validation and retries. It is built and tested with fake models; the real-API run is still pending.

## Sources
- [Pydantic documentation](https://docs.pydantic.dev) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-prompt-engineering)
