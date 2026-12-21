# Goodput

> **Simple me:** Throughput me sirf wahi requests ginte hain jo SLO (jaise TTFT aur ITL ki limit) ke andar poori hui.

## What it is
Goodput is throughput counting only requests that meet the service-level objective, for example TTFT under 500 ms and ITL under 50 ms. In a batch where 7 of 10 requests finished fast enough, goodput is 7 and the three slow ones do not count. The term is used in the DistServe paper.

## Why it matters
A system tuned for raw throughput can pile up slow requests that users give up on. Goodput measures useful work, so it is a better target for production.

## Interview questions

**Why prefer goodput over throughput?**
Throughput rewards finishing slow requests. Goodput counts only the ones that met the latency targets users care about.

**How do you choose the SLO?**
From the product: for chat, a TTFT target for responsiveness and an ITL target near or above reading speed. Different products need different numbers.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../19-expert-parallelism) 
