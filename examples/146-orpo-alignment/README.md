---
teaching_ready: true
---
# 146 — ORPO Alignment

Fine-tunes a small LLM using ORPO (Odds Ratio Preference Optimization) — a single-pass alignment method that combines SFT loss with a preference penalty, requiring no reference model. Measures preference rate before and after training.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A script scores a tiny model on 5 pairs of good and poor answers, trains the whole model on those pairs for 30 steps, scores it again and prints both results." src="workflow.svg">
</picture>

**Run:** `python main.py` — requires Colab T4; install `trl` (`pip install trl`)
