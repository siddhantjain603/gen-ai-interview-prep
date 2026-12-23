# Cheat sheet: RAG

One page for last-minute revision. Details are in [`rag/`](../rag/README.md).

| Topic | Ek line me | Say this (definition) | Be ready for |
|---|---|---|---|
| [Chunking](../rag/01-chunking/README.md) | Document ko chhote tukdon me todna taaki search sahi hisse tak pahunche. | Chunking splits documents into pieces for indexing. | How do you choose chunk size? |
| [Hybrid search: BM25 and dense](../rag/02-hybrid-search/README.md) | Keyword search (BM25) aur meaning search (dense) dono chalao, dono ke fayde lo. | BM25 is keyword ranking from term frequency and rarity, strong on exact terms such as error codes. | Why not only dense retrieval? |
| [Reciprocal rank fusion (RRF)](../rag/03-reciprocal-rank-fusion/README.md) | Alag alag search ki lists ko ranks ke basis pe milana, scores ko compare kiye bina. | RRF scores each document as the sum over result lists of 1 / (k + rank), with k usually 60. | Why RRF and not a weighted sum? |
| [Reranking with cross-encoders](../rag/04-reranking/README.md) | Pehle tez search se 20 candidates lo, phir ek dheema par sahi model unhe dobara sort kare. | A bi-encoder embeds query and passage separately, which is fast. | Why not use the cross-encoder on every document? |
| [HyDE and query rewriting](../rag/05-hyde-query-rewriting/README.md) | Search se pehle sawal ko behtar banao: ya to nakli jawab likhwao (HyDE) ya sawal ko dobara likho. | HyDE (hypothetical document embeddings): the LLM writes a hypothetical answer passage and its embedding is used for dense search. | When does HyDE hurt? |
| [Parent-child retrieval](../rag/06-parent-child-retrieval/README.md) | Chhote tukdon pe search karo (precise), par LLM ko bade tukde (context) do. | Documents are split twice: small child chunks are indexed and searched, but the larger parent chunk containing the match is returned to the LLM. | Why not just use large chunks? |
| [Vector search, ANN and HNSW](../rag/07-vector-search-ann/README.md) | Lakhon vectors me paas wale dhundhna: exact search dheema, ANN (HNSW) tez par approximate. | Exact nearest-neighbour search compares the query to every vector, which is O(n). | When is brute force fine? |
| [RAG evaluation](../rag/08-rag-evaluation/README.md) | Retrieval aur generation ko alag naapo: kya sahi passage mila, aur kya jawab sahi aur source ke hisaab se tha. | Retrieval metrics: Recall@k (was a relevant passage in the top k), MRR (mean reciprocal rank of the first relevant result) and nDCG. | Why score retrieval and generation separately? |
| [Grounding and citations](../rag/09-grounding-citations/README.md) | Jawab sirf diye gaye sources se aaye, [Source n] cite kare, nahi mile to mana kare. | Grounding means the answer is supported by the retrieved passages. | What are the limits of an LLM grounding check? |
