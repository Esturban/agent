---
teaching_ready: true
---
# 4-basic-react-agent

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** `data/product/Laptop pricing.csv`, `data/product/Laptop product descriptions.pdf`

```bash
python examples/4-basic-react-agent/main.py
```

ReAct agent with two tools: a price lookup by name in a CSV table and PDF retrieval from a product spec document. Maintains full conversation history across turns with `MemorySaver`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Each scripted shopper question about laptops goes to a model that looks up prices or PDF features when it needs them, and the answer is printed." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/4-basic-react-agent/basic_react_agent_workbook.ipynb)

---

### Graph

```
START
  ↓
agent   ← ReAct loop: reason → call tool → observe
  ↓
  ├─ tool: get_laptop_price      ← name lookup in the pricing CSV
  ├─ tool: Get_Product_Features  ← retrieval from product spec PDF
  ↓
END
```
