---
teaching_ready: true
---
# 135 — DeerFlow Research Skill

Upload course notes into a DeerFlow thread, activate a custom `@course-research` skill, and watch subagents produce a structured report artifact.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script uploads three note files to an agent service, asks a custom skill for a research report with helpers on, and prints the text and events as they arrive." src="workflow.svg">
</picture>

Builds on the runtime setup of [134 DeerFlow Embedded Client](../134-deerflow-embedded-client).

## How to run

```bash
# 1. Start DeerFlow with skills enabled — see runtime/README.md
# 2. Copy runtime/skills/ into your deer-flow checkout root
DEERFLOW_BASE_URL=http://localhost:8000 python main.py
```

## What it demonstrates

- `runtime/skills/custom/course-research/SKILL.md`: DeerFlow prompt module — trigger, section instructions, subagent delegation
- `ResearchRun`: uploads source files, streams a skill-activated run with `plan_mode=True` + `subagent_enabled=True`
- Skill vs subagent split: skill owns report structure; subagents draft individual sections
- Contrast with 134: 134 drives DeerFlow as a generic chat API; 135 uses it as a configured skill runtime
