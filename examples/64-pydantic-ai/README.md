---
teaching_ready: true
---
# 64-pydantic-ai

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none
**Colab:** not applicable -- requires local execution

```bash
pip install pydantic-ai
python examples/64-pydantic-ai/main.py
```

Pydantic AI: builds a typed research agent using `pydantic_ai.Agent` with `result_type=ResearchResult` — the LLM is forced to return a validated Pydantic model (summary, key_facts, confidence) without any manual `with_structured_output` wiring. Contrast to 13-structured-output (LangChain approach) — Pydantic AI eliminates the boilerplate.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each sample topic the model returns a summary, key facts and a confidence score in a set form, and the script prints them." src="workflow.svg">
</picture>

Contrast with [13 Structured Output](../13-structured-output), which shapes answers with LangChain.

---

### Graph

```
pydantic_ai.Agent("openai:gpt-5.4-nano", result_type=ResearchResult)
  |
agent.run_sync(query)  -> result.data is a validated ResearchResult instance
  |
print summary, key_facts, confidence
```
