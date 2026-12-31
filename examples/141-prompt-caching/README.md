---
teaching_ready: true
---
# 141 — Prompt Caching

Benchmarks Claude's prompt caching by sending 4 questions with the same system prompt twice — once without cache, once with `cache_control` ephemeral blocks. Prints token savings and latency delta.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script asks Claude 4 questions one by one without caching, then again asking for caching, and prints token counts, reply times and the worked-out saving." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires `ANTHROPIC_API_KEY` in `.env`
