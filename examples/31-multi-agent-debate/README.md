---
teaching_ready: true
---
# 31-multi-agent-debate

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/31-multi-agent-debate/main.py
```

Two LLM agents argue opposing sides of a topic — Solver A argues for specialization, Solver B for generalization — each critiquing the other and revising with its own critique, for `MAX_ROUNDS` critique rounds, before a judge LLM selects the stronger position.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Two model debaters argue for specialising and for generalising, critique each other in two rounds with one revision between, and a model judge picks a winner." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
solve_a   ← opens with SPECIALIZATION argument (or refines using A's own critique of B)
  |
solve_b   ← opens with GENERALIZATION argument (or refines using B's own critique of A)
  |
debate    ← each agent critiques the other's position; round++
  |
  +-- round < MAX_ROUNDS ──► solve_a  (critique-and-revise loop)
  |
  +-- round >= MAX_ROUNDS ─► judge
  |
judge     ← reads both final positions, explains reasoning, emits WINNER
  |
END
```

Based on Du et al. 2023 — *Improving Factuality and Reasoning in Language Models through Multiagent Debate*.
