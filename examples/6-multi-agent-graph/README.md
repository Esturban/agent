---
teaching_ready: true
---
# 6-multi-agent-graph

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** `data/product/Laptop pricing.csv`, `data/product/Laptop Orders.csv`, `data/product/Laptop product descriptions.pdf`

```bash
python examples/6-multi-agent-graph/main.py
```

Two specialist agents in a single LangGraph: **ProductQnA** answers product questions, **OrdersAgent** handles order lookup and quantity updates. A router node sends each message to one of them, or to a small-talk reply, based on intent.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Each scripted shop message is sorted by a model into product, order, small talk or other, handled by that branch, and the reply is printed." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/6-multi-agent-graph/multi_agent_graph_workbook.ipynb)

---

### Graph

```
START
  ↓
Router   ← names the kind of message
  ↓
  ├─ PRODUCT   ──► Product_Agent ─► END
  ├─ ORDER     ──► Orders_Agent  ─► END
  ├─ SMALLTALK ──► Small_Talk    ─► END
  └─ END       ──────────────────► END
```
