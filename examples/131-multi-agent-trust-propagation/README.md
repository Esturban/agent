---
teaching_ready: true
---
# 131 — Multi-Agent Trust Propagation

Shows how trust is limited across delegation hops in a multi-agent pipeline: TTL hop-count blocks unbounded delegation, a verifier layer catches privilege escalation attempts, and injected instructions claiming SYSTEM-level authority are rejected by policy rather than model judgment.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Sample tasks are passed down to helper agents with limited rights and at most 3 hops, the last reply is checked, and each verdict is compared with the expected one." src="workflow.svg">
</picture>

## How to run

```bash
python main.py
```

## Key concepts

- `TrustContext`: carries TrustLevel + ttl_hops — each `delegate()` call decrements the counter
- Verifier runs once, after the last hop, and checks that subagent's output
- Papers: OpenAI Instruction Hierarchy (arxiv:2404.13208), multi-agent compromise (arxiv:2502.10236)
