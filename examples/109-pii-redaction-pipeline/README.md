---
teaching_ready: true
---
# 109 - PII Redaction Pipeline

Bi-directional PII sanitization using Microsoft Presidio. Stage 1 scrubs names, emails, phone numbers, SSNs, and credit card numbers from documents *before* they reach the LLM — so the PII that Presidio detects does not enter the model context. Stage 2 scrubs any PII the LLM leaks in its response before delivery to the user.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Personal details are masked in a sample document, a model summarises it, and the reply is masked again before it is shown." src="workflow.svg">
</picture>

Requires `pip install presidio-analyzer presidio-anonymizer spacy && python -m spacy download en_core_web_lg`.

## Run

```bash
cp .env.example .env  # add OPENAI_API_KEY
pip install presidio-analyzer presidio-anonymizer spacy
python -m spacy download en_core_web_lg
python main.py
```
