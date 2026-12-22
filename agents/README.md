# Agents

Tool-using LLM systems: loops, tools, memory, graphs, MCP and human approval.

| # | Topic | Ek line me |
|---|---|---|
| 1 | [ReAct: reason and act](01-react-pattern/README.md) | Agent sochta hai, tool chalata hai, result dekhta hai, phir agla kadam leta hai. Ye loop chalta rehta hai. |
| 2 | [Tool calling (function calling)](02-tool-calling/README.md) | Model sirf bolta hai 'ye tool ye arguments ke saath chalao'. Chalata app hai, model nahi. |
| 3 | [Planning and reflection](03-planning-reflection/README.md) | Planning: pehle kadam soch lo. Reflection: apna kaam jaanch ke galti sudharo. |
| 4 | [Agent memory](04-agent-memory/README.md) | Short-term: abhi ki baatcheet aur state. Long-term: baad ke liye store kiya hua (DB ya vector store). |
| 5 | [LangGraph and state machines](05-langgraph/README.md) | Agent ko graph ki tarah likho: nodes (kaam), edges (agla kadam), aur ek shared state. |
| 6 | [Model Context Protocol (MCP)](06-mcp/README.md) | MCP ek standard hai jisse AI apps tools aur data se jud sakte hain, har tool ke liye alag integration likhe bina. |
| 7 | [Multi-agent patterns](07-multi-agent/README.md) | Ek bade kaam ko kai specialist agents me baanto, aur ek supervisor unhe sambhale. |
| 8 | [Human-in-the-loop approval](08-human-in-the-loop/README.md) | Jo kaam wapas nahi hota (email bhejna, payment) usse pehle insaan ki manzoori lo. |
