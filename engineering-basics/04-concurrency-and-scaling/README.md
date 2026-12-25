# Concurrency and scaling (async, threads, processes, workers)

> **Ek line me:** Pehle dekho kaam I/O wala hai ya CPU wala, phir chuno: async, threads, processes ya zyada machines. Lamba kaam queue me jaata hai.

## Definition
Concurrency is making progress on many tasks at once. For I/O-bound work (waiting on networks or disks), async code or threads let waits overlap. For CPU-bound Python work, the GIL means threads do not help, so you use several processes (workers) or more machines. Scaling out means adding workers or machines behind a load balancer; long jobs go into a queue and are handled by background workers.

## Hinglish me samjho
- **Async:** ek waiter, kai table. `await` ka matlab "main wait kar raha hu, doosra kaam karo". Total time sabse lambe wait jitna hota hai (sab ke wait ka jod nahi).
- **Blocking call (`time.sleep`, `requests.get`) async me:** waiter kitchen ke darwaze pe khada ho gaya, baaki sab ruk gaye.
- **GIL:** ek time pe ek hi thread Python code chalata hai (ek chaaku). I/O me thread chaaku chhod deta hai, CPU kaam me nahi.
- **Workers (`--workers 4`):** 4 alag processes ek saath. Har ka apna event loop aur apni memory. Cores se zyada workers se CPU kaam tez nahi hota.
- **Memory share nahi hoti:** cache ya session Python dict me rakhoge to har worker ki alag copy hogi. Shared cheez Redis ya DB me rakho.
- **Lamba kaam:** queue me daalo, API `202` + job ID de, background worker kaam kare.

## Examples

**Example 1: Async se kitna fark**
3 users, har kaam 2 s ka wait. Ek ke baad ek: 6 s. Async me: ~2 s.

**Example 2: CPU kaam aur workers**
100 requests, har ek 2 s ka CPU kaam, 4 cores. Ek saath 4 chalti hain, to 100 x 2 / 4 = 50 s me khatam. Workers 4 se 20 kar do to bhi lagbhag wahi. Fix: machines badhao (16 cores par ~12.5 s) ya request ko queue me daalo.

**Example 3: Worker ki memory**
Har worker 2 GB ka model load karta hai. 8 workers = 16 GB RAM. RAM jitni ho utne hi workers.

## Decision table: bhaari requests aaye to

| Situation | Bottleneck kya hai | Kya karein | Kya NA karein |
|---|---|---|---|
| Zyada requests, kaam **I/O wala** (LLM, DB, HTTP calls) | Bahar ki service ka rate limit | `async def` + `await`, aur `Semaphore` se concurrency cap | Sirf workers badhana, pehle async aur cap dekho |
| Sync library hi use karni hai (async version nahi) | Threads ki limit (FastAPI me default lagbhag 40) | Plain `def` endpoint, ya `run_in_threadpool` | `async def` ke andar blocking call |
| Kaam **CPU wala** (bhaari compute) | CPU cores | Workers = cores ke barabar | Cores se zyada workers |
| CPU load aur badhta hai | Ek machine ke cores | **Machines badhao** (horizontal scaling) | Sirf workers badhana |
| Kaam **lamba** (kai second ya minute) | Request ka timeout aur connection | **Queue** + background workers, API `202` + job ID de | Request ke andar hi chalana |
| Workers ke beech **shared data** (cache, session) | Har process ki memory alag hai | **Redis ya DB** me rakho | Python dict me |
| Load achanak bahut badh jaaye | Poore system ki capacity | `429` ya queue, aur **autoscaling** | Sabko ek saath chalne dena |
| Har worker ek **bada model** load karta hai | RAM | Utne hi workers jitni RAM jhele (workers x model size) | Sirf cores dekhkar workers badha dena |

**Teen sawal har baar:**
1. Kaam I/O wala hai ya CPU wala?
2. Kitna lamba hai (millisecond, second ya minute)?
3. Workers ke beech koi shared state to nahi chahiye?

## Why it matters
AI services me bahut kaam LLM calls ka wait hota hai, aur kuch kaam bhaari CPU ya memory ka hota hai. Galat chunav se service ya to dheemi ho jaati hai, ya zyada kharch karti hai, ya traffic badhne par gir jaati hai.

## Interview questions

**100 heavy requests arrive at once. Do you add workers?**
It depends on the work. If it is I/O-bound, async with a concurrency cap handles it, and the real limit is the provider's rate limit. If it is CPU-bound, workers should match cores, so I add machines instead. If it is long-running, I put it in a queue with background workers and return a job ID. In every case I set a concurrency limit and autoscale.

**What does `--workers 4` do?**
It starts four separate processes, each with its own event loop and memory, and distributes incoming requests among them.

**Why can in-memory state break with several workers?**
Each worker has its own copy, so one request may reach a worker that has not seen the earlier state. Shared state belongs in Redis or a database.

**When do you use threads, async or processes?**
Async or threads for I/O-bound work, processes for CPU-bound Python work, and native libraries (which release the GIL) for heavy numeric work.

**How do you protect a backend from too many requests?**
A concurrency limit with `429` or a queue, rate limiting per client, timeouts, and autoscaling.

## Connection to my projects
brand-guardian runs its blocking audit graph with `run_in_threadpool` and limits concurrent audits, returning 429 when full. Note that the limit is a counter inside one process, so with several workers the real limit is multiplied by the number of workers; a shared counter in Redis would fix that. github-assistant-mcp keeps chat history in process memory, so it also needs Redis or a database before it can run with more than one worker.

## Sources
- [FastAPI docs: Concurrency and async / await](https://fastapi.tiangolo.com/async/) (found through search, not read in full)
- [Python docs: Coroutines and Tasks (asyncio)](https://docs.python.org/3.11/library/asyncio-task.html) (found through search, not read in full)
- The default FastAPI threadpool size (about 40), worker sizing rules and queue patterns: written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-python-for-ai-engineers) | [Next](../05-generators-and-streaming)
