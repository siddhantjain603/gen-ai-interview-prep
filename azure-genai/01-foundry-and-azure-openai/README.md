# Microsoft Foundry and Azure OpenAI

> **Ek line me:** Azure AI Foundry ka naam ab Microsoft Foundry hai. Azure OpenAI uska model access ka hissa hai.

## Definition
Microsoft Foundry (formerly Azure AI Studio and Azure AI Foundry) is Microsoft's platform for building AI agents, models and apps. It offers a model catalog (OpenAI, Anthropic, Meta and others), the Foundry Agent Service, tools and knowledge, observability (tracing and evaluation), and governance (Microsoft Entra identity, role-based access control, content filters, network isolation, Azure Policy). An existing Azure OpenAI resource can be upgraded to a Foundry resource while keeping its endpoint, keys and state.

## Hinglish me samjho
- Naam badalte rehte hain: Azure AI Studio -> Azure AI Foundry -> Microsoft Foundry. Interview me 'Foundry (pehle Azure AI Foundry)' bol do.
- Azure OpenAI = OpenAI ke models Azure ki security aur compliance ke saath. Foundry = poora platform (models, agents, eval, governance).
- Naya resource model: ek Foundry resource aur uske andar projects.

## Examples

**Example 1: Naam ka sawal**
Interviewer 'Azure OpenAI' bole aur tum 'Foundry' bolo to dikkat nahi. Ek line me jod do: 'Azure OpenAI models Foundry ke through milte hain.'

**Example 2: Kyun Azure OpenAI**
Company ko data Azure tenant ke andar rakhna hai, private network chahiye aur Entra ID se access control chahiye. Public API ke bajay Azure OpenAI chunte hain.

## Why it matters
It is the base vocabulary for any Azure GenAI interview.

## Interview questions

**Why would an enterprise choose Azure OpenAI over the public OpenAI API?**
Enterprise controls: Entra ID authentication, private networking, regional or data zone processing, compliance certifications, content filtering and billing inside the same Azure tenant.

**What is the Foundry Agent Service?**
A managed service to build and run agents (prompt agents and hosted agents that run your code) with tools, memory and tracing. Many teams still use frameworks such as LangGraph for custom control.

## Connection to my projects
My Enterprise RAG project is a 9-stage LangGraph pipeline on Azure.

## Sources
- [Microsoft Learn: What is Microsoft Foundry](https://learn.microsoft.com/azure/foundry/what-is-foundry) (opened and confirmed)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-deployment-types)
