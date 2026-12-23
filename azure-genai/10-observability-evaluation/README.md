# Observability and evaluation on Azure

> **Ek line me:** Azure me tracing, logs aur eval: Application Insights, OpenTelemetry aur Foundry ke built-in tools.

## Definition
Application telemetry goes to Azure Monitor and Application Insights, commonly through OpenTelemetry traces and logs. Foundry adds tracing, evaluation and monitoring for AI apps, including built-in evaluators and dashboards (some in preview). Content filter results appear as annotations on responses and can be logged. Useful signals: latency percentiles, token usage, 429 and filter rates, and sampled quality scores.

## Hinglish me samjho
- Traces: har request ka poora rasta (retrieval, model call, tools) ek trace me.
- Tokens, 429 aur content filter ke counts alag se dekho.
- Quality ke liye sampled requests pe evaluator chalao, sirf uptime kaafi nahi.

## Examples

**Example 1: Ek trace**
Request -> retrieval 120 ms -> rerank 70 ms -> model 2.1 s -> check 400 ms. Slow request me dekho kaunsa stage slow tha.

**Example 2: Alert**
429 rate 5% se upar jaye ya content-filter blocks achanak badh jaye to alert. Dono kuch badalne ka sanket hain.

## Why it matters
Production monitoring was covered in the production-genai folder; this is the Azure toolset for it.

## Interview questions

**What would you log from a response?**
Request id, deployment and model, token counts, latency, finish reason, filter annotations and prompt version. Redact PII.

**How do you evaluate quality in production?**
Sample real traffic, score with evaluators or a judge, add user feedback and compare against the baseline from the offline set.

## Connection to my projects
See production-genai/02-monitoring-llm-app.md.

## Sources
No single source. This is standard background knowledge or the pattern used in my own projects.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../09-api-management-gateway)
