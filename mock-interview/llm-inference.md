# Mock interview: LLM inference

## 1. Explain the difference between prefill and decode and why it matters.

**Must mention:** compute-bound vs memory-bound, TTFT vs ITL, interference

**Check:** [topic notes](../llm-inference/12-prefill-vs-decode/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 2. What is a KV cache and what limits it?

**Must mention:** reuse K and V, memory grows with context and users, batch size

**Check:** [topic notes](../llm-inference/07-kv-cache/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 3. Static vs continuous batching?

**Must mention:** iteration-level scheduling, no waiting for longest, utilisation

**Check:** [topic notes](../llm-inference/11-continuous-batching/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 4. Why does quantization speed up decode?

**Must mention:** memory-bound, fewer bytes per weight, quality trade-off, measure

**Check:** [topic notes](../llm-inference/08-quantization/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 5. How does speculative decoding keep output quality?

**Must mention:** draft proposes, target verifies, acceptance rule, same distribution

**Check:** [topic notes](../llm-inference/16-speculative-decoding/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 6. What is paged attention?

**Must mention:** blocks, no fragmentation, sharing, bigger batches

**Check:** [topic notes](../llm-inference/14-paged-attention/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 7. Prefix caching vs semantic caching?

**Must mention:** exact prefix reuse vs skipping the model, risks

**Check:** [topic notes](../llm-inference/13-prefix-caching/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 8. What is goodput?

**Must mention:** throughput under SLO, TTFT and ITL targets

**Check:** [topic notes](../llm-inference/20-goodput/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 9. When would you use tensor parallelism?

**Must mention:** model does not fit, all-reduce, NVLink, vs pipeline

**Check:** [topic notes](../llm-inference/15-tensor-parallelism/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

## 10. Why disaggregate prefill and decode?

**Must mention:** interference, separate scaling, KV transfer cost

**Check:** [topic notes](../llm-inference/17-disaggregated-serving/README.md)

**Your answer:**

> 

**Confidence (1 to 3):** 

