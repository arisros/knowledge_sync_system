# 🧠 AI Knowledge Sync System

> Keep AI assistants contextually aware of your entire codebase — automatically.

[![GitHub Pages](https://img.shields.io/badge/site-live-00ff88?style=flat-square)](https://knowledge-sync-system.arisjirat.com) [![License](https://img.shields.io/badge/license-MIT-7c6aff?style=flat-square)](LICENSE)

**[→ View the Plan](https://knowledge-sync-system.arisjirat.com)**

## What is this?

A system that automatically extracts code structure via AST parsing,
generates LLM-powered summaries of changes, and serves knowledge to
AI assistants via MCP — so they always understand your codebase.

## Architecture

```
Git Commit → CI Hook → AST Parser → LLM Summary → KNOWLEDGE.md → MCP Server → AI
```

## 4 Phases

| Phase | What | When |
|-------|------|------|
| 01 | Single-repo AST parser + KNOWLEDGE.md schema | Wk 1–2 |
| 02 | Commit-triggered incremental updates via CI/CD | Wk 3–5 |
| 03 | Multi-repo aggregation + cross-repo breaking change detection | Wk 6–8 |
| 04 | MCP server for live AI query | Wk 9–10 |

## Project Structure

```
knowledge_sync_system/
├── index.html                    # GitHub Pages site (plan visualizer)
├── og-image.png                  # Social sharing image
├── README.md                     # This file
├── CNAME                         # Custom domain config
│
├── docs/
│   ├── EXECUTION_PLAN.md         # Full technical build plan for AI agents
│   ├── PUBLICITY_PLAN.md         # Deployment + sharing strategy
│   └── original-plan.html        # Original design reference
│
├── src/                          # Implementation code (coming soon)
├── .github/workflows/            # CI/CD pipelines (coming soon)
└── examples/                     # Sample outputs: KNOWLEDGE.md, repos.yaml
```

## Docs

| Document | Description |
|----------|-------------|
| [`docs/EXECUTION_PLAN.md`](docs/EXECUTION_PLAN.md) | Full 4-phase technical build plan for AI agents |
| [`docs/PUBLICITY_PLAN.md`](docs/PUBLICITY_PLAN.md) | GitHub Pages deployment + Cloudflare + sharing strategy |

## Status

🟡 **Plan phase** — [See the full development plan](https://knowledge-sync-system.arisjirat.com)

---

*Start small. Validate fast. Scale with confidence.*
