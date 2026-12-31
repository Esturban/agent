---
teaching_ready: true
---
# 73-langsmith-tracing

## Prerequisites
**Keys:** `OPENAI_API_KEY`, `LANGCHAIN_API_KEY`, `LANGCHAIN_TRACING_V2=true`

```bash
python examples/73-langsmith-tracing/main.py
```

Decorates a LangGraph node with `@traceable` and enables LangSmith tracing so every agent run is visible in the LangSmith UI with inputs, outputs, latency, and token counts.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The model answers 3 sample questions and, when tracing is switched on, each run is recorded in LangSmith for later review." src="workflow.svg">
</picture>

---

### Graph

```
answer (traceable LLM call)
  ↓
END
```
