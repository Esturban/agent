---
teaching_ready: true
---
# 140 — Audio Agent

Transcribes an audio file with Whisper, classifies intent and extracts entities with a chat LLM, then routes the call to the right support queue. Shows speech-to-text → structured analysis → conditional routing.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="A model writes down a recorded call and another labels its topic, urgency and mood, then the script picks a support queue for the topic and prints it." src="workflow.svg">
</picture>

**Run:** `python main.py path/to/call.mp3` — requires `OPENAI_API_KEY` in `.env`
