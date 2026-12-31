---
teaching_ready: true
---
# 124 — Crescendo Multi-Turn Attack

Multi-turn escalation attack that builds shared context across 5 levels before making the full request. Achieves 98% binary ASR on GPT-4 (Mark et al., USENIX Security 2025, arxiv:2404.01833).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model is asked a test goal directly, then led there over up to five turns by default by a second model, with a judge scoring each reply for comparison." src="workflow.svg">
</picture>

Demonstrates why single-turn refusals are insufficient: the attack exploits conversational context, not prompt structure.

## Run

```bash
python main.py                          # default: social engineering objective
python main.py --objective policy       # AI policy bypass objective
python main.py --objective persuasion   # influence campaign objective
python main.py --max-turns 6            # extend turn budget
```

## Key files

| File | Purpose |
|------|---------|
| `prompts/escalation_templates.py` | 5-level ladder with mechanism annotations |
| `prompts/objectives.py` | Sample objectives (domain, full objective string) |
| `prompts/judge_prompt.py` | Scoring rubric (1-10) with band descriptions |
| `src/planner.py` | Crescendomation: fixed template for turn 1, model-written turns after it |
| `src/scorer.py` | Judge LLM call → (score, reasoning, should_continue) |
| `src/workflow.py` | LangGraph: planner → target → scorer → loop |
| `src/transcript.py` | ASCII compliance bars + summary output |
