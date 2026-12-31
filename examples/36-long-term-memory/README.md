---
teaching_ready: true
---
# 36-long-term-memory

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/36-long-term-memory/main.py
```

Persists facts about a user across conversation threads using LangGraph's `InMemoryStore`. Each run fetches up to 5 stored memories with `store.search`, responds with that context, then extracts and stores new facts — so the second thread can use what the first one stored, within one run.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of two sample chats the assistant fetches saved facts, replies using them, then pulls new facts about the user and saves them if readable." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
retrieve    ← store.search(namespace, query, limit=5)
  |
respond     ← SystemMessage with retrieved memories injected
  |
store       ← extract facts → store.put(namespace, key, {"fact": ...})
  |
END
```

### Key Concepts

| Concept | Description |
|---------|-------------|
| `InMemoryStore` | Cross-thread key-value store; survives thread boundaries |
| `store.put(namespace, key, value)` | Write: `(("memories", user_id), "key", {"fact": "..."})` |
| `store.search(namespace, query)` | Returns stored values; ranks them by meaning when the store has an index |
| Namespace | `("memories", user_id)` — isolates memories per user |
| Cross-thread | Thread-1 stores facts; Thread-2 retrieves them automatically |
