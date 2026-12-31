---
teaching_ready: true
---
# 23-crewai-notebook

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/23-crewai-notebook/crewai_workbook.ipynb)

Open `crewai_workbook.ipynb` in Colab or Jupyter. Deep-dive into CrewAI's role-based multi-agent model: `Agent`, `Task`, `Crew`, `Process.sequential`, `Process.hierarchical`, and custom `@tool` definitions, with explicit comparisons to the LangGraph supervisor pattern.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The notebook runs teams of model agents in a set order and under a manager, adds tools and fixed output shapes, then runs sample exercise answers." src="workflow.svg">
</picture>

[15 CrewAI Research Crew](../15-crewai-research-crew) builds a research pipeline with web search on these ideas.

---

### Pattern (notebook)

```
sequential crew → hierarchical crew → custom @tool → exercises → answer key
```
