# HTTP and APIs

> **Ek line me:** Har LLM app ek API hai. Status code, timeout, retry aur idempotency galat ho to app tootta hai ya paisa dubara kharch hota hai.

## Definition
HTTP is the request and response protocol most services speak. A client sends a method (GET, POST...), a URL, headers and an optional body; the server replies with a status code, headers and a body. An API is the contract on top of it: which URLs and methods exist, what they accept and what they return, how callers authenticate, and how failures are reported.

## Hinglish me samjho
- Method batata hai kya karna hai: GET padho, POST banao, PUT badlo, DELETE hatao.
- Status code batata hai kya hua: 2xx theek, 4xx tumhari galti, 5xx server ki galti.
- **Idempotent** matlab: wahi request 2 baar bhejo to bhi asar ek hi baar ka ho. GET, PUT, DELETE idempotent hain. Plain POST nahi (do baar bheja to do order ban sakte hain).
- Timeout ke baad retry tabhi karo jab request safe ho, ya idempotency key lagi ho. Warna duplicate ho jayega.
- LLM ki slow call me 30 second lag sakte hain, isliye timeout, streaming aur background job sochna padta hai.

## Examples

**Example 1: Status codes jo roz kaam aate hain**
- 200 OK, 201 Created, 202 Accepted (kaam shuru hua, abhi khatam nahi), 204 No Content.
- 400 bad request, 401 login nahi (authentication), 403 login hai par permission nahi (authorisation), 404 nahi mila, 409 conflict, 422 data ka format galat (FastAPI ka default validation error), 429 bahut zyada requests.
- 500 server bug, 502 / 503 / 504 upar ki service ya gateway ka masla (503 = abhi available nahi, 504 = upstream ka timeout).

**Example 2: Retry kaise karein**
Ek call fail hui (503). Turant retry mat karo. Pehle 1 s, phir 2 s, phir 4 s ruko (exponential backoff), aur har baar thoda random jodo (jitter), taaki 1000 clients ek saath dobara na takraayein (retry storm). 3-4 koshish ke baad ruk jao. Agar server `Retry-After` header de to usi ke hisaab se ruko.

**Example 3: Payment ya order ka POST**
Client ne POST bheja, timeout aa gaya, par server ne request process kar li thi. Retry karne par double order. Fix: client har logical kaam ke liye ek `Idempotency-Key` bhejta hai, server us key ka pehla result yaad rakhta hai aur dubara wahi lauta deta hai.

## Why it matters
LLM apps providers ki APIs ko call karte hain (rate limits, 429, timeouts) aur khud bhi API hain (FastAPI). Sahi status codes, timeouts aur retries se app stable rehta hai aur bill nahi badhta.

## Interview questions

**What is idempotency and why does it matter for retries?**
An idempotent request has the same effect whether it is sent once or many times. It matters because after a timeout the client cannot know whether the server processed the request. Retrying a non-idempotent call such as a plain POST can duplicate the action, so I either retry only idempotent methods or send an idempotency key that the server uses to return the first result.

**401 vs 403?**
401 means the caller is not authenticated (missing or bad credentials). 403 means the caller is known but not allowed.

**How do you handle a 429 from an LLM provider?**
Respect `Retry-After` if present, back off exponentially with jitter, cap the retries, limit my own concurrency so I do not cause it, and fall back to another model or return a clear message if it persists.

**How do you serve a response that takes 30 seconds?**
Stream tokens to the user (Server-Sent Events are common for LLM output) so something appears quickly. For truly long jobs, return 202 Accepted with a job ID and let the client poll or receive a callback.

**SSE vs WebSocket?**
SSE is one-way (server to client) over plain HTTP, simple, and fits token streaming. WebSocket is two-way and fits interactive, bidirectional use, at the cost of more infrastructure.

**How do you secure an API?**
Authenticate every call (API key for service-to-service, bearer or OAuth tokens for users), authorise per action, use HTTPS, validate inputs, rate-limit, and keep secrets out of code and logs.

## Connection to my projects
brand-guardian's API returns 422 for an invalid YouTube URL, 429 when too many audits are running, 401 for a wrong API key and a generic 500 for crashes, and reports a failed audit as status ERROR instead of an HTTP error. It runs the audit inside the request, so a very long video holds the connection; a 202 plus job ID would be the next step. github-assistant-mcp uses per-session IDs, a request timeout and capped history.

## Sources
- [MDN: Idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent) (found through search, not read in full)
- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/methods) (found through search, not read in full)
- Status code meanings, `Retry-After` and idempotency keys: standard HTTP behaviour (RFC 9110), written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-databases)
