---
teaching_ready: true
---
# 107 - NeMo Guardrails

Wires NVIDIA NeMo Guardrails to an OpenAI LLM using the Colang DSL. Demonstrates an input rail that blocks jailbreak attempts and harmful requests before the application model sees them.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A written rule has a model screen each sample request; refused ones get a fixed reply and the rest go to a second model call." src="workflow.svg">
</picture>

Requires `nemoguardrails` (`pip install nemoguardrails`).

## Run

```bash
cp .env.example .env  # add OPENAI_API_KEY
pip install nemoguardrails
python main.py
```
