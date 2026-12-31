---
teaching_ready: true
---
# 89 · Self-Consistency

Samples `N` independent chain-of-thought reasoning paths for the same question using `temperature=0.7`, then takes a majority vote over the extracted final answers. Demonstrates the `Send()` fan-out pattern with an `operator.add` reducer. Reference: Wang et al. 2022 (arxiv.org/abs/2203.11171).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script takes each sample question, has the model solve it 5 separate times at once, asks the model for the most common final answer, and prints it." src="workflow.svg">
</picture>

Uses the same fan-out shape as [86 Mixture of Agents](../86-mixture-of-agents).

```bash
cd examples/89-self-consistency
python main.py
```

Requires: `OPENAI_API_KEY` in `.env`.
