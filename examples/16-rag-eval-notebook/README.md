---
teaching_ready: true
---
# 16-rag-eval-notebook

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/16-rag-eval-notebook/rag_eval_workbook.ipynb)

Open `rag_eval_workbook.ipynb` in Colab or Jupyter. Hands-on RAGAS evaluation workbook: score a RAG pipeline on Faithfulness, Answer Relevance, and Context Recall, with experiments that deliberately degrade the pipeline, followed by exercises.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The notebook answers test questions from a small set of notes, grades the answers, weakens the setup twice and compares the scores." src="workflow.svg">
</picture>

Uses the retrieval pipeline pattern from [12 Basic RAG Notebook](../12-basic-rag-notebook).

---

### Pattern (notebook)

```
build RAG pipeline → run test questions → score with RAGAS → degrade pipeline → compare metrics → exercises
```
