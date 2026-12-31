# Midas: backend

![Cover of Midas, 3rd place at the TAWS hackathon, ESPOL](docs/portada.webp)

API of Midas, a market analysis assistant built for the TAWS hackathon at ESPOL, where it took 3rd place. A supervisor routes each question to six specialist agents, then a synthesizer writes one answer with its sources and streams it to the client.

The web client is [Midas-frontend--TAWS-hackathon](https://github.com/marco-zambrano/Midas-frontend--TAWS-hackathon). This repository is a fork of [StevSant/taws-backend](https://github.com/StevSant/taws-backend).

## What it covers

- Chat with streamed answers and citations, plus a realtime voice agent.
- Market data, news, fundamentals, macro series and sentiment for stocks and crypto.
- Watchlists, briefings, notes, signals and what-if scenarios.
- Alerts over Telegram.

**Stack:** Python 3.12, FastAPI, LangGraph, OpenAI, Supabase (PostgreSQL) and Alembic.

## Quickstart

```bash
# 1. Install dependencies (uv manages the venv for you)
uv sync

# 2. Copy the env template and fill in real values
cp .env.example .env

# 3. Apply the database migrations (needs DATABASE_URL in .env)
uv run alembic upgrade head

# 4. Run the dev server (auto-reload)
uv run uvicorn app.main:app --reload
```

The API is now at `http://localhost:8000`:

- `GET /health` — liveness probe
- `POST /api/v1/chat/stream` — SSE token stream (works without an OpenAI key: streams a
  placeholder reply so the endpoint never crashes before real keys are configured)
- `GET /docs`: every endpoint, with its request and response schemas

## Everyday commands

```bash
uv run ruff check .        # lint
uv run ruff format .       # format
uv run pyright             # type-check
uv run pytest              # tests
uv run uvicorn app.main:app --reload   # dev server

# Before a live demo: ingest current news and precompute linked Analyst signals
uv run python scripts/prepare_market_demo.py
```

Tests live in `tests/` and next to the code they cover, in `src/app/`.

## Docker

```bash
docker build -t taws-backend .
docker run -p 8000:8000 --env-file .env taws-backend
```

Matches how AWS App Runner will run this image (listens on port 8000).

## Project layout

Hexagonal / Clean Architecture — dependencies point inward:
`api → application → domain ← infrastructure`. See `CLAUDE.md` for the full guide to
adding ports, adapters, and routers.
