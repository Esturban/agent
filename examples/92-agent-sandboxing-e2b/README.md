---
teaching_ready: true
---
# 92 · Agent Sandboxing — E2B

Generates Python code with an LLM and executes it inside an E2B ephemeral cloud microVM. `stdout`, `stderr`, and exceptions are captured as structured data — no generated code touches the host. Three-node graph: `generate_code → execute_in_sandbox → interpret_result`.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The model writes Python for a sample task, the code runs in an isolated E2B cloud machine, the model explains the output, and the script prints all of it." src="workflow.svg">
</picture>

[103 Tool Synthesis](../103-tool-synthesis-latm) points to this sandbox for production use.

```bash
pip install e2b-code-interpreter
cd examples/92-agent-sandboxing-e2b
python main.py
```

Requires: `OPENAI_API_KEY` and `E2B_API_KEY` in `.env` (free tier at e2b.dev).
