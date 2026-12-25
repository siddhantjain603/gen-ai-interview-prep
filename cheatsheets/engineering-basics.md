# Cheat sheet: Engineering basics

One page for last-minute revision. Details are in [`engineering-basics/`](../engineering-basics/README.md).

| Topic | Ek line me | Say this (definition) | Be ready for |
|---|---|---|---|
| [HTTP and APIs](../engineering-basics/01-http-and-apis/README.md) | Har LLM app ek API hai. Status code, timeout, retry aur idempotency galat ho to app tootta hai ya paisa dubara kharch hota hai. | HTTP is the request and response protocol most services speak: a client sends a method, URL, headers and body, and the server replies with a status code, headers and body. An API is the contract on top of it. | What is idempotency and why does it matter for retries? |
| [Databases](../engineering-basics/02-databases/README.md) | Data kahan rakhna hai (SQL, NoSQL, cache, vector DB) aur usse tez kaise padhna hai (index). Galat chunav se app dheema ya galat data wala ban jaata hai. | A database stores data durably and lets you query it. SQL databases use tables, schemas and ACID transactions; NoSQL stores trade some of that for flexibility or scale; an index makes chosen lookups fast at the cost of storage and slower writes. | SQL or NoSQL, how do you choose? |
| [Python for AI engineers](../engineering-basics/03-python-for-ai-engineers/README.md) | async, GIL, generators, type hints aur Pydantic. Inhe samajhna padta hai kyunki FastAPI, streaming aur LLM calls sab inpe chalte hain. | These are the Python features that decide how an AI service behaves under load: `async`/`await` for waiting on many network calls at once, the Global Interpreter Lock (GIL) that limits CPU parallelism in threads, generators for streaming data lazily, and type hints with Pydantic for validating data at the edges of the system. | When does async help and when does it not? |
