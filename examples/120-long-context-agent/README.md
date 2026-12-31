---
teaching_ready: true
---
# 120 — Long-Context Agent

Compare full-document reasoning vs. chunked RAG on a synthetic report of about 1,000 words across 5 questions.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Five questions about a sample report are answered once with the whole report and once from retrieved pieces, then scored by matching words and compared." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/120-long-context-agent/long_context_agent_workbook.ipynb)

## What it does

- Loads a synthetic AI systems report of about 1,000 words
- Answers 5 questions using: (1) full document in context, (2) keyword-overlap chunked RAG
- Scores both approaches by word match and compares scores and latency

## How to run

```bash
python examples/120-long-context-agent/main.py
```

## Key insight

Full-context: higher faithfulness (especially for multi-hop), higher latency and cost.
Chunked RAG: faster and cheaper, but 20-25% accuracy gap on multi-hop questions.
