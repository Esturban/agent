---
teaching_ready: true
---
# 99 — Browser Agent (Playwright)

A ReAct agent that controls a real browser via Playwright to navigate pages, read content, and summarise — no scraping hacks needed.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Given a fixed task, the model drives a real browser to open and read a web page, then writes a short summary that the script prints." src="workflow.svg">
</picture>

**Install:** `pip install playwright && playwright install chromium`

**Env:** `OPENAI_API_KEY` in `.env`

**Run:** `python main.py`

The agent navigates `https://example.com`, extracts the page text using browser tools, and returns a 2–3 sentence summary. Foundation for web research agents and RPA automation.
