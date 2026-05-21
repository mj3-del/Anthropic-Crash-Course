# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an **Anthropic Partner Basecamp** learning repository. Content lives in `Basecamp-Exercises/` (a git submodule) organized into two days of sessions.

## Session Structure

| Day | Session | Type | Description |
|-----|---------|------|-------------|
| 1 | `01_inventory-management` | Build-Along | Full-stack Vue 3 + FastAPI inventory app |
| 1 | `02_developer-platform` | Jupyter Notebook | Agentic loops with tool use via Claude API |
| 1 | `03_prompt-rescue` | Jupyter Notebook | Systematic prompt diagnosis and debugging |
| 1 | `04_diagnosing-ai-problems` | Discussion | Reading agentic system failure artifacts |
| 2 | `01_evals` | Jupyter Notebook | Building eval suites for AI agents |
| 2 | `02_inference-optimization` | Jupyter Notebook | Benchmarking TTFT, TTC, OTPS across models |
| 2 | `03_context-engineering` | Jupyter Notebook | Context rot experiments with Chroma |
| 2 | `04_agent-build-hackathon` | MiniHack | RFP response automation agent |

## Inventory Management App (day1/01_inventory-management)

The most complex exercise — a full-stack app with its own CLAUDE.md files in `client/` and `server/`.

### Running the App

**Backend** (port 8001):
```bash
cd Basecamp-Exercises/day1/01_inventory-management/server
uv venv && uv sync
uv run python main.py
```

**Frontend** (port 3000):
```bash
cd Basecamp-Exercises/day1/01_inventory-management/client
npm install
npm run dev
```

API docs available at `http://localhost:8001/docs`.

### Running Backend Tests
```bash
cd Basecamp-Exercises/day1/01_inventory-management/server
uv run pytest tests/
uv run pytest tests/ --cov  # with coverage
```

### Tech Stack
- **Frontend:** Vue 3 (Composition API), Vite, Axios, Vue Router, scoped CSS
- **Backend:** FastAPI, Uvicorn, Pydantic, in-memory JSON data (no database)
- **Testing:** pytest, pytest-asyncio, httpx, pytest-cov
- **Package managers:** `uv` (Python), `npm` (Node)

### Architecture
- `server/main.py` — all FastAPI endpoints
- `server/mock_data.py` — loads JSON files from `server/data/`
- `client/src/api.js` — Axios client (all HTTP calls go here)
- `client/src/views/` — 7 page components (Dashboard, Inventory, Orders, Demand, Spending, Reports, Backlog)
- `client/src/composables/` — `useAuth`, `useFilters`, `useI18n`
- `client/src/locales/` — `en.js`, `ja.js` (English + Japanese i18n)

### Claude Code Configuration (inventory-management)
- `.claude/agents/` — `vue-expert.md`, `code-reviewer.md`, `security-auditor.md`
- `.claude/commands/` — `start`, `stop`, `test`, `demo-branch`, `optimize`, `reset-branch`
- `.claude/mcp-config.json` — Playwright + GitHub MCP tools

## Jupyter Notebooks

Each notebook session has a companion `.py` file. Run notebooks with Jupyter or VS Code's notebook extension. All notebooks use the **Anthropic Python SDK** and require `ANTHROPIC_API_KEY` set in the environment.

## Models Referenced

Notebooks compare across: `claude-haiku-4-5-20251001`, `claude-sonnet-4-6`, `claude-opus-4-7`.