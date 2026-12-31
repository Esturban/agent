---
teaching_ready: true
---
# 51-deepeval-conversational

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
pip install deepeval
python examples/51-deepeval-conversational/main.py
```

DeepEval conversational metrics. `main.py` runs one scripted conversation twice, stateful (with history) and stateless (no memory), and prints the replies. The notebook scores them with KnowledgeRetention and ConversationCompleteness.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A chatbot answers five scripted messages while remembering the chat, then again with no memory, and both chats are printed to compare." src="workflow.svg">
</picture>

Builds on [48 DeepEval Hallucination and Bias](../48-deepeval-hallucination-bias).

---

### Graph

```
stateful:   turn 1 → turn 2 → turn 3   (full message history passed each turn)
stateless:  turn 1   turn 2   turn 3   (each turn sees only system prompt)

Notebook: both → ConversationalTestCase → metric.measure()
```

### Conversational metrics

| Metric | Measures | Fails when |
|--------|----------|-----------|
| KnowledgeRetention | Bot remembers facts from earlier turns | Bot forgets name/info after turn 3 |
| ConversationCompleteness | All user intents are addressed | Bot ignores part of multi-intent question |
| ConversationRelevancy | Replies stay on topic throughout | Bot goes off-topic mid-conversation |

### Key: ConversationalTestCase vs LLMTestCase

- `LLMTestCase` — single turn: one input → one output
- `ConversationalTestCase` — full conversation: list of `Turn` objects evaluated together
