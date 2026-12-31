---
teaching_ready: true
---
# 5-react-agent-lg

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** `data/product/EcoSprint_Specification_Document.pdf`

```bash
python examples/5-react-agent-lg/main.py
```

LangGraph agent with a two-node critique loop: a **Summarizer** drafts a PDF summary, a **Reviewer** grades it and suggests improvements, and the loop continues until the chat holds more than 4 messages (two reviews on the first request, none on later ones).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model summarises the first page of a product PDF and reviews its own drafts twice at most, then two scripted change requests are answered." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/5-react-agent-lg/react_agent_lg_workbook.ipynb)

---

### Graph

```
START
  ↓
generate_summary   ← Summarizer drafts a PDF summary
  ↓
  (the check runs after each summary)
  ├─ more than 4 messages ──────────► END
  └─ otherwise ─────────────────────► review_summary   ← Reviewer grades and suggests improvements
                                        ↓
                                      generate_summary  (loop)
```
