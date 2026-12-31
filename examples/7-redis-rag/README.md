---
teaching_ready: true
---
# 7-redis-rag

RAG backed by Redis vector store. A grader step scores the retrieved passages together for relevance. If they are judged irrelevant, the query is rewritten and the agent can search again. The answer itself is not checked.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model searches three stored blog posts for a fixed question, grades what it finds, rewrites the question when it does not fit, then answers." src="workflow.svg">
</picture>

**Keys:** `OPENAI_API_KEY`
**Services:** Redis — `docker run -p 6379:6379 -d redis` or a free [Redis Cloud](https://redis.io/try-free/) instance
**Colab:** ❌ requires a running Redis server

```bash
python examples/7-redis-rag/main.py
```

---

### Graph

```
START
  |
agent         <- LLM asks for a search, or answers ─► END
  |
retrieve      <- Redis vector store, top-k docs
  |
grade         <- LLM scores the passages together "yes" / "no"
  |
  +-- yes ──────────────────────────► generate → END
  |
  +-- no  → rewrite → agent  (loop)
```
