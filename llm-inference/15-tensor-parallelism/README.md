# Tensor parallelism

> **Simple me:** Ek layer ke weight matrices ko kai GPUs me baant dena. Sab GPU milkar ek hi token pe kaam karte hain.

## What it is
Each layer's large matrices are split across GPUs. Every GPU computes its part of the layer and the results are combined with an all-reduce. It needs fast links between GPUs such as NVLink, because this communication happens in every layer. Pipeline parallelism is different: it puts different layers on different GPUs.

## Why it matters
It lets a model that does not fit on one GPU run at all, and it can reduce latency because several GPUs work on the same token.

## Interview questions

**When do you use tensor parallelism?**
When the model or its KV cache does not fit on one GPU, or when you need lower latency for a large model.

**What is the cost?**
Communication between GPUs in every layer. Over slow links it can erase the benefit, so it is normally used within one node.

**Tensor vs pipeline parallelism?**
Tensor splits inside each layer (all GPUs work on every layer). Pipeline splits the layers into stages (each GPU owns some layers), which needs less communication but leaves GPUs idle unless the pipeline is kept full.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../14-paged-attention) | [Next](../16-speculative-decoding)
