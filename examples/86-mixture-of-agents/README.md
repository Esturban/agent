---
teaching_ready: true
---
# 86-mixture-of-agents

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Deps:** none (pure LangGraph)

```bash
python examples/86-mixture-of-agents/main.py
```

Mixture of Agents (Wang et al. 2024) — fan out a question to 3 parallel proposers via `Send()`, each answering from a different persona. An aggregator LLM synthesises all proposals into one final answer. `Annotated[list[str], operator.add]` lets parallel branches merge results without overwriting.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Each question is answered at once by a practitioner, a researcher and a teacher persona, and a model then combines the three replies into one." src="workflow.svg">
</picture>

[89 Self Consistency](../89-self-consistency) uses the same parallel fan-out.

---

### Flow

```
START → dispatch() → Send("proposer", {persona=pragmatist})
                   → Send("proposer", {persona=theorist})
                   → Send("proposer", {persona=educator})
  All proposers run in parallel
  ↓ aggregate() → final_answer → END
```

### Key concepts
- `Send("node", state)` — fan-out: spawn parallel copies of a node
- `Annotated[list[str], operator.add]` — reducer that appends instead of overwrites
- `add_conditional_edges(START, dispatch, ["proposer"])` — dynamic routing from START
- Temperature 0.7 on proposers, 0 on aggregator — diversity then determinism
