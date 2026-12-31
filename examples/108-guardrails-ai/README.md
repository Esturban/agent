---
teaching_ready: true
---
# 108 - Guardrails AI

Wraps a raw OpenAI call with a `Guard` built from a Pydantic output model that declares: max-200-char summary, exactly 3 bullet points, no URLs. When the Guard's check does not pass, the Guard automatically reasks with a correction instruction — no LangChain or LangGraph required.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model reply is checked against a set layout and requested again at most 2 times, then printed as passed or not." src="workflow.svg">
</picture>

Requires `pip install guardrails-ai`.

## Run

```bash
cp .env.example .env  # add OPENAI_API_KEY
pip install guardrails-ai
python main.py
```
