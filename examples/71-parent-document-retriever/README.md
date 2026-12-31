---
teaching_ready: true
---
# 71-parent-document-retriever

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none -- 3 long AI/ML paragraphs are inline in src/tools.py
**Colab:** not applicable -- requires local execution

```bash
python examples/71-parent-document-retriever/main.py
```

Parent Document Retriever: solves the precision vs context tradeoff in RAG. Small child chunks (100 chars) are indexed for precise similarity search. When a child is retrieved, its parent chunk (up to 600 chars) is returned for generation. Output shows child count vs parent doc size — proving small-to-large retrieval gives richer context without sacrificing precision.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script searches small text pieces, hands the larger parts they came from to the model to answer, and prints the sizes of both." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
retrieve_parent  <- child similarity_search finds small chunks,
                    ParentDocumentRetriever maps them to parent chunks
  |
generate         <- ChatOpenAI answers using parent doc context
  |
END
```
