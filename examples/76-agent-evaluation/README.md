---
teaching_ready: true
---
# 76-agent-evaluation

## Prerequisites
**Keys:** `OPENAI_API_KEY`

```bash
python examples/76-agent-evaluation/main.py
```

Evaluates an agent against a golden QA dataset using exact-match and cosine-similarity scoring, printing a pass/fail result and score for each question.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Each of five test questions is answered by a model, checked against the known answer by text and by meaning, scored, and summed up in a pass rate." src="workflow.svg">
</picture>

---

### Graph

```
evaluate_one (run_agent + evaluate_answer)
  ↓
END
```
