---
teaching_ready: true
---
# 144 — QLoRA Fine-Tuning

Fine-tunes a small LLM with 4-bit NF4 quantization (QLoRA) using `bitsandbytes`. Tracks VRAM before/after and shows what percentage of parameters are actually trainable. Runs on a free Colab T4 GPU.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script loads a tiny model in 4-bit, adds small trainable layers, trains them for 30 steps on 5 repeated sample pairs and prints memory, trainable share and loss." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires a GPU; use Colab T4 for free tier
