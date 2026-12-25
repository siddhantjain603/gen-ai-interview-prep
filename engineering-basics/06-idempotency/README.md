# Idempotency

> **Ek line me:** Wahi request do baar chal jaye to bhi asar ek hi baar ka ho. Timeout ke baad retry isi se safe hota hai.

## Definition
An operation is idempotent if performing it once or many times has the same effect on the system. HTTP GET, PUT and DELETE are defined as idempotent, while a plain POST is not. To make a POST safe to retry, the client sends a unique idempotency key; the server stores the result of the first request under that key and returns the stored result for repeats instead of doing the work again.

## Hinglish me samjho
- Problem: request bheji, timeout aaya. Pata nahi server ne kaam kiya ya nahi. Retry karo to duplicate ho sakta hai (do order, do payment).
- "Balance 500 set karo" 5 baar chalao to 500 hi rahega (idempotent). "Balance me 100 jodo" 5 baar chalao to 500 jud jaayega (idempotent nahi).
- **Idempotency key:** client har kaam ke liye ek unique key (UUID) bhejta hai. Server pehli baar kaam karke result key ke saath save karta hai. Wahi key dobara aaye to naya kaam nahi, purana result wapas.
- AI apps me: agent ka write tool retry ya loop me do baar chal sakta hai, queue ka message do baar aa sakta hai, document dobara index ho sakta hai. Teeno jagah duplicate rokna hai.

## Examples

**Example 1: Payment retry**
Client ne `Idempotency-Key: k1` ke saath payment bheji. Server ne payment ki aur result `k1` ke saath save kiya. Timeout hua, client ne wahi `k1` se retry kiya. Server ne `k1` pehchani aur naya payment nahi kiya, purana result diya. Paisa ek hi baar kata.

**Example 2: Agent tool**
Agent ka `create_ticket(title)` tool loop ki wajah se 2 baar chala. Bina idempotency ke 2 tickets. Fix: tool arguments se ek key banao (ya agent run ID + step), aur tool pehle check kare ki yeh key pehle chal chuki hai kya.

**Example 3: Re-indexing**
Document dobara index karte waqt har chunk ko content ke hash se stable key do. Dobara chalane par wahi entries update hoti hain, duplicate nahi bante.

## Dhyan dene wali baatein
- Key kitne time tak yaad rakhni hai (jaise 24 ghante), iski limit rakho, warna storage badhta rahega.
- Wahi key **alag data** ke saath aaye to error do, purana result mat lautao.
- Do request ek saath wahi key lekar aayein to ek hi chalni chahiye (lock ya unique constraint).
- Message queues aam taur par "at least once" deliver karti hain, to receiver ko processed message IDs yaad rakhni chahiye.

## Why it matters
Retry reliability ke liye zaroori hai, par bina idempotency ke retry duplicate actions aur duplicate kharch paida karta hai. Agents ke saath yeh aur zaroori hai kyunki model ek tool ko dobara bhi call kar sakta hai.

## Interview questions

**What is idempotency and why does it matter?**
An idempotent operation has the same effect whether it runs once or many times. It matters because after a timeout the client cannot tell whether the server did the work, so a safe retry needs the operation to be idempotent.

**Which HTTP methods are idempotent?**
GET, PUT and DELETE are idempotent by definition (GET is also safe, meaning it does not change state). POST is not, and PATCH is not guaranteed to be.

**How do you make a POST idempotent?**
The client sends a unique idempotency key per logical action. The server stores the first result under that key and returns it for repeated requests, rejecting the same key with different data.

**How do you make an agent's tools safe to retry?**
Read tools are naturally safe. For write tools I add an idempotency key or check-before-write, require approval for irreversible actions, and cap retries.

**How do you handle duplicate messages from a queue?**
Assume at-least-once delivery, so the consumer records processed message IDs and ignores repeats, or makes the handler idempotent.

**How long do you keep idempotency keys?**
Long enough to cover the client's retry window (for example 24 hours), then expire them to limit storage.

## Connection to my projects
brand-guardian's indexing script is idempotent: every chunk gets a stable key (a hash of source, page, position and text), so re-running it updates entries instead of duplicating them. Its `POST /audit` is not idempotent: a retry runs a second audit and spends the cost again, and it has no idempotency key. apply-agent only creates drafts and never sends, which limits the damage of a repeated call, but I have not added keys to its tools; say that and name it as the next step.

## Sources
- [MDN: Idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent) (found through search, not read in full)
- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/methods) (found through search, not read in full)
- The `Idempotency-Key` header convention, key expiry and queue delivery guarantees: written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-generators-and-streaming/README.md) | [Next](../07-exponential-backoff-and-retries/README.md)
