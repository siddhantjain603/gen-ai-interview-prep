# A mainframe sends one fixed-width file each night. How can an AI assistant use it?

## Why they ask
Legacy systems often have no API, only batch files. They want to see data engineering sense around an AI feature: parsing, validation, safe replacement and honesty about freshness.

## How to structure your answer
1. Parse by the file's layout spec (column positions), not by guessing
2. Validate the whole batch before using it
3. Load into a staging copy, then swap atomically
4. Keep the last good copy if the load fails
5. Tell the user how fresh the data is, in every answer
6. Make the assistant query clean structured data, not raw lines

## Model answer (English, say this)
A fixed-width file has no delimiters, so I would get the record layout from the owners, with start position, length and type of each field, and parse each row strictly by position. Then I validate the batch before anything else sees it: row count against a trailer or control total if one exists, required fields present, types and date formats correct, duplicate keys, and a sanity check against yesterday's size, for example rejecting a file that is suddenly 90 percent smaller. I load into a staging table, and only if every check passes do I swap it in atomically, so the assistant never sees a half-loaded day. If validation fails, I keep the last good copy, alert the owners, and make the assistant say "data as of 21 December" in every answer. For the AI part I would not let the model read raw rows. I would expose clean tables through a few well-defined tools or a search index, and the answer includes the as-of date and the source.

## Hinglish me samjho
- Fixed-width = har field ki position fix hoti hai. Layout spec lo, position se kaato.
- Poora batch validate karo (row count, types, duplicate keys, size jump) phir hi use karo.
- Staging me load, sab theek to swap. Fail ho to purani good copy rakho aur "data as of date" dikhao.
- Model ko raw lines mat do, saaf table ya tool do.

## Follow-up questions and how to answer

**What about encoding?**
Mainframe files are often EBCDIC or have packed-decimal fields. Confirm the encoding and field types with the owners and test on a sample before trusting any parse.

**What if the file is late or missing?**
The assistant keeps serving the last good copy, with its date, and the monitor alerts the owners. It never shows an empty result as if it were real.

**How do you handle sensitive fields?**
Drop or mask fields the assistant does not need at load time, before they reach the index or any log.

**How is it indexed for RAG?**
If users ask free-text questions, convert rows to documents with a stable key per record so a re-load updates entries instead of duplicating them.

## Common mistakes
- Splitting on spaces, which breaks on fields that contain spaces.
- Replacing yesterday's data before validating today's.
- Silent failure: the assistant answers from stale data without saying so.
- Giving the LLM the raw file instead of structured data.

## From my projects (be honest about what was and was not done)
I have not built a fixed-width ingestion pipeline. The closest things are brand-guardian's indexing script, which uses stable chunk keys so a re-run does not duplicate documents, and hybrid-rag-assistant's versioned index. Use those as the idea (idempotent loads, versioned data), and be clear the file parsing itself is new.

## My own follow-ups
- Q: 
  A: 

---
[Previous](02-runaway-agents.md) | [Next](04-ibm-mq-as-agent-tool.md)
