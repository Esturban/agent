---
teaching_ready: true
---
# 11-hitl-approval

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/11-hitl-approval/hitl_workbook.ipynb)

Human-in-the-loop approval using LangGraph's `interrupt()` primitive. The script takes a hard-coded destructive action, pauses at an `__interrupt__` event, prompts the user for yes/no approval via CLI, then resumes from the saved checkpoint with `Command(resume=...)`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A fixed request to delete old records is paused until the person types yes or no, then recorded as executed or cancelled without deleting anything." src="workflow.svg">
</picture>

**Keys:** none for `main.py` (no model is called); the notebook asks for `OPENAI_API_KEY`

```bash
python examples/11-hitl-approval/main.py
```

---

### How interrupt differs from all prior examples

Every earlier example runs all the way to `END`. Here:
1. First `.stream()` stops at `__interrupt__` — the graph is suspended mid-run
2. User approves or denies via CLI
3. Second `.stream(Command(resume=...))` resumes from the checkpoint

---

### Graph

```
START
  ↓
draft_action    ← returns a hard-coded destructive action
  ↓
await_approval  ← interrupt() pauses here; user approves or denies via CLI
  ↓
  ├─ approved ──► result: "EXECUTED: {action}" → END
  └─ denied   ──► result: "CANCELLED: {action}" → END
```
