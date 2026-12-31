---
teaching_ready: true
---
# 78-prompt-ab-testing

## Prerequisites
**Keys:** `OPENAI_API_KEY`

```bash
python examples/78-prompt-ab-testing/main.py
```

A/B tests two prompt variants (concise vs. detailed) across 5 questions, scores each response by word count, and declares a winner with a comparison table.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Five questions are each answered with a short prompt and a detailed prompt, both answers are scored by length, and the prompt with the higher average wins." src="workflow.svg">
</picture>

---

### Graph

```
run_variant_a (concise prompt → LLM → score)
  ↓
run_variant_b (detailed prompt → LLM → score)
  ↓
END
```
