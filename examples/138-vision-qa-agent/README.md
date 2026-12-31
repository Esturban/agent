---
teaching_ready: true
---
# 138 — Vision Q&A Agent

Sends an image (URL or local path) plus a text question to a vision LLM and returns the answer. Demonstrates multimodal input via base64 encoding and the OpenAI vision API.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of 3 questions, a script downloads a sample picture, a model answers the question about it, and the answer is printed." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires `OPENAI_API_KEY` in `.env`
