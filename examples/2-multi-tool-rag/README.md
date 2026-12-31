---
teaching_ready: true
---
# 2-multi-tool-rag

## Prerequisites
**Keys:** `OPENAI_API_KEY`, `QDRANT_URL`, `QDRANT_KEY`, `BRAVE_API_KEY`
**Files:** none

```bash
python examples/2-multi-tool-rag/main.py
```

RAG backed by a cloud-hosted Qdrant vector store with a Brave web-search tool the model can choose. Demonstrates using a persistent, cloud-hosted vector DB instead of an in-memory one, and wiring multiple tools into a single ReAct agent.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Two sets of manuals are stored in a cloud search index, then a model answers a fixed question, searching them or the web whenever it asks to." src="workflow.svg">
</picture>

---

### Graph

```
START
  ↓
agent   ← ReAct loop: reason → call tool → observe
  ↓ (tool asked)                ↘ (no tool) → END
tools
  ├─ retriever_hugging_face_documentation  ← Qdrant cloud retrieval
  ├─ retriever_transformer                 ← Qdrant cloud retrieval
  ├─ web_search_tool                       ← Brave API
  ↓
agent   ← back to the model
```
