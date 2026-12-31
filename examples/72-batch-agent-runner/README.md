---
teaching_ready: true
---
# 72-batch-agent-runner

## Prerequisites
**Keys:** `OPENAI_API_KEY`
**Files:** none -- 9 sample tasks are inline in src/tools.py
**Colab:** not applicable -- requires local execution

```bash
python examples/72-batch-agent-runner/main.py
```

Batch Agent Runner: processes 9 tasks in parallel batches of 3 using `asyncio.gather`. Each task gets up to MAX_RETRIES=3 attempts with exponential backoff between them. Batches run sequentially to respect rate limits — only BATCH_SIZE concurrent requests at once. Shows per-task status (OK/error) and a completion summary.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="The script splits 9 questions into batches of 3, asks each batch at once with up to 3 tries per question, and prints every status and answer." src="workflow.svg">
</picture>

---

### Graph

```
SAMPLE_TASKS (9 tasks)
  |
split into batches of BATCH_SIZE=3
  |
for each batch:
  asyncio.gather(*[process_task(llm, task, idx) for task in batch])
    |
    process_task: ainvoke -> on error -> exponential backoff -> up to MAX_RETRIES attempts
  |
collect results -> print summary
```
