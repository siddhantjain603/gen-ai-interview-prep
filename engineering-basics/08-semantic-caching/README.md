# Semantic caching

> **Ek line me:** Milte-julte sawal ka purana jawab dobara do, LLM call kiye bina. Tradeoff: galat hit se galat jawab mil sakta hai.

## Definition
A semantic cache stores past queries as embeddings together with their answers. For a new query it embeds the text, searches for a similar stored query, and if the similarity passes a threshold it returns the stored answer instead of calling the LLM. It saves cost and latency, but a wrong hit returns a wrong answer, so the threshold, scope and invalidation need care.

## Hinglish me samjho
- Exact cache sirf same text pe chalta hai. Semantic cache **matlab** pe chalta hai: "reset password" aur "password change kaise karu" ek hi jawab share kar sakte hain.
- Flow: query ko embed karo, cache me nearest dhundo, score threshold se upar to **HIT** (stored answer), warna **MISS** (LLM call, phir cache me save).
- Threshold ka tradeoff: bahut low to galat hits, bahut high to hits hi kam.
- Galat hit ka nuksan miss se bada hai: miss me sirf paisa jaata hai, galat hit me user ko galat jawab milta hai.

## Examples

**Example 1: Paraphrase HIT**
Pehle "How do I reset my password?" aaya, miss, LLM ne jawab diya, cache me save. Phir "I forgot my password, how to change it?" aaya, similarity high, **hit**, jawab turant.

**Example 2: Hard negative**
"How do I reset my username?" ka matlab alag hai, par embedding "reset password" ke kaafi paas hota hai. Threshold dheela ho to galat hit. Isliye eval me aise **hard negatives** zaroor rakho.

**Example 3: SKU / ID wala sawal**
"SKU001 ka rate kya hai?" aur "SKU002 ka rate kya hai?" lagbhag same embed hote hain, to SKU002 wale ko SKU001 ka rate mil sakta hai. Rate waise bhi badalta rehta hai.

## Kya cache karein, kya nahi
- **Achha fit:** FAQ, policy, support ke sawal, jahan jawab sabke liye same aur stable hai.
- **Mat karo:** personal data ("mera balance"), time-sensitive ("aaj ka score"), ID, SKU, order number, date ya number wale sawal.
- ID wale sawal ke tareeke: cache skip karo, ya extracted entity ko exact-match filter banao, ya database ya tool se live lookup karo (LLM ya cache ka kaam hi nahi), ya bahut chhota TTL rakho.

## Multi-tenant flow (query se answer tak)
1. **Auth:** tenant_id server side token se lo, user ke input se kabhi nahi.
2. **Eligibility check:** personal, live data ya ID wala sawal ho to cache skip.
3. **Normalize + embed** the query.
4. **Lookup with mandatory filter:** similarity search ke saath `tenant_id`, `model`, `prompt_version` (aur zarurat ho to access group) ka filter.
5. **HIT** (score threshold ke upar): stored answer do. **MISS:** normal pipeline (RAG + LLM).
6. **Validate** answer (error, refusal ya ungrounded jawab cache me mat jaane do).
7. **Save:** embedding, query, answer, tenant_id, model, prompt_version, TTL, source document IDs.

### Isolation ke tareeke
| Tareeka | Fayda | Nuksan |
|---|---|---|
| Shared index + tenant_id filter | Sasta, aasan | Filter bhoole to leak. Filter ek hi wrapper me enforce karo |
| Namespace per tenant | Leak ka risk kam, delete aasan | Bahut tenants ho to management badhta hai |
| Alag index per tenant | Sabse safe (bank, health jaise customers) | Mehenga |

### Invalidation
- TTL har entry pe.
- Source document badle to us document ki entries delete.
- Model ya prompt badle to `model` ya `prompt_version` bump karo.
- Tenant offboard ho to uska namespace delete.

