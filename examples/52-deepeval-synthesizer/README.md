---
teaching_ready: true
---
# 52-deepeval-synthesizer

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
pip install deepeval
python examples/52-deepeval-synthesizer/main.py
```

DeepEval Synthesizer. `main.py` answers two hand-written test questions with a small retrieval pipeline. The notebook auto-generates golden test data from the documents (default evolution settings), runs `evaluate()`, saves the dataset, re-runs with less retrieval, and compares score deltas to detect regressions.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of two test questions the script finds the three closest documents, a model answers from them only, and the answer is printed." src="workflow.svg">
</picture>

Its notebook uses metrics covered in [47 DeepEval RAG Metrics](../47-deepeval-rag-metrics).

---

### Graph

```
START
  |
retrieve   ← Chroma similarity_search, k=3 (or k=1 for degraded run)
  |
generate   ← ChatOpenAI with retrieved context
  |
END        (notebook only: Synthesizer generates goldens → evaluate() → compare delta)
```

### Evolution strategies

| Strategy | What it generates | Tests |
|----------|------------------|-------|
| SIMPLE | Direct factual questions | Basic recall |
| REASONING | Multi-step logical questions | Inference |
| MULTI_HOP | Questions spanning multiple docs | Cross-doc linking |
| COMPARATIVE | "Compare X and Y" questions | Synthesis |

### The regression eval loop

```
generate goldens → evaluate (k=3) → degrade pipeline (k=1) → re-evaluate → compare delta
```
