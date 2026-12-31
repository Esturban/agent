---
teaching_ready: true
---
# 112 - Synthetic Training Data Generation

Use gpt-4o-mini to generate diverse labeled training examples for a classification task, deduplicate with embedding cosine similarity, validate with a second LLM judge, and export clean JSONL ready for fine-tuning (example 111). Implements the Stanford Alpaca / WizardLM data flywheel pattern.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model writes messages in three tones, near copies are dropped, each label is judged, and accepted ones are saved to a file." src="workflow.svg">
</picture>

Its output uses the training format of [111 OpenAI Fine-Tuning API](../111-openai-finetuning).

## Run

```bash
cp .env.example .env  # add OPENAI_API_KEY
python main.py
```

## Workbook

Open `synthetic_training_data_workbook.ipynb` for a step-by-step walkthrough with exercises and answer key.
