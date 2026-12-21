# LLM inference

How models are served: the metrics, the memory, and the tricks that make them fast.

## Basics

| # | Topic | One line |
|---|---|---|
| 1 | [Tokens](01-tokens/README.md) | Model text ko words me nahi, chhote tukdon (tokens) me padhta hai. |
| 2 | [Model weights](02-model-weights/README.md) | Weights model ke seekhe hue numbers hain. |
| 3 | [Latency](03-latency/README.md) | Ek request ko poora jawab milne me kitna time lagta hai. |
| 4 | [Throughput](04-throughput/README.md) | Poora system ek second me kitna kaam nikalta hai (tokens ya requests per second), sab users milake. |
| 5 | [Context window](05-context-window/README.md) | Model ek baar me kitne tokens dekh sakta hai. |

## Core optimisations

| # | Topic | One line |
|---|---|---|
| 6 | [Batching](06-batching/README.md) | Kai requests ko ek saath GPU pe chalana, taaki weights ek baar padhke sabke kaam aayein. |
| 7 | [KV cache](07-kv-cache/README.md) | Pehle tokens ke key/value tensors store karke rakhte hain, taaki har naye token pe sab kuch dobara compute na karna pade. |
| 8 | [Quantization](08-quantization/README.md) | Weights ko kam precision (jaise 16-bit se 4-bit) me store karna. |
| 9 | [Time to first token (TTFT)](09-time-to-first-token/README.md) | Request bhejne se pehla token aane tak ka time. |
| 10 | [Inter-token latency (ITL)](10-inter-token-latency/README.md) | Pehle token ke baad har agle token ke beech ka gap. |

## Serving engines

| # | Topic | One line |
|---|---|---|
| 11 | [Continuous batching](11-continuous-batching/README.md) | Batch fixed nahi rehta. |
| 12 | [Prefill vs decode](12-prefill-vs-decode/README.md) | Prefill: poora prompt ek saath process hota hai (compute-heavy). |
| 13 | [Prefix caching](13-prefix-caching/README.md) | Agar prompt ka shuruaati hissa same hai (system prompt, docs), to uska KV cache dobara use hota hai. |
| 14 | [Paged attention](14-paged-attention/README.md) | KV cache ko OS ki virtual memory ki tarah chhote blocks me baantna, taaki memory waste na ho. |
| 15 | [Tensor parallelism](15-tensor-parallelism/README.md) | Ek layer ke weight matrices ko kai GPUs me baant dena. |

## Scale and advanced

| # | Topic | One line |
|---|---|---|
| 16 | [Speculative decoding](16-speculative-decoding/README.md) | Chhota 'draft' model kai tokens guess karta hai, bada model unhe ek saath verify karta hai. |
| 17 | [Disaggregated serving](17-disaggregated-serving/README.md) | Prefill aur decode ko alag GPU pools pe chalana, taaki ek doosre ko slow na kare. |
| 18 | [KV-aware routing](18-kv-aware-routing/README.md) | Load balancer dekhta hai ki kis replica ke paas is request ka prefix cache pehle se hai, aur wahin bhejta hai. |
| 19 | [Expert parallelism](19-expert-parallelism/README.md) | Mixture-of-Experts models me alag alag 'experts' alag GPUs pe rakhna. |
| 20 | [Goodput](20-goodput/README.md) | Throughput me sirf wahi requests ginte hain jo SLO (jaise TTFT aur ITL ki limit) ke andar poori hui. |

