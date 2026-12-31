---
teaching_ready: true
---
# 80-multi-agent-supervisor

## Prerequisites
**Keys:** `OPENAI_API_KEY`

```bash
python examples/80-multi-agent-supervisor/main.py
```

A supervisor node classifies each question into math, history, or science and routes it to the matching specialist agent, demonstrating conditional routing in a multi-agent LangGraph.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model names each question as math, history or science, the matching specialist answers it, and the subject and answer are printed." src="workflow.svg">
</picture>

---

### Graph

```
supervisor (classifies question → math | history | science)
  ↓
math_agent | history_agent | science_agent (specialist answer)
  ↓
END
```
