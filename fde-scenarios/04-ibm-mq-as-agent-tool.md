# The only way to reach a live system is IBM MQ. How would you turn it into an agent tool?

## Why they ask
Message queues are asynchronous: you send a message and the reply comes later, maybe never. An agent tool call expects an answer. They want to see how you bridge the two without duplicates or hangs.

## How to structure your answer
1. Wrap the queue as a tool with a typed request
2. Correlation ID to match each reply to its request
3. Wait with a timeout, then return a tracking ID, not an error
4. Idempotency, so a retry does not send the action twice
5. Dead-letter queue and monitoring
6. Read vs write: approval for writes

## Model answer (English, say this)
I would wrap the queue in a small service that the agent sees as a normal tool with typed inputs, like `get_order_status(order_id)`. When the tool is called, the service puts a request on the request queue with a unique correlation ID and waits on the reply queue for a message carrying the same ID. If the reply arrives within a short timeout, the tool returns it. If not, the tool does not fail and does not retry blindly; it returns a "pending" result with a tracking ID, and a second tool, `check_request(tracking_id)`, lets the agent look again later. That avoids sending a duplicate request. For anything that changes state, I add an idempotency key so a retry cannot apply the action twice, and I require human approval for risky actions. Operationally I add a dead-letter queue for messages that cannot be processed, and monitoring for queue depth, reply latency and timeouts.

## Hinglish me samjho
- Queue = bhejo aur reply baad me aata hai. Tool ko "ab ke ab jawab" chahiye. Bridge banana hai.
- Har request ko correlation ID do, reply usi ID se match karo.
- Timeout par error mat do, "pending + tracking ID" do. Agent baad me status check kare, naya request na bheje.
- Write wale kaam me idempotency key aur approval.

## Follow-up questions and how to answer

**What if the reply arrives after the timeout?**
It is stored under the tracking ID, so `check_request` finds it. Nothing is lost and nothing is sent twice.

**What if the same message is delivered twice?**
Queues usually guarantee at-least-once delivery, so the consumer must be idempotent: it remembers processed IDs and ignores repeats.

**Why not make the agent wait longer?**
A long wait ties up the agent loop and the user. Return quickly with a status and let the user or agent come back.

**How does the agent know it should check back?**
The tool's description and its result say so: "pending, use check_request with this ID".

## Common mistakes
- Retrying on timeout, which sends the same request twice.
- No correlation ID, so replies are matched by guesswork.
- Exposing raw queue operations (`put`, `get`) as tools to the model.
- Ignoring poison messages that block the queue.

## From my projects (be honest about what was and was not done)
I have not worked with IBM MQ. The pattern is similar to brand-guardian's long job: it polls Video Indexer with a deadline, a timeout becomes a clear ERROR state instead of a fake result, and a concurrency limit protects the backend. Use that as the example of handling a slow external system, and say the queue part would be new work.

## My own follow-ups
- Q: 
  A: 

---
[Previous](03-nightly-fixed-width-file.md) | [Next](05-slow-flaky-soap-service.md)
