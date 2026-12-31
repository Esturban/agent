---
teaching_ready: true
---
# 63-token-budget-manager

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none -- research steps are inline in src/tools.py
**Colab:** not applicable -- requires local execution

```bash
python examples/63-token-budget-manager/main.py
```

Token Budget Manager: estimates token usage per research step using tiktoken (step prompt and reply only), checks a per-run budget (BUDGET_LIMIT=800) after each step, and short-circuits gracefully once it is reached — returning a partial answer with a warning instead of continuing. Shows a per-step token log (prompt + completion + total).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model researches up to four steps; the script adds up tokens after each and stops at 800 with partial notes, otherwise a model writes a summary." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
research_step  <- LLM researches one step, tiktoken counts prompt + completion tokens
  |
check_budget   <- compare tokens_used to BUDGET_LIMIT
  |
  +-- exceeded ----------------------------------------> END  (partial answer + warning)
  |
  +-- all steps done  --> synthesize -> END  (full summary)
  |
  +-- more steps  ------> research_step  (continue loop)
```
