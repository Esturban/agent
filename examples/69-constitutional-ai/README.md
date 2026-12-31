---
teaching_ready: true
---
# 69-constitutional-ai

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none -- prompts and constitution inline in src/tools.py
**Colab:** not applicable -- requires local execution

```bash
python examples/69-constitutional-ai/main.py
```

Constitutional AI (Bai et al. 2022): uses a written constitution (5 principles) to check outputs instead of human feedback. Generates a response, and critiques it against each principle individually; while any principle is violated, it critiques the same response again.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The model answers a prompt and checks the answer against 5 written rules; while any rule is not met, the same answer is checked again." src="workflow.svg">
</picture>

---

### Graph

```
START
  |
generate  <- LLM produces initial response
  |
critique  <- check each principle independently (Critique structured output)
  |
  +-- no violations --> END
  |
  +-- violations found --> critique  (loop, same response)
```
