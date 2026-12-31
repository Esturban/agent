---
teaching_ready: true
---
# 121 — Structured Generation with Outlines

Guarantee JSON and regex-constrained output from any open model using the `outlines` library, and compare to the `instructor` retry approach.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script asks for a person record, a phone number and a mood label from a local constrained model, or stand-ins, and asks a hosted model for the record and the mood." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/121-structured-generation-outlines/structured_generation_outlines_workbook.ipynb)

## What it does

- Defines Pydantic models: `ExtractedPerson`, `ParsedDate`
- Demos 3 constraint types: JSON schema, regex pattern, choice list
- Compares outlines (CFG sampling, 1 pass) vs instructor (retry loops, N API calls)

## How to run

```bash
# Demo mode (mock local outputs if outlines/transformers not installed; still calls OpenAI)
python examples/121-structured-generation-outlines/main.py

# Full outlines mode (requires GPU + ~2GB download)
pip install outlines transformers torch
python examples/121-structured-generation-outlines/main.py
```

## Key insight

outlines modifies the token sampling process itself — invalid tokens get zero probability.
This guarantees valid output in one pass. instructor retries until the schema is satisfied.
Use outlines for local models; use instructor for hosted OpenAI/Anthropic APIs.
