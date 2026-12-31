---
teaching_ready: true
---
# 25-adaptive-rag

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/25-adaptive-rag/main.py
```

Route each query to the source that suits it: private vectorstore or live web search.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The model picks private notes or a web search for each question and answers from it, while a general knowledge choice ends the run without an answer." src="workflow.svg">
</picture>

Follows on from [17 Corrective RAG](../17-corrective-rag), which checks passages after fetching them.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/25-adaptive-rag/adaptive_rag_workbook.ipynb)

---

### Graph

```
START
  ↓
classify (LLM routes query)
  ↓
  ├─ "simple"      ──► run stops, no answer step
  ├─ "vectorstore" ──► vectorstore_answer ──► END
  └─ "web"         ──► web_answer         ──► END
```
