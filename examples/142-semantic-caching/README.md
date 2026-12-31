---
teaching_ready: true
---
# 142 — Semantic Caching

Embeds each query, checks cosine similarity against cached responses, and returns a cached answer when similarity exceeds the threshold (default 0.92; `main.py` runs at 0.70). Near-duplicate queries hit the cache without calling the LLM.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of 7 questions, the script reuses a stored answer if the meaning is close enough, else a model writes and stores one, then answers and hit counts are printed." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires `OPENAI_API_KEY` in `.env`
