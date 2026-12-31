---
teaching_ready: true
---
# 74-ragas-evaluation

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Deps:** `pip install ragas datasets`

```bash
python examples/74-ragas-evaluation/main.py
```

Runs RAGAS `evaluate()` on a 5-row QA dataset, scoring a minimal ChromaDB RAG pipeline on `faithfulness` and `answer_relevancy`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script answers 5 questions from the closest stored text, then Ragas scores each answer using pre-written context, after which the run stops." src="workflow.svg">
</picture>

---

### Graph

```
build_rag_chain (ChromaDB + OpenAI retriever)
  ↓
run_evaluation (RAGAS faithfulness + answer_relevancy)
  ↓
END (scores computed; run stops before the table)
```
