# You expose an internal API through an MCP server. How do you secure it?

## Why they ask
Forward-deployed and enterprise roles put agents in front of real internal systems. They want to see that you treat an MCP server like any other API gateway: identity, permissions, limits, and a human in front of risky actions. See also [`agents/06-mcp`](../agents/06-mcp/README.md) and [`production-genai/08`](../production-genai/08-secure-llm-app.md).

## How to structure your answer
1. Who is calling: authenticate the user, not just the agent
2. What they may do: authorise every tool call, least privilege
3. What the tool can do: narrow tools, validated inputs, read-only by default
4. What comes back: treat tool output as untrusted data
5. Limits and audit: rate limits, caps, logs
6. Risky actions: human approval

## Model answer (English, say this)
I would treat the MCP server as an API gateway in front of the internal API. First, identity: the server must know which human the request is for, so I authenticate the caller (for a remote server, OAuth or a signed token from the company identity provider) and pass that identity through, instead of one shared service account. Second, authorisation on every tool call, not once per session: the permission check runs inside the tool, using the user's rights, so the model cannot talk its way into more access. Third, I keep tools narrow and safe by design: one tool per business action, typed and validated inputs (reject path tricks and unexpected IDs), read-only by default, and writes switched on separately. Fourth, whatever the tool returns goes back into the model's context, so it can contain injected instructions; I wrap it as data, strip what I do not need, and never let it widen permissions. Fifth, rate limits, result-size caps and an audit log with user, tool, arguments and outcome. For actions that move money or change records, such as refunds, the agent only drafts the request and a human approves it before anything executes.

## Hinglish me samjho
- MCP server = ek naya API gateway. Jo security API ke liye lagti hai, wahi yahan lagegi.
- Pehle yeh pucho: kaun hai (identity), kya kar sakta hai (permission, har tool call pe), tool kitna chhota hai (read-only default).
- Tool ka output bhi model ke paas jaata hai, to woh bhi untrusted hai (prompt injection).
- Paisa ya record badalne wale kaam me human approval.

## Follow-up questions and how to answer

**Why not just give the agent one service account?**
Then every user gets the service account's power and the audit log cannot say who did what. Pass the user's identity and check their rights inside the tool.

**Where do you check permissions: in the prompt or in code?**
In code, inside the tool. A prompt rule is a request to the model; it is not enforcement.

**How do you stop prompt injection through tool output?**
You cannot fully stop it, so you limit the damage: output is marked as data, tools are low-privilege, and risky actions need approval, so an injected instruction has nothing dangerous to trigger.

**Local stdio server or remote server?**
A local stdio server runs as the user on their machine and inherits that trust boundary. A remote server needs real authentication, TLS and per-user authorisation.

## Common mistakes
- Saying "API key in an environment variable" and stopping there.
- Checking permissions once at login instead of per tool call.
- Exposing a generic "run any query" tool instead of narrow tools.
- Forgetting that tool output can carry injected instructions.

## From my projects (be honest about what was and was not done)
github-assistant-mcp: writes are off unless `GITHUB_ALLOW_WRITES` is set, repo names are validated (it rejects `..` segments), result sizes are capped, tool output is returned inside an untrusted-data envelope, and the server process only receives the environment variables it needs. It uses a single GitHub token over stdio, so there is no per-user identity or audit log. Say that, and name it as what a remote deployment would need. apply-agent (P4) only writes Gmail drafts, so a human sends.

## My own follow-ups
- Q: 
  A: 

---
[Next](02-runaway-agents.md)
