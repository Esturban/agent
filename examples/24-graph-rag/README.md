---
teaching_ready: true
---
# 24-graph-rag

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/24-graph-rag/graph_rag_workbook.ipynb)

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none — knowledge base is hardcoded inline
**Colab:** not applicable — requires local package installation (networkx)

```bash
python examples/24-graph-rag/main.py
```

Implements **Graph RAG** in LangGraph: an LLM extracts `(subject, predicate, object)` triples from each document into a NetworkX directed graph, then answers queries by traversing entity neighbours rather than similarity-ranking documents. The key insight is that multi-hop questions — "who founded the company that makes LangGraph?" — require connecting facts *across* documents. Vector search finds documents similar to the query; this example collects the direct links of each entity named in the question, which can come from different documents. Inspired by Microsoft's GraphRAG (Edge et al., 2024).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The model turns sample sentences into linked facts, then answers each question using only the direct links of the names it mentions." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
find_entities    <- LLM extracts named entities from the question,
  |                 matches them to known graph nodes
retrieve_subgraph <- collect in/out edges for matched entities (subgraph)
  |
generate         <- LLM answers from the relational facts, not documents
  |
END
```

### Why this outperforms vector RAG on relational questions

```
Question: "Who founded the company that makes LangGraph?"

Vector RAG:  retrieves docs about LangGraph → finds "LangGraph is built on LangChain"
             → misses the connection to Harrison Chase (different document)

Graph RAG:   direct links of LangGraph only; one of them may name Harrison Chase
             → answers from those direct links
```
