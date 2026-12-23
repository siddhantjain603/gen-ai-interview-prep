# Model Context Protocol (MCP)

> **Ek line me:** MCP ek standard hai jisse AI apps tools aur data se jud sakte hain, har tool ke liye alag integration likhe bina.

## Definition
MCP is an open protocol for connecting LLM applications (hosts and clients) to servers that expose tools, resources and prompts, over JSON-RPC (for example via stdio or HTTP). A server written once can be used by any MCP-capable client.

## Hinglish me samjho
- USB-C jaisa: ek standard port, kai devices.
- Server tools expose karta hai (jaise GitHub search). Client (tumhara app) unhe model ko dikhata hai.
- Security ka dhyan: kisi bhi tool ko poori access mat do.

## Examples

**Example 1: GitHub server**
GitHub MCP server 'search issues' aur 'create PR' jaise tools deta hai. Agent unhe bina custom code ke use karta hai.

**Example 2: Ek baar likho**
Apna internal database ka MCP server likha. Ab Claude Desktop aur tumhara agent dono usse use kar sakte hain.

## Why it matters
MCP appears in many current agent job descriptions.

## Interview questions

**MCP vs plain function calling?**
Function calling is the model's way to request a call inside one app. MCP standardises how tools are discovered and served across apps and vendors.

**What are the security concerns?**
Untrusted servers and tool descriptions can carry prompt injection, tools may have too much privilege, and tokens can leak. Use allowlists, least privilege and approval for risky tools.

## Connection to my projects
I have a GitHub Assistant MCP project (a LangChain ReAct agent that uses MCP).

## Sources
- [Model Context Protocol](https://modelcontextprotocol.io) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-langgraph) | [Next](../07-multi-agent)
