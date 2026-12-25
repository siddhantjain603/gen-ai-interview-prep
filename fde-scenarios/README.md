# FDE scenarios: enterprise and legacy-integration questions

Questions a forward-deployed or enterprise AI engineer gets when an agent has to work with real company systems: internal APIs, batch files from old systems, message queues, slow services and security reviews.

The six questions come from a "6 FDE interview questions" post by @saurabh.explains.ai. The answers here are my own, written in the same format as [`production-genai/`](../production-genai/README.md) and tied to my projects. Where I have not done something, the file says so.

| # | Question | Builds on |
|---|---|---|
| 1 | [You expose an internal API through an MCP server. How do you secure it?](01-secure-internal-api-via-mcp.md) | agents/06-mcp, production-genai/08 |
| 2 | [An agent keeps calling the same tool. How do you stop the bill from climbing?](02-runaway-agents.md) | agents/01, production-genai/03 |
| 3 | [A mainframe sends one fixed-width file each night. How can an AI assistant use it?](03-nightly-fixed-width-file.md) | rag, production-genai/01 |
| 4 | [The only way to reach a live system is IBM MQ. How would you turn it into an agent tool?](04-ibm-mq-as-agent-tool.md) | agents/02-tool-calling |
| 5 | [A SOAP service takes eight seconds and often fails at month-end. How should the agent respond?](05-slow-flaky-soap-service.md) | production-genai/05 |
| 6 | [The security chief asks: "What exactly does the model see, and where does that data go?"](06-what-does-the-model-see.md) | production-genai/11 |

Pattern across all six: limit what the agent can do, keep slow or risky work out of the conversation, never hide a failure, and say how fresh the data is.

Add your own with [`production-genai/_template.md`](../production-genai/_template.md).
