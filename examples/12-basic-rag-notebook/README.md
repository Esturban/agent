---
teaching_ready: true
---
# 12-basic-rag-notebook

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/12-basic-rag-notebook/rag_workbook.ipynb)

Open `rag_workbook.ipynb` in Colab or Jupyter. Step-by-step workbook covering chunking, embedding, in-memory and on-disk ChromaDB, and question answering with a LangChain expression (LCEL) retrieval chain.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A notebook shows how text is cut up and searched by meaning, then a model answers questions about made-up company notes using only what was found." src="workflow.svg">
</picture>

Feeds [22 Hybrid Search RAG](../22-hybrid-search-rag), which says to run this example first.

---

### Pattern (notebook)

```
install deps → set API key → split documents → embed + store in Chroma → LCEL retrieval chain → demo queries
```
