---
teaching_ready: true
---
# 114 — LoRA Fine-Tuning

Attaches LoRA adapters (r=8, lora_alpha=16) to SmolLM2-135M, trains on a Python Q&A dataset for 1 epoch, then merges and unloads the adapters. Demonstrates that LoRA trains under 1% of parameters while producing domain-specific behavior. Includes before/after inference comparison.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script loads a small model, records its answers to five Python questions, trains small added layers on 50 examples, then shows new answers beside the old." src="workflow.svg">
</picture>

## Run
```bash
pip install peft transformers datasets torch accelerate
python main.py
```
