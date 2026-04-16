# Customer Support Bot QA Gatekeeper

![Demo Screenshot](demo/screenshot.png)

## Overview

Benchmark support assistants before deployment using real ticket scenarios, escalation risk scoring, and release blocking thresholds.

## Real-world problem

- User: Support operations and QA leads
- Problem: Support bots often ship with weak escalation handling, hallucinated policy answers, and poor resolution quality.
- Decision improved: Decide whether a bot release is safe enough to go live for customer traffic.
- KPI target: Reduce failed bot launches and increase first-contact resolution.

## Why this matters

This repo is positioned as a real product for a real team, not a framework-only demo. The goal is to show how research-backed AI, analytics, or graph systems become deployable workflows with docs, UI, screenshots, and business-facing outputs.

## Project profile

- Domain: Support Quality Assurance
- Project type: `llm`
- Tags: support, evaluation, llm, qa

## Workflow

1. Ingest the operational context for the user and case.
2. Score risk, quality, or opportunity using the project API.
3. Compare current signals against a business baseline.
4. Generate a recommendation or operator brief for the next step.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/bootstrap_data.py
uvicorn src.app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open `http://localhost:8000/` to use the interactive application.

## Key endpoints

- `GET /`
- `GET /health`
- `GET /bootstrap`
- `GET /project`
- `POST /score`
- `POST /analyze`
- `POST /query`
- `POST /recommend`

## Documentation

- [Architecture](docs/architecture.md)
- [Evaluation](docs/evaluation.md)
- [Runbook](docs/runbook.md)
- [Innovation memo](research/innovation_memo.md)
- [Upstream audit](research/upstream_audit.md)
