---
teaching_ready: true
---
# 94 · Zep Memory Server

Integrates Zep Cloud for production agent memory. Seeds a past conversation, then runs follow-up queries — Zep auto-summarizes history and injects a compressed `context` string into the system prompt. Contrasts with DIY Redis (example 82): same three-node graph structure, managed compaction instead of manual. Requires: `pip install zep-cloud`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script loads a sample past chat into Zep, then for 3 follow-up questions fetches the memory, has the model answer, saves the turn and prints the answer." src="workflow.svg">
</picture>

Keeps the same three-step graph as [82 Redis Memory](../82-redis-memory), with Zep as the store.

```bash
pip install zep-cloud
cd examples/94-zep-memory-server
python main.py
```

Requires: `OPENAI_API_KEY` and `ZEP_API_KEY` in `.env` (free tier at getzep.com).
