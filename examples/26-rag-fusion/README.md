---
teaching_ready: true
---
# 26-rag-fusion

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/26-rag-fusion/rag_fusion_workbook.ipynb)

Generate N query paraphrases with one LLM call, retrieve for each in parallel using the LangGraph Send API, then pass the results to a Reciprocal Rank Fusion step, which ranks the characters of the retrieved texts.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A sample question and up to three rewordings of it are searched at the same time, the characters of the found texts are ranked, and a model answers from that ranking." src="workflow.svg">
</picture>

Follows on from [22 Hybrid Search RAG](../22-hybrid-search-rag) and [25 Adaptive RAG](../25-adaptive-rag).

## What makes it interesting

A single query is a point of failure — if your phrasing doesn't match the embedding space, you miss relevant docs entirely. RAG Fusion (Lawrence 2024) fixes this at the retrieval level: generate paraphrases, retrieve in parallel, merge with RRF. The key primitive is the **LangGraph Send API**, which dispatches the same node concurrently with different inputs and collects results back into shared state via `Annotated[list, add]`, which joins them into one flat list of strings. The RRF step then applies `1 / (k + rank)` to the characters of each string.

## Prerequisites

| Requirement | Value |
|---|---|
| `OPENAI_API_KEY` | required |
| Extra files | none |
| Colab-ready | yes |

## Run

```bash
python main.py
```

## Graph

```
START
  |
generate_variants (LLM generates N paraphrases)
  |
  +--Send--> retrieve_variant (parallel, one per variant)
  +--Send--> retrieve_variant
  +--Send--> retrieve_variant
  +--Send--> retrieve_variant
       |
      fuse (RRF over the characters of each retrieved text)
       |
    generate (LLM answers from the ranked characters)
       |
      END
```

## RRF formula

```
score(doc) = sum( 1 / (RRF_K + rank_i) )  for each ranked list i
```

The code applies this formula to the characters of each retrieved text. `RRF_K=60` is the standard constant from the original paper.

## Related

- 22-hybrid-search-rag — ensemble BM25 + vector retrieval (single query, two retrievers)
- 25-adaptive-rag — route queries to the right retrieval strategy before retrieving
- 17-corrective-rag — grade documents after retrieval and fall back to web search
