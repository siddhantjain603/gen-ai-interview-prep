# Tensor parallelism

> **Ek line me:** Ek layer ke weight matrices ko kai GPUs me baant dena. Sab GPU milkar ek hi token pe kaam karte hain.

## Definition
Each layer's large matrices are split across GPUs. Every GPU computes its part of the layer and the results are combined with an all-reduce. It needs fast links between GPUs such as NVLink, because this communication happens in every layer. Pipeline parallelism is different: it puts different layers on different GPUs.

## Hinglish me samjho
- Ek layer ki badi matrices ko kai GPUs me baant do. Sab GPU ek hi token pe saath kaam karte hain aur har layer ke baad results jodte hain (all-reduce).
- Isme GPUs ke beech tez link (NVLink) chahiye, kyunki baat-cheet har layer me hoti hai.
- Pipeline parallelism alag hai: usme layers ko GPUs me baanta jata hai (GPU 1 ke paas pehli layers, GPU 2 ke paas baaki).

## Examples

**Example 1: 70B model, 2 GPUs**
FP16 me weights lagbhag 140 GB. Ek 80 GB GPU me nahi aate. 2 GPUs pe tensor parallelism se har GPU pe lagbhag 70 GB.

**Example 2: 4 GPUs**
Har layer ki matrix 4 hisson me kati. Har GPU apna hissa compute karta hai, phir NVLink pe all-reduce se result jud jata hai.

## Why it matters
It lets a model that does not fit on one GPU run at all, and it can reduce latency because several GPUs work on the same token.

## Interview questions

**When do you use tensor parallelism?**
When the model or its KV cache does not fit on one GPU, or when you need lower latency for a large model.

**What is the cost?**
Communication between GPUs in every layer. Over slow links it can erase the benefit, so it is normally used within one node.

**Tensor vs pipeline parallelism?**
Tensor splits inside each layer (all GPUs work on every layer). Pipeline splits the layers into stages (each GPU owns some layers), which needs less communication but leaves GPUs idle unless the pipeline is kept full.

## Sources
- [Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../14-paged-attention) | [Next](../16-speculative-decoding)
