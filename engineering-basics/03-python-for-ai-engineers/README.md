# Python for AI engineers

> **Ek line me:** async, GIL, generators, type hints aur Pydantic. Inhe samajhna padta hai kyunki FastAPI, streaming aur LLM calls sab inpe chalte hain.

## Definition
These are the Python features that decide how an AI service behaves under load: `async`/`await` for waiting on many network calls at once, the Global Interpreter Lock (GIL) that limits CPU parallelism in threads, generators for streaming data lazily, and type hints with Pydantic for validating data at the edges of the system.

## Hinglish me samjho
- **async/await:** ek thread, kai kaam. Jab ek kaam network ka jawab ka intezaar karta hai (`await`), tab event loop doosra kaam chala deta hai. LLM ya HTTP calls jaise intezaar wale kaamon ke liye bahut achha.
- **Blocking call async me:** agar `async def` ke andar tum bhaari ya blocking cheez chalaoge (jaise `requests.get`, `time.sleep`, lamba CPU kaam), to poora event loop ruk jaata hai aur baaki sab requests atak jaati hain.
- **GIL:** CPython me ek time pe ek hi thread Python bytecode chalata hai. To threads se I/O wale kaam tez ho jaate hain, par CPU wale kaam nahi. CPU kaam ke liye multiprocessing (ya native library jaise NumPy).
- **Generator (`yield`):** poora list banane ki jagah ek-ek karke deta hai. Memory bachti hai, aur LLM ke tokens stream karne me kaam aata hai.
- **Type hints + Pydantic:** hints sirf likhne ke liye hain, Python unhe chalate waqt nahi rokta. Pydantic runtime pe data check karta hai, isliye API input aur model ke JSON output ko validate karne me use hota hai.

## Examples

**Example 1: 5 LLM calls ek saath**
Har call 2 s leti hai. Ek ke baad ek: 10 s. `asyncio.gather` se ek saath: lagbhag 2 s. Par agar provider ke rate limit ka dhyan na rakho to 429 milega, isliye `asyncio.Semaphore(3)` jaisa limit lagate hain.

**Example 2: FastAPI me blocking kaam**
`def` wale endpoints FastAPI threadpool me chalata hai. `async def` wale seedhe event loop pe. Agar `async def` ke andar 60 s ka blocking kaam kiya, to us time server baaki requests ko jawab nahi de paata. Fix: kaam ko `def` me rakho, ya `run_in_threadpool` se chalao, ya sach me async library use karo.

**Example 3: Token streaming**
Model se tokens ek-ek karke aate hain. Ek (async) generator har token `yield` karta hai, aur FastAPI use Server-Sent Events ki tarah client ko bhejta hai. User ko pehla token jaldi dikhta hai, poore jawab ka intezaar nahi.

## Why it matters
Ek galat blocking call poore AI service ko dheema kar sakti hai. Aur LLM ka output unstructured hota hai, to Pydantic se validate karna zaroori hai.

## Interview questions

**When does async help and when does it not?**
It helps when the program spends its time waiting on I/O, such as HTTP calls to model providers, because other tasks run while one waits. It does not help CPU-bound work, which would block the event loop; that needs processes or native code.

**What is the GIL?**
In standard CPython only one thread executes Python bytecode at a time, so threads do not speed up CPU-bound Python code, though they work well for I/O-bound code because the lock is released while waiting. An experimental free-threaded build exists in recent versions; check the current status before relying on it.

**`def` vs `async def` in FastAPI?**
`async def` runs on the event loop, so everything inside must be non-blocking. `def` runs in a threadpool, so blocking code is safe there. Putting blocking code inside `async def` stalls all other requests.

**What is a generator and where do you use one in an LLM app?**
A function that yields values one at a time instead of building a full list. I use it to stream tokens, and to process large files or batches without loading everything into memory.

**Why Pydantic if Python has type hints?**
Hints are not enforced at runtime. Pydantic validates and converts data when it arrives, so a malformed request or a model reply that is not the JSON I asked for fails with a clear error instead of breaking later.

**What is a common Python bug you watch for?**
A mutable default argument (for example `def f(x=[])`), because the same list is shared between calls. I use `None` and create the list inside the function.

**How do you manage Python dependencies?**
A pinned lockfile (uv or pip-tools) so installs are reproducible, plus a virtual environment per project.

## Connection to my projects
brand-guardian's audit graph is blocking (video download, polling, model calls), so the API runs it with `run_in_threadpool` to keep the event loop free, and it validates the model's JSON with Pydantic and retries once. It also uses a temporary directory with automatic cleanup for each audit. github-assistant-mcp uses async code for the MCP session, with a timeout on each request.

## Sources
- [FastAPI docs: Concurrency and async / await](https://fastapi.tiangolo.com/async/) (found through search, not read in full)
- [Python docs: Coroutines and Tasks (asyncio)](https://docs.python.org/3.11/library/asyncio-task.html) (found through search, not read in full)
- GIL, generators, Pydantic and mutable defaults: standard Python behaviour, written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-databases) | [Next](../04-concurrency-and-scaling)
