# Embeddings

> **Ek line me:** Embedding text ka 'GPS location' hai meaning ke map pe. Milte-julte matlab paas aate hain.

## Definition
An embedding is a dense vector that represents the meaning of a text, produced by an embedding model. Similar texts get nearby vectors, compared with cosine similarity or cosine distance (1 minus similarity).

## Hinglish me samjho
- Embedding model text ko numbers ki list (vector) bana deta hai. Matlab milta ho to vectors paas hote hain.
- Search me tum sawal ka vector banate ho aur sabse paas wale document vectors dhundhte ho.
- Model alag domain me kamzor ho sakta hai, isliye apne data pe test karo.

## Examples

**Example 1: Paraphrase**
'reset my password' aur 'change my password' ke vectors paas hote hain. 'refund policy' door hota hai.

**Example 2: Storage**
384 dimensions x 4 bytes (float32) = 1,536 bytes per vector. 1 million vectors lagbhag 1.5 GB.

## Why it matters
Semantic search, RAG, caching and clustering all depend on embeddings.

## Interview questions

**Cosine vs dot product?**
Cosine ignores vector length and compares direction. For normalised vectors they rank the same.

**Why not trust any embedding model for any domain?**
Models are trained on general text. Medical, legal or code text can behave differently, so measure retrieval quality on your own questions.

## Connection to my projects
P1 and P2 use all-MiniLM-L6-v2 (384 dimensions) for the cache and dense retrieval.

## Sources
- [Sentence-BERT](https://arxiv.org/abs/1908.10084) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../01-transformer-attention) | [Next](../03-sampling-temperature-top-p)
