---
teaching_ready: true
---
# 96 · Extended Thinking

Calls `claude-3-7-sonnet-20250219` with `thinking={'type':'enabled','budget_tokens':8000}` to give the model a private chain-of-thought scratchpad. The response contains two `ContentBlock`s: a `ThinkingBlock` (kept out of the answer; the script prints a short preview) and a `TextBlock` (the final answer). Runs three puzzles — modular math, a wordplay trap, and a Cognitive Reflection Test item — with and without thinking to show where the scratchpad changes the answer. Framework-agnostic: uses the `anthropic` SDK directly, not LangGraph.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of 3 sample puzzles the model answers once plainly and once with extended thinking, and the script prints both answers and a thinking preview." src="workflow.svg">
</picture>

```bash
pip install anthropic
cd examples/96-extended-thinking
python main.py
```

Requires: `ANTHROPIC_API_KEY` in `.env` (console.anthropic.com).
