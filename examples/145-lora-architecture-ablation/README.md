---
teaching_ready: true
---
# 145 — LoRA Architecture Ablation

Sweeps four LoRA configs (rank 4–32, different target modules) and prints a comparison table of trainable parameter % vs. training loss. Shows how rank and target module choice affect parameter efficiency.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For each of 4 setups, a script loads a fresh tiny model, adds trainable layers, trains them for 20 steps on one repeated sentence, then prints a comparison table." src="workflow.svg">
</picture>

**Run:** `python main.py` — works on CPU for small models; Colab T4 recommended for speed
