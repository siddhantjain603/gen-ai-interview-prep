# Generators and streaming

> **Ek line me:** Generator ek-ek cheez `yield` karta hai. Streaming me LLM ka jawab tukdon me bhejte hain, taaki user ko pehla token jaldi dikhe.

## Definition
A generator is a function that uses `yield` to produce values one at a time, pausing between them and resuming where it left off, so it never has to hold the whole result in memory. In LLM applications, streaming sends the model's output to the client in small pieces as it is generated, commonly over Server-Sent Events (SSE), which lowers the time to the first visible token without changing the total generation time.

## Hinglish me samjho
- Normal function sab kuch ek saath lautata hai (thali). Generator ek-ek chapati garam deta hai.
- Memory: 10 lakh items ki list poori memory leti hai, generator ek time pe ek item.
- LLM token ek-ek karke banata hai. Stream karne par pehla token ~0.5 s me dikhta hai (TTFT), poore 10 s ka intezaar nahi.
- **Streaming se total time kam nahi hota.** Bas wait chhota lagta hai (perceived latency).
- SSE: ek khuli HTTP connection jisme server `data: ...` ki lines bhejta rehta hai.
- `async def` + `yield` = async generator, aur `async for` se use padhte hain.

## Examples

**Example 1: Simple generator**
```python
def numbers():
    yield 1
    yield 2
    yield 3

for n in numbers():
    print(n)   # 1, 2, 3 ek-ek karke
```

**Example 2: FastAPI me token streaming**
```python
async def token_stream():
    async for token in llm.stream(prompt):
        yield f"data: {token}\n\n"

return StreamingResponse(token_stream(), media_type="text/event-stream")
```
Har token aate hi client ko chala jaata hai.

**Example 3: Numbers**
Jawab 10 s me banta hai. Bina streaming: user ko 10 s khaali screen. Streaming ke saath: pehla token ~0.5 s me. Total ab bhi 10 s.

## Dikkatein aur unke fix

| Dikkat | Kyun | Kya karein |
|---|---|---|
| Beech me error | Status 200 pehle hi ja chuka | Stream me `error` event bhejo, client use dikhaye |
| User ne page band kar diya | Model chalta rehta hai, paisa jaata hai | Disconnect pakadkar generation rok do |
| JSON ya guardrail check | Poora output aane se pehle validate nahi ho sakta | Structured output ko stream mat karo, ya poora hone ke baad check karo |
| Proxy buffering (jaise nginx) | Tukde jama hokar ek saath aate hain | Streaming ke liye buffering band karo |
| Logging aur cost | Final token count stream ke ant me pata chalta hai | Ant me ek summary log karo |

## Why it matters
Chat jaisi apps me user ki feel "kitni tez" ka bada hissa pehle token ke time pe tika hai. Par streaming guardrails, error handling aur cost tracking ko mushkil bana deti hai, isliye trade-off samajhna zaroori hai.

## Interview questions

**Why stream LLM responses?**
Because the model generates tokens one by one, so sending them as they are produced makes the first text appear quickly. It improves perceived latency and time to first token, but total generation time stays the same.

**What is a generator and why use one?**
A function with `yield` that produces values lazily, one at a time. It saves memory for large data and fits naturally with streaming.

**SSE vs WebSocket for streaming?**
SSE is one-way, simple and works over plain HTTP, which fits token streaming. WebSocket is two-way and suits interactive, bidirectional use at the cost of more infrastructure.

**What goes wrong when you stream?**
Errors after the stream has started (the status is already 200), clients that disconnect while the model keeps generating, guardrails or JSON validation that need the full output, and proxies that buffer the chunks.

**How do you stop wasting tokens when a user leaves?**
Detect the client disconnect and cancel the generation task.

**Can you stream structured JSON output?**
You can stream the text, but you cannot validate it until it is complete, so I either stream only the display text or parse and validate at the end.

## Connection to my projects
apply-agent (P4) uses a generator: the agent's `stream` method yields the graph state after each step, and the Streamlit page shows a live trace as steps complete. That is streaming of steps, not of model tokens. My other projects return the full answer at once; token streaming over SSE is a natural next step for any of them, and it would raise the guardrail and error-handling questions in the table above.

## Sources
- [FastAPI docs: Concurrency and async / await](https://fastapi.tiangolo.com/async/) (found through search, not read in full)
- SSE format, `StreamingResponse` usage, proxy buffering and token streaming behaviour: written from memory and not re-checked

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-concurrency-and-scaling) | [Next](../06-idempotency)
