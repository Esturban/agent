---
teaching_ready: true
---
# 33-dspy-rag

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none

```bash
python examples/33-dspy-rag/main.py
```

Builds a RAG pipeline using DSPy Signatures instead of hand-crafted prompts. Compiles the module with BootstrapFewShot to auto-discover few-shot examples, then compares base vs compiled answers side-by-side.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A few worked examples are picked from training questions, then each sample question is answered from stored facts both without and with them." src="workflow.svg">
</picture>

---

### Graph

```
SAMPLE_QUESTIONS
     |
  question
     |
  keyword_retrieve   ← counts question words found in each inline DOC
     |
  context
     |
  ChainOfThought(GenerateAnswer)   ← reasoning + answer
     |
  answer
```

### DSPy vs LangChain LCEL

| Concern | DSPy | LangChain LCEL |
|---------|------|----------------|
| Prompt authoring | Signature fields + docstring (auto-tuned) | Hand-written PromptTemplate |
| Optimization | BootstrapFewShot / MIPROv2 compiler | Manual iteration |
| Module composition | `dspy.Module.forward()` | `prompt | model | parser` |
| Few-shot examples | Auto-bootstrapped from trainset | Manually added to template |
