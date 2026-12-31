---
teaching_ready: true
---
# 1-basic-local-rag

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none — documents are fetched from the web at runtime

```bash
python examples/1-basic-local-rag/main.py
```

Minimal RAG: fetch web documents at runtime, split and embed into a local ChromaDB, answer one fixed question via a LangGraph loop of two nodes (model and search tool).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A fixed Python question goes to a model that may search three tutorial web sites, as often as it asks, before the answer is printed." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/1-basic-local-rag/basic_local_rag_workbook.ipynb)

---

### Graph

```
START
  ↓
agent   ← LLM answers, or asks for a search
  ↓ (search asked)          ↘ (no search) → END
tools   ← first call fetches, splits and embeds web docs into ChromaDB; top-k lookup
  ↓
agent   ← back to the LLM
```
