---
name: prediction-bridge
description: Development guide for the Prediction Bridge backend — a FastAPI + PostgreSQL (pgvector) service that ingests, indexes, and searches prediction market events across 9+ platforms (Polymarket, Kalshi, Opinion, Limitless, Probable, PredictFun, SxBet, Myriad, PancakeSwap). Use when working on this codebase for tasks like adding new indexers, creating API endpoints, modifying database models, configuring crawlers, extending analytics, or debugging services. Also use when asking about the project architecture, data flow, vector search, whale monitoring, LLM integrations, or multi-platform aggregation.
---

# Prediction Bridge

Backend service for aggregating prediction market events with semantic search, on-chain monitoring, and LLM enrichment.

## Tech Stack

- **Python 3.11+**, **FastAPI** (async), **Uvicorn**
- **PostgreSQL + pgvector** (vector search), **SQLModel** (ORM), **asyncpg**
- **Alembic** (migrations), **Celery + Redis** (task queue)
- **OpenRouter** (LLM: Grok, Gemini), **Web3.py** (on-chain)
- **Poetry** (dependency management), **Docker Compose** (infra)

## Project Structure

```
prediction_bridge/
├── main.py                  # FastAPI app, lifespan, middleware
├── core/
│   ├── config.py            # YAML + ENV settings (GlobalSettings)
│   └── logger.py            # Structured logging
├── db/
│   └── session.py           # Async engine, connection pool, session factory
├── models/                  # SQLModel entities (see references/models.md)
│   ├── event.py             # Event (source + external_id unique)
│   ├── market.py            # Market (outcomes, prices per event)
│   ├── embedding.py         # EventEmbedding (pgvector 1536-dim)
│   ├── news.py              # News + NewsEventMatch
│   ├── onchain_trade.py     # On-chain trade logs
│   ├── translation.py       # Event/Market translations (8 langs)
│   ├── user_identity.py     # User, Wallet, Session, TelegramLink
│   ├── analytics_cache.py   # SWR cache entries
│   ├── whale_alert.py       # Large trade alerts
│   ├── event_group.py       # Cross-platform grouping
│   ├── system.py            # SystemState (indexer cursors/locks)
│   └── x_auto_reply.py      # X/Twitter reply logs
├── api/
│   ├── v1/
│   │   ├── api.py           # Router registration
│   │   └── endpoints/       # (see references/api-endpoints.md)
│   └── analytics/           # Smart PnL, leaderboard, user analytics
├── modules/
│   ├── indexer/             # Multi-platform crawlers + manager
│   ├── search/              # pgvector L2 distance + MMR reranking
│   ├── embedding/           # Vector generation via OpenRouter
│   ├── analytics/           # Polymarket Subgraph provider, PnL
│   ├── translation/         # LLM translations (8 languages)
│   ├── news/                # Hot news aggregation + event matching
│   ├── whale_monitor/       # On-chain listener + signal detectors
│   └── x_auto_reply/        # Twitter auto-reply
├── schemas/                 # Pydantic request/response models
└── services/                # Shared service utilities
config.yaml                  # Platform crawlers, LLM, services config
docker-compose.yml           # PostgreSQL (pgvector) + Redis
alembic/                     # Database migrations (25+ versions)
```

## Development Workflows

### Adding a New Platform Indexer

1. Create `modules/indexer/platforms/<platform_name>.py`
2. Extend the base indexer class, implement `sync()`, `refresh_active()`, `backfill()`
3. Map platform data to internal `Event` + `Market` models
4. Add platform config to `config.yaml` under `crawlers.platforms`
5. Add corresponding Pydantic config model in `core/config.py`
6. Register the indexer in `modules/indexer/manager.py`
7. Create Alembic migration if new fields needed: `alembic revision --autogenerate -m "description"`

### Adding a New API Endpoint

1. Create endpoint file in `api/v1/endpoints/`
2. Use `async_session_maker` for DB access — always async
3. Register router in `api/v1/api.py`
4. Follow existing patterns: request ID tracking, error handling, Pydantic schemas in `schemas/`

### Database Schema Changes

1. Modify models in `models/`
2. Generate migration: `alembic revision --autogenerate -m "description"`
3. Review generated migration in `alembic/versions/`
4. Apply: `alembic upgrade head`

### Running Locally

```bash
docker-compose up -d          # Start PostgreSQL + Redis
poetry install                # Install deps
alembic upgrade head          # Apply migrations
./start.sh                    # Run server (uvicorn with hot-reload)
```

## Key Patterns

### Configuration (YAML + ENV merge)

```python
from prediction_bridge.core.config import load_settings
settings = load_settings()  # Returns GlobalSettings
# Access: settings.yaml.crawlers, settings.env.openrouter_api_key
```

ENV overrides YAML. Crawler enable/disable: `settings.yaml.crawlers.platforms.polymarket.enabled`.

### Database Sessions

```python
from prediction_bridge.db.session import async_session_maker
async with async_session_maker() as session:
    result = await session.exec(select(Event).where(...))
```

Pool: 20 base + 30 overflow, pre-ping, LIFO, 1800s recycle.

### Background Services

All services start in `main.py` lifespan via async tasks. Each runs its own loop. Graceful shutdown via task cancellation.

### Vector Search

Events embedded as 1536-dim vectors via OpenRouter `text-embedding-3-small`. Search uses pgvector L2 distance with optional MMR reranking (lambda=0.5).

### Stale-While-Revalidate Cache

`AnalyticsCacheEntry` serves stale data during errors within `stale_until` window. Used in analytics to handle subgraph rate limits.

## Reference Documentation

- **Models & schema details**: See [references/models.md](references/models.md)
- **API endpoints full reference**: See [references/api-endpoints.md](references/api-endpoints.md)
- **Architecture & data flows**: See [references/architecture.md](references/architecture.md)
- **Configuration reference**: See [references/configuration.md](references/configuration.md)