## Dhyan dene wali baatein
- **Extra cost:** har request pe embedding aur vector search lagta hai. Hit rate kam ho to fayda kam.
- **Poisoning:** galat ya malicious jawab cache me gaya to sabko dikhega. Validated jawab hi cache karo.
- **Tenant-wise threshold:** alag tenants ke sawal alag tarah ke hote hain, to ek hi threshold sab pe fit nahi hota.
- **Metrics:** hit rate, **false-hit rate**, cost aur latency ki bachat, sab tenant-wise.
- **Prompt caching se confusion mat karo:** semantic cache poora jawab reuse karta hai (LLM call nahi). Provider ka prompt caching lambe prompt ke repeated hisse ka processing reuse karta hai, LLM phir bhi naya jawab banata hai.

## Why it matters
Support jaise workloads me bahut sawal milte-julte hote hain, to semantic cache cost aur latency dono kam kar sakta hai. Par galat hit seedha user trust todta hai, isliye threshold tuning, scope aur invalidation hi asli kaam hai.

## Interview questions

**What is semantic caching and how does it work?**
I embed the query, search stored query embeddings for a similar one, and if the similarity passes a threshold I return the stored answer without calling the LLM. On a miss I call the LLM and store the new pair.

**What is the main risk and how do you manage it?**
False hits: a similar-looking question with a different meaning gets the wrong answer. I tune the threshold on a labelled set that includes hard negatives, track the false-hit rate, and keep the threshold conservative.

**Would a semantic cache work for "price of SKU001"?**
Not reliably. Near-identical strings embed almost the same, so SKU002 could hit SKU001's entry, and prices change. I would bypass the cache for such queries, add the extracted entity as an exact-match filter, or use a structured lookup with a short TTL.

**How do you build a multi-tenant cache?**
Resolve the tenant from the auth token, and make every lookup filter on tenant, model and prompt version, ideally enforced in one wrapper or via per-tenant namespaces. Validate before storing, and use TTLs and source-document IDs for invalidation.

**How do you invalidate entries?**
TTL for expiry, deletion by source-document ID when content changes, and version fields (model, prompt) so old entries stop matching.

**Semantic cache vs provider prompt caching?**
A semantic cache skips the LLM call by reusing a whole answer. Prompt caching still runs the LLM but reuses processing of a repeated long prompt prefix, which makes input cheaper and faster.

## Connection to my projects
Checked in the semantic-cache-assistant repo:
- **What exists:** embedding with all-MiniLM-L6-v2, Redis vector search (RedisVL) with an in-memory fallback, a distance threshold of 0.25 set through `CACHE_DISTANCE_THRESHOLD`, a TTL of 86400 seconds, a runtime threshold slider, and hit, miss and latency analytics.
- **Threshold evidence:** `scripts/evaluate_threshold.py` on 13 test queries (6 paraphrases, 5 hard negatives, 2 easy negatives). At 0.30 there were 3 false positives (for example "reset username" matching "reset password"), and 0.25 gave the best F1 of 0.83 with 1 false positive. The set is small, so I treat it as a demonstration of the method, not a production estimate.
- **Gaps I can say plainly:** one global cache with no tenant isolation, no tenant, model or prompt-version filter, no skip rule or exact-match guard for IDs and SKUs, no source-document invalidation, no answer validation before storing, and no false-hit tracking in live traffic. The backend settings default for the threshold in `config.py` is 0.60, while `.env.example` and the README use 0.25, so the value in use depends on the `.env` file; I should align them.

## Sources
- [Redis: What is semantic caching](https://redis.io/blog/what-is-semantic-caching/) (found through search, not read in full)
- [RedisVL: Semantic cache](https://docs.redisvl.com/en/latest/user_guide/03_llmcache.html) (found through search, not read in full)
- Multi-tenant design, invalidation strategies and prompt caching comparison: written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../07-exponential-backoff-and-retries/README.md) | [Next](../09-metadata-filtering/README.md)
