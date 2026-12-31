---
teaching_ready: true
---
# 65-litellm-multi-provider

## Prerequisites
**Keys:** `OPENAI_API_KEY` (required); `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `COHERE_API_KEY` optional  
**Colab:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/esturban/agent/blob/main/examples/65-litellm-multi-provider/litellm_workbook.ipynb)

Open `litellm_workbook.ipynb` in Colab or Jupyter. Shows how `litellm.completion()` calls OpenAI, Anthropic, Gemini, and Cohere with the same API — only the model string changes. Includes fallback chains via `Router`, per-call cost tracking with `completion_cost()`, and `ChatLiteLLM` for LangChain drop-in compatibility.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script picks a model that fits a cost budget, gets an answer, asks every provider that has a key, and prints cost and speed for each." src="workflow.svg">
</picture>

---

### Pattern (notebook)

```
litellm.completion("openai/gpt-5.4-nano", ...)
  → same call, "anthropic/claude-haiku-4-5" / "gemini/gemini-1.5-flash" / "cohere/command-r"
    → Router fallback chain: primary → fallback-1 on error
      → completion_cost() per call: cost comparison table
        → ChatLiteLLM: drop-in LangChain BaseChatModel
          → exercises: add provider, cost-threshold fallback
            → answer key
```
