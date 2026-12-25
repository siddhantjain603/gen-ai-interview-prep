# Databases

> **Ek line me:** Data kahan rakhna hai (SQL, NoSQL, cache, vector DB) aur usse tez kaise padhna hai (index). Galat chunav se app dheema ya galat data wala ban jaata hai.

## Definition
A database stores data durably and lets you query it. Relational (SQL) databases keep data in tables with a schema and give ACID transactions. NoSQL stores (document, key-value, wide-column, graph) trade some of that structure or consistency for flexibility or scale. An index is an extra data structure that makes certain lookups fast at the cost of extra storage and slower writes.

## Hinglish me samjho
- **SQL (Postgres, MySQL):** table, rows, joins. Data ka structure fix. Paisa, orders, users ke liye bahut achha.
- **Document DB (MongoDB, Cosmos DB):** JSON jaise flexible records. Structure badalta rehta ho to aasaan.
- **Key-value / cache (Redis):** key do, value lo, bahut tez. Zyada tar memory me.
- **Vector DB:** embeddings ke nazdiki neighbours dhoondhta hai (approximate search).
- **Index = kitab ka index.** Bina index ke DB poori table padhta hai (full scan). Index ke saath seedha sahi jagah pahunchta hai. Par har insert/update me index bhi update hota hai, to writes thode dheeme.
- **Transaction:** kai steps ek saath ya to sab ho jayein ya koi nahi (jaise paise ek account se kat'te aur doosre me jaate).

## Examples

**Example 1: Index ka asar**
`orders` table me 10 lakh rows. `WHERE user_id = 42` bina index ke har row dekhta hai. `user_id` pe index laga do to DB seedha us user ki rows tak jaata hai. Tarika: `EXPLAIN` chalao aur dekho query seq scan kar rahi hai ya index scan.

**Example 2: Cache-aside**
App pehle Redis me dekhta hai. Mila (hit) to wahi lauta deta hai. Nahi mila (miss) to DB se padhta hai, Redis me TTL ke saath rakhta hai, phir lautata hai. Data badle to cache entry hata do (invalidation), warna purana data dikhega.

**Example 3: Chat history kahan rakhein**
Sirf memory me rakhoge to server restart par history chali jayegi. Persist karna ho to Postgres ya Redis me session ID ke saath rakho, aur purani history ka size cap rakho.

## Why it matters
Har production AI app me kahin na kahin state hai: users, sessions, documents ka metadata, cache, embeddings. Sahi store aur index latency aur cost dono par asar daalte hain.

## Interview questions

**SQL or NoSQL, how do you choose?**
I start from the data and the queries. If the data is structured, has relations and needs transactions, I use SQL. If records are flexible documents, or I need very high write scale or simple key lookups, a document or key-value store can fit better. Many systems use both.

**What does an index do and what does it cost?**
It lets the database find rows without scanning the whole table, usually through a B-tree. The cost is extra storage and slower writes, because every write updates the index too. I index columns used in filters, joins and sorting, and check with EXPLAIN.

**What is a transaction and what does ACID mean?**
A transaction groups steps so they all succeed or all fail. ACID: Atomicity (all or nothing), Consistency (rules stay valid), Isolation (concurrent transactions do not see half-done work), Durability (committed data survives a crash).

**How is a vector database different from a normal one?**
A normal index answers exact or range lookups. A vector index finds approximate nearest neighbours of an embedding, using structures such as HNSW or IVF, trading a little accuracy for speed. Some relational databases also offer vector search through extensions such as pgvector, which keeps vectors next to the rest of the data.

**How do you cache LLM or database results safely?**
Choose a key that includes everything that changes the answer, set a TTL, invalidate when the source changes, and never cache failed or empty results.

**What is a connection pool?**
A set of reused database connections, so each request does not pay the cost of opening a new one, and the database is protected from too many connections.

## Connection to my projects
brand-guardian uses Azure AI Search as its vector store, and its indexing script uses stable keys, so re-running updates entries instead of duplicating them. hybrid-rag-assistant keeps its embeddings cached on disk. github-assistant-mcp keeps chat history per session in memory with a cap, so it is lost on restart; moving it to Redis or Postgres is the natural next step.

## Sources
- [PostgreSQL docs: Indexes, introduction](https://postgresql.org/docs/current/indexes-intro.html) (found through search, not read in full)
- ACID, cache-aside, connection pooling, HNSW and IVF: standard concepts written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-http-and-apis) | [Next](../03-python-for-ai-engineers)
