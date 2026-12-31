---
teaching_ready: true
---
# 59-semantic-router

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none -- route descriptors are inline in src/tools.py
**Colab:** not applicable -- requires local execution

```bash
python examples/59-semantic-router/main.py
```

Semantic Router: route incoming queries to specialist handlers (code, billing, general) using cosine similarity over pre-embedded route descriptors — no LLM call needed for routing. The embeddings are built once at startup; each query is embedded and matched against the single closest example phrase of each route. Queries scoring below 0.6 fall through to the general handler.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script compares a question with example questions; a close match gets that topic&#x27;s helper, otherwise the general helper, and the answer is printed." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
route_query   <- embed query, cosine_similarity vs all route descriptors, pick best match
  |
handle        <- specialist handler (code / billing / general) answers with ChatOpenAI
  |
END
```
