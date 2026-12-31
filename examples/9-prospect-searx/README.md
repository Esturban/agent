---
teaching_ready: true
---
# 9-prospect-searx

## Prerequisites
**Keys:** `OPENAI_API_KEY` and `OPENROUTER_API_KEY`
**Files:** `data/Connections.csv` (LinkedIn export)
**Services:** SearXNG running in Docker (see setup below)

```bash
python examples/9-prospect-searx/main.py
```

Prospect research agent upgraded to **SearXNG** — a self-hosted, privacy-focused, multi-engine search backend. The model picks the engines per query from those its prompt offers (company and industry news → Reuters/Bing; tech companies → Google/Bing).

<picture>
  <source media="(max-width: 767px)" srcset="workflow-phone.svg">
  <img alt="For connections made in a date window, a self-hosted search gathers company and industry facts and a model drafts a short outreach message for each." src="workflow.svg">
</picture>

**Keys:** `OPENAI_API_KEY` and `OPENROUTER_API_KEY`
**Files:** `data/Connections.csv` (LinkedIn export)
**Services:** SearXNG in Docker
**Colab:** ❌ requires a local Docker daemon

```bash
# Start SearXNG first, then run the agent
python examples/9-prospect-searx/main.py

# Custom date range or input
python examples/9-prospect-searx/main.py --input data/my_connections.csv --since_date 2025-08-01
```

Output is written to `data/aug/Connections_aug_<timestamp>.csv`.

---

### SearXNG setup (one-time)

**1. Build image:**
```bash
cd ~/Downloads && git clone https://github.com/searxng/searxng.git && cd searxng && make container
```

**2. Create `~/.config/searxng/settings.yml`:**
```yaml
use_default_settings: true
search:
  formats:
    - html
    - json
server:
  secret_key: "change-this"
  limiter: false
```

**3. Verify JSON API works:**
```bash
curl "http://localhost:8888/search?q=test&format=json"
```

If you get `403 Forbidden`, check that `search.formats` includes `json` in your settings file.

---

### Graph

```
START
  ↓
prospect_loop   ← iterates over each row in Connections.csv
  ↓
  ├─ searxng_search  ← multi-engine search (engines picked by the model for each query)
  └─ researcher      ← LLM synthesizes search results into facts + source URLs
  ↓
copywriter       ← LLM writes personalized outreach message with confidence score
  ↓
END              → data/aug/Connections_aug_<timestamp>.csv
```
