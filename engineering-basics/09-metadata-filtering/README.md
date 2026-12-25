# Metadata filtering in retrieval

> **Ek line me:** Similarity search se pehle metadata (tenant, access group, date, type) se candidates chhaanto, taaki sahi aur permitted documents hi mile.

## Definition
Every stored chunk carries metadata fields next to its embedding (tenant_id, department, document type, date, version, access group). Metadata filtering restricts the search to chunks whose metadata match a condition. A **pre-filter** applies the condition before or during the vector search. A **post-filter** takes the top-k first and removes non-matching results afterwards.

## Hinglish me samjho
- Vector search sirf "matlab" dekhta hai. "Yeh document kiska hai, kaun dekh sakta hai" metadata batata hai.
- **Pre-filter:** pehle `tenant_id = A` wale chunks me hi dhundo, phir top-k. Sahi aur secure.
- **Post-filter:** pehle poore index se top-10 lo, phir tenant se chhaanto. Agar top-10 me sab doosre tenant ke hain to result khaali ya kam. Aur galti se leak ka risk.
- Use cases: tenant isolation, access control, "sirf 2025 ke documents", "sirf policy documents", latest version only.

## Examples

**Example 1: Tenant isolation**
Do company ek hi index share karti hain. Har query pe `tenant_id` (server side token se, user input se nahi) ka pre-filter lagta hai. Company A ko B ka chunk kabhi retrieve hi nahi hota.

**Example 2: Post-filter ki dikkat**
Query "leave policy". Poore index ka top-10 me 9 chunks doosre tenants ke. Post-filter ke baad 1 bacha. User ko adhura context mila, jabki uske tenant me achhe chunks the. Pre-filter me top-10 usi tenant ke hote.

**Example 3: Access groups**
HR documents sirf HR group ko. Chunk pe `access_group = hr`, query pe user ke groups ka filter.

## Dhyan dene wali baatein
- Filter **ek hi wrapper function** me enforce karo, taaki koi code path bhool na jaye.
- Jin fields pe filter lagta hai unpe index (filterable field) banao, warna search dheeri hoti hai. Bahut zyada selective filter ANN search ki quality ya speed pe asar daal sakta hai, vector DB ke docs dekho.
- Hybrid search me **dono** (BM25 aur dense) legs pe wahi filter lagao, warna ek leg se leak ho sakta hai.
- Metadata ingestion ke waqt sahi daalna zaroori hai. Galat tag ka matlab galat access.
- Bahut sensitive customers ke liye alag index ya namespace filter se zyada safe hai.

## Why it matters
Multi-tenant ya permissioned RAG me galat document dikhna sirf galat jawab nahi, data leak hai. Filtering isko retrieval level pe rokti hai, LLM ke bharose nahi.

## Interview questions

**What is metadata filtering and why use it?**
Restricting vector search to chunks whose metadata match conditions such as tenant, access group or date, for isolation, permissions and relevance.

**Pre-filter vs post-filter?**
Pre-filter narrows candidates before or during the search, so top-k comes from permitted chunks. Post-filter trims after top-k, which can return too few results and risks leakage.

**How do you enforce document-level access control in RAG?**
Store access groups as metadata at ingestion, take the user's identity and groups from the auth token, and apply them as a mandatory pre-filter in one retrieval wrapper, on every retrieval leg.

**Where does the tenant ID come from?**
From the server-side auth token, never from the request body.

**When would you use separate indexes instead of filters?**
For regulated or very sensitive tenants, or when isolation must be provable. Filters are cheaper but depend on every query applying them.

## Connection to my projects
I checked my repos (hybrid-rag-assistant, brand-guardian, github-assistant-mcp) and none implements retrieval-time metadata filtering. hybrid-rag-assistant stores source file and span for evaluation, and brand-guardian keeps source and page information on chunks, but neither filters on them at query time. In an interview I say it is how I would design a multi-tenant version, not something I have built. semantic-cache-assistant has no tenant, model or prompt-version filter either.

## Sources
- Azure AI Search filters, Qdrant payload filtering, pgvector with SQL WHERE, Pinecone metadata filtering: from memory, not re-checked. Open the docs of the vector DB you use before claiming exact filtering behaviour.

## My own questions
- Q: 
  A: 

---
[Previous](../08-semantic-caching/README.md)
