---
teaching_ready: true
---
# 143 — Context Compression

Scores each sentence in a document against the user query, keeps only the top 40%, and sends the compressed context to the LLM. Demonstrates relevance-based context reduction to cut token costs without sacrificing answer quality.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script splits 4 sample texts into sentences, a model scores each against a question, the top 40% are kept, a model answers with them, and the answer is printed." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires `OPENAI_API_KEY` in `.env`
