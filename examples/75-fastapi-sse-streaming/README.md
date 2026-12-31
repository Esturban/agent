---
teaching_ready: true
---
# 75-fastapi-sse-streaming

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Deps:** `pip install fastapi uvicorn`

```bash
python examples/75-fastapi-sse-streaming/main.py
```

FastAPI server that wraps a single-node LangGraph agent and streams token-by-token output to HTTP clients via Server-Sent Events using `graph.astream_events()` piped through a `StreamingResponse`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A client posts a question to a web service, the model writes the answer, and the service sends it back piece by piece with an end marker." src="workflow.svg">
</picture>

---

### Graph

```
answer (async LLM call with streaming=True)
  ↓
END
```
