---
teaching_ready: true
---
# 82-redis-memory

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Deps:** Redis running locally — `docker run -p 6379:6379 redis:alpine`

```bash
python examples/82-redis-memory/main.py
```

LangGraph with Redis-backed persistent memory: each session loads prior conversation turns from a Redis list, answers with full context, then appends the new exchange; `main.py` clears and re-seeds that list at the start of each run.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script seeds a chat history in Redis, then for three questions loads all earlier turns, lets a model answer with them, and saves the new exchange." src="workflow.svg">
</picture>

Compare with [94 Zep Memory Server](../94-zep-memory-server), which uses the same three steps with managed memory.

---

### Graph

```
load_history (fetch prior turns from Redis list)
  ↓
respond (LLM call with full history as context)
  ↓
save_history (append user + assistant turn to Redis)
  ↓
END
```
