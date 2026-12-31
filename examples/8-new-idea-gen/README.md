---
teaching_ready: true
---
# 8-new-idea-gen

## Prerequisites
**Keys:** `OPENAI_API_KEY`, `BRAVE_API_KEY`
**Files:** none — fetches the free-for-dev list from GitHub at runtime

```bash
python examples/8-new-idea-gen/main.py
```

Two-stage pipeline: parse the [free-for-dev](https://github.com/ripienaar/free-for-dev) list from GitHub at runtime, then generate structured ideas (each given the same fixed confidence score) for agentic tools built on free APIs.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A public list of free developer tools is downloaded and read, then a model proposes product ideas that combine them, saved to a file." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/8-new-idea-gen/new_idea_gen_workbook.ipynb)

---

### Graph

```
START
  ↓
parser          ← fetches free-for-dev markdown, extracts tool names/categories
  ↓
idea_generator  ← LLM proposes tool combinations; the script adds a fixed confidence score
  ↓
END             → data/ideas/free_dev_ideas_<timestamp>.json
```
