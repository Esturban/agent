---
teaching_ready: true
---
# 32-speculative-rag

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/32-speculative-rag/main.py
```

Generates a draft answer first (without retrieval), extracts its factual claims, retrieves evidence per claim, and revises only the unsupported parts. Retrieval becomes a targeted fact-check layer rather than a mandatory first step.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model drafts an answer without searching, lists its facts, checks each one against stored texts, and rewrites the answer if any fact is not supported." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
draft              ← LLM answers from training knowledge (no retrieval)
  |
extract_claims     ← parse draft into numbered checkable facts
  |
retrieve_and_grade ← retrieve top-k docs per claim, label SUPPORTED / CONTRADICTED / UNRELATED
  |
  +-- any unsupported ──► revise  ← rewrite only flagged claims using evidence
  |
  +-- all supported ────► END
```

### How this differs from standard RAG

Standard RAG always retrieves before answering — even for questions the model knows perfectly well. Speculative RAG drafts first and then retrieves evidence for every claim; only the rewrite is skipped when all claims are supported.
