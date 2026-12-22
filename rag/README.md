# RAG

Retrieval-augmented generation: indexing, search, ranking, grounding and evaluation.

| # | Topic | Ek line me |
|---|---|---|
| 1 | [Chunking](01-chunking/README.md) | Document ko chhote tukdon me todna taaki search sahi hisse tak pahunche. |
| 2 | [Hybrid search: BM25 and dense](02-hybrid-search/README.md) | Keyword search (BM25) aur meaning search (dense) dono chalao, dono ke fayde lo. |
| 3 | [Reciprocal rank fusion (RRF)](03-reciprocal-rank-fusion/README.md) | Alag alag search ki lists ko ranks ke basis pe milana, scores ko compare kiye bina. |
| 4 | [Reranking with cross-encoders](04-reranking/README.md) | Pehle tez search se 20 candidates lo, phir ek dheema par sahi model unhe dobara sort kare. |
| 5 | [HyDE and query rewriting](05-hyde-query-rewriting/README.md) | Search se pehle sawal ko behtar banao: ya to nakli jawab likhwao (HyDE) ya sawal ko dobara likho. |
| 6 | [Parent-child retrieval](06-parent-child-retrieval/README.md) | Chhote tukdon pe search karo (precise), par LLM ko bade tukde (context) do. |
| 7 | [Vector search, ANN and HNSW](07-vector-search-ann/README.md) | Lakhon vectors me paas wale dhundhna: exact search dheema, ANN (HNSW) tez par approximate. |
| 8 | [RAG evaluation](08-rag-evaluation/README.md) | Retrieval aur generation ko alag naapo: kya sahi passage mila, aur kya jawab sahi aur source ke hisaab se tha. |
| 9 | [Grounding and citations](09-grounding-citations/README.md) | Jawab sirf diye gaye sources se aaye, [Source n] cite kare, nahi mile to mana kare. |
