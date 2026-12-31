---
teaching_ready: true
---
# 41-pdf-extraction-agent

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
pip install pdfplumber requests
python examples/41-pdf-extraction-agent/main.py
```

Runs a download step, then uses `with_structured_output(PaperSchema)` to extract typed fields from the text that step returns — with automatic retry on validation failure.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script runs its download step, a model fills four fields from the text returned, at most 3 tries, and the result is printed." src="workflow.svg">
</picture>

---

### Graph

```
START → download → extract ◄──┐
                    |          │ (retry if failed, 3 attempts in all)
                 success? ─────┘
                    |
                   END
```

### Key Concepts

| Concept | Description |
|---------|-------------|
| `pdfplumber` | Extract raw text from PDF bytes |
| `with_structured_output(PaperSchema)` | Force LLM to return validated Pydantic model |
| Retry loop | `add_conditional_edges` routes back on failure |
| `retries` counter | State field prevents infinite retry loop |
