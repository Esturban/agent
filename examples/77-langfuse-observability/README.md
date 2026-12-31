---
teaching_ready: true
---
# 77-langfuse-observability

## Prerequisites
**Keys:** `OPENAI_API_KEY`

```bash
python examples/77-langfuse-observability/main.py
```

Demonstrates callback-based observability by attaching a `SimpleTraceHandler` (mirroring the Langfuse callback interface) to a 2-node LangGraph, capturing LLM start/end events with trace IDs for each run.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of three questions a script tags the run with a trace number, logs the model call as it starts and ends, then prints the answer and the log." src="workflow.svg">
</picture>

---

### Graph

```
ask_question (LLM call with trace handler)
  ↓
format_answer (prepends trace ID to response)
  ↓
END
```
