---
teaching_ready: true
---
# 93 · LlamaGuard Guardrails

Adds a safety classifier node before the agent that classifies every input against the LlamaGuard S1-S6 hazard taxonomy. Unsafe inputs are refused before reaching the reasoning model. Uses an OpenAI classifier prompt (swap in Groq `llama-guard-3-8b` for production). Reference: Inan et al. 2023 (arxiv.org/abs/2312.06674).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model first labels each sample question safe or unsafe; safe ones are answered by the model, all others get a fixed refusal, and the script prints both." src="workflow.svg">
</picture>

```bash
cd examples/93-llama-guard-guardrails
python main.py
```

Requires: `OPENAI_API_KEY` in `.env`.
