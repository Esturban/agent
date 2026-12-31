---
teaching_ready: true
---
# 34-openai-agents-sdk

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/34-openai-agents-sdk/main.py
```

Builds a triage agent that routes questions to specialist agents using OpenAI Agents SDK handoffs. A Researcher agent answers factual questions using a `@function_tool` function; a Writer agent turns writing requests into a polished paragraph. Demonstrates SDK-native tracing and the handoff primitive as an alternative to LangGraph edges.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A router model hands each question to a researcher that searches stored facts and answers, or to a writer that produces a paragraph." src="workflow.svg">
</picture>

---

### Graph

```
user question
     |
  Triage agent        ← decides routing, no direct answer
     |
     +── factual question ──► Researcher  ← keyword_search(@function_tool) → answer
     |
     +── explain/write ─────► Writer      ← rewrite into paragraph
```

### Agents SDK vs LangGraph

| Concern | OpenAI Agents SDK | LangGraph |
|---------|-------------------|-----------|
| Routing | `handoff(agent)` on the source agent | `add_conditional_edges` on StateGraph |
| Tool definition | `@function_tool` decorator on any function | `@tool` (LangChain) or node function |
| State | Conversation history (implicit) | Typed `TypedDict` state (explicit) |
| Tracing | Built-in, zero config | Requires LangSmith or custom |
| Execution | `Runner.run_sync()` | `graph.compile().invoke()` |
