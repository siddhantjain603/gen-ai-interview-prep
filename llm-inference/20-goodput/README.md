# Goodput

> **Ek line me:** Throughput me sirf wahi requests ginte hain jo SLO (jaise TTFT aur ITL ki limit) ke andar poori hui.

## Definition
Goodput is throughput counting only requests that meet the service-level objective, for example TTFT under 500 ms and ITL under 50 ms. In a batch where 7 of 10 requests finished fast enough, goodput is 7 and the three slow ones do not count. The term is used in the DistServe paper.

## Hinglish me samjho
- Throughput me har request ginti hai, chahe wo kitni bhi slow ho. Goodput me sirf wahi requests ginte hain jo SLO ke andar poori hui.
- SLO jaise: TTFT 500 ms se kam aur ITL 50 ms se kam.
- Sirf throughput badhane se system 'busy' dikhta hai, par user ko kaam ka jawab time pe nahi milta. Goodput asli useful kaam hai.

## Examples

**Example 1: 10 plates**
10 plates nikli, par sirf 7 time pe. Throughput 10, goodput 7.

**Example 2: 100 requests**
SLO: TTFT < 500 ms aur ITL < 50 ms. 100 me se 80 requests ne dono limit mili, to goodput 80. Agar tum batch badhao aur sirf 60 requests SLO me rahein, throughput badhne ke bawajood goodput gir gaya.

## Why it matters
A system tuned for raw throughput can pile up slow requests that users give up on. Goodput measures useful work, so it is a better target for production.

## Interview questions

**Why prefer goodput over throughput?**
Throughput rewards finishing slow requests. Goodput counts only the ones that met the latency targets users care about.

**How do you choose the SLO?**
From the product: for chat, a TTFT target for responsiveness and an ITL target near or above reading speed. Different products need different numbers.

## Sources
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving](https://arxiv.org/abs/2401.09670) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../19-expert-parallelism)
