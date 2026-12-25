# Engineering basics

The non-GenAI foundations that AI-engineer interviews still ask about: HTTP and APIs, databases, the Python features behind FastAPI and streaming, how to scale concurrent requests, streaming, idempotency, retries, semantic caching, and metadata filtering.

| # | Topic | Ek line me |
|---|---|---|
| 1 | [HTTP and APIs](01-http-and-apis/README.md) | Har LLM app ek API hai. Status code, timeout, retry aur idempotency galat ho to app tootta hai ya paisa dubara kharch hota hai. |
| 2 | [Databases](02-databases/README.md) | Data kahan rakhna hai (SQL, NoSQL, cache, vector DB) aur usse tez kaise padhna hai (index). |
| 3 | [Python for AI engineers](03-python-for-ai-engineers/README.md) | async, GIL, generators, type hints aur Pydantic. FastAPI, streaming aur LLM calls inpe chalte hain. |
| 4 | [Concurrency and scaling](04-concurrency-and-scaling/README.md) | Pehle dekho kaam I/O wala hai ya CPU wala, phir chuno: async, threads, processes ya zyada machines. Lamba kaam queue me jaata hai. |
| 5 | [Generators and streaming](05-generators-and-streaming/README.md) | Generator ek-ek cheez `yield` karta hai. Streaming me LLM ka jawab tukdon me bhejte hain, taaki user ko pehla token jaldi dikhe. |
| 6 | [Idempotency](06-idempotency/README.md) | Wahi request do baar chal jaye to bhi asar ek hi baar ka ho. Timeout ke baad retry isi se safe hota hai. |
| 7 | [Exponential backoff and retries](07-exponential-backoff-and-retries/README.md) | Temporary error pe dobara try karo, har baar zyada wait aur thoda random wait ke saath. |
| 8 | [Semantic caching](08-semantic-caching/README.md) | Milte-julte sawal ka purana jawab dobara do, LLM call kiye bina. Tradeoff: galat hit se galat jawab. |
| 9 | [Metadata filtering](09-metadata-filtering/README.md) | Similarity search se pehle tenant, access group, date jaise metadata se candidates chhaanto (pre-filter). |
