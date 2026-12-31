---
teaching_ready: true
---
# 27-self-rag

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/27-self-rag/self_rag_workbook.ipynb)

Self-RAG (Asai et al. 2023): before retrieving, an LLM classifier decides *if* retrieval is even needed. If yes, each retrieved document is graded for relevance (Gate 2) and the final answer is checked for groundedness (Gate 3). Three yes/no checks in LangGraph nodes (only the first changes the route): `classify → retrieve → grade_docs → generate → check_support`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model decides whether to search, keeps only relevant texts, writes an answer, and checks that the texts support it when any were kept." src="workflow.svg">
</picture>

**Keys:** `OPENAI_API_KEY`

```bash
python examples/27-self-rag/main.py
```

---

### Graph

```
START
  │
classify          ← should_retrieve? (Gate 1)
  │
  ├─ True  → retrieve → grade_docs → generate → check_support → END
  │                      (Gate 2: filter irrelevant docs)         (Gate 3: isSupported?)
  │
  └─ False → generate → check_support → END
```
