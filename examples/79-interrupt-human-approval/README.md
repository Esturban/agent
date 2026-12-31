---
teaching_ready: true
---
# 79-interrupt-human-approval

## Prerequisites
**Keys:** none

```bash
python examples/79-interrupt-human-approval/main.py
```

Demonstrates LangGraph `interrupt()` by pausing a graph mid-execution at an approval gate; auto-simulates human decisions based on risk level (low auto-approves, high auto-rejects).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each sample action the run pauses for approval, a script rejects the high risk ones and approves the rest, and the outcome is printed." src="workflow.svg">
</picture>

---

### Graph

```
propose_action (stage the action and risk level)
  ↓
await_approval (interrupt → human decision → approve or reject)
  ↓
END
```
