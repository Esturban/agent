---
teaching_ready: true
---
# 139 — Document Vision Agent

Contains a pipeline that renders each page of a PDF to PNG, sends it to a vision LLM and extracts structured JSON data. Shows how to combine `pypdfium2` page rendering with vision models for document intelligence.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script downloads a sample PDF and counts its pages, and the run stops there, before a vision model reads any page." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires `OPENAI_API_KEY` in `.env`
