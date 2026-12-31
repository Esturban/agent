---
teaching_ready: true
---
# 119 — MCP Server Builder

Implements a stdio MCP server using the `mcp` Python SDK that exposes 3 typed domain tools: weather lookup, knowledge base search, and unit conversion.

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="Run without the mcp package, the script demonstrates three tools; with it, it serves them so an AI app can list them, call one and get the result back." src="workflow.svg">
</picture>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Esturban/agent/blob/master/examples/119-mcp-server-builder/mcp_server_builder_workbook.ipynb)

## What it does

- Exposes `get_weather`, `search_knowledge_base`, and `convert_units` as MCP tools
- Runs as a stdio server connectable from Claude Desktop or any MCP client
- Falls back to demo mode if the `mcp` package is not installed

## How to run

```bash
# Demo mode (no mcp package needed)
python examples/119-mcp-server-builder/main.py

# As a stdio MCP server (requires: pip install mcp)
pip install mcp
python examples/119-mcp-server-builder/main.py
```

## Connect from Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "domain-tools": {
      "command": "python",
      "args": ["/absolute/path/to/examples/119-mcp-server-builder/main.py"]
    }
  }
}
```
