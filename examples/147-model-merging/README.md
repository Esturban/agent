---
teaching_ready: true
---
# 147 — Model Merging

Merges two HuggingFace models tensor by tensor, using SLERP (spherical linear interpolation) where shapes match, and compares outputs from model A, model B, and the merged model side by side. The two sample models have different tensor shapes, so every tensor is kept from model A. No GPU needed — runs entirely on CPU.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script runs 3 prompts on two tiny models, then on a merged copy that keeps the first model&#x27;s weights because no sizes match, and prints the replies side by side." src="workflow.svg">
</picture>

**Run:** `python main.py` — no API key required; models downloaded from HuggingFace Hub
