---
teaching_ready: true
---
# 19-multi-agent-notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/19-multi-agent-notebook/multi_agent_workbook.ipynb)

Supervisor/Worker multi-agent pattern in LangGraph. A supervisor calls an LLM with `with_structured_output` but routes by fixed rules to specialist workers (researcher + writer), coordinating via shared `add_messages` state until the task is complete. Covers `add_messages` reducer, `create_react_agent` workers, `add_conditional_edges`, and streaming multi-agent execution.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A supervisor sends a task to a researcher and then a writer in a fixed order, and the notebook prints the written answer." src="workflow.svg">
</picture>

Has the same pattern as [6 Multi Agent Graph](../6-multi-agent-graph).

**Keys:** `OPENAI_API_KEY`

```bash
# local notebook (recommended)
jupyter notebook examples/19-multi-agent-notebook/multi_agent_workbook.ipynb
```

---

### Graph

```
START
  |
supervisor  <-----------+
  |                     |
  +-- next=researcher --+--> researcher_agent --> supervisor
  |                     |
  +-- next=writer    ---+--> writer_agent    --> supervisor
  |
  +-- next=FINISH --------> END
```
