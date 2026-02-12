---
name: prediction-bridge
description: Codebase knowledge for the Prediction Bridge backend — a production FastAPI + PostgreSQL (pgvector) service that aggregates prediction market events from 9+ platforms (Polymarket, Kalshi, Limitless, Probable, PredictFun, SxBet, Myriad, PancakeSwap). Use when working within this codebase to write, modify, or debug code. Covers database models, API endpoints, indexer modules, vector search, whale monitoring, LLM integrations, analytics, configuration, and all coding conventions. Activates on any task involving this project's source files.
---

# Prediction Bridge Codebase

Production backend aggregating prediction markets with semantic search, on-chain monitoring, and LLM enrichment.

**Stack:** Python 3.11+ / FastAPI (async) / PostgreSQL + pgvector / SQLModel / asyncpg / Alembic / Celery + Redis / OpenRouter LLM / Web3.py / Poetry / Docker Compose

## Code Conventions

### Imports

```python
# DB & ORM
from sqlmodel import Session, select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload
from sqlalchemy import func, or_, asc, desc

# Project internals
from prediction_bridge.db.session import get_session, dispose_engine, is_transient_db_error
from prediction_bridge.core.config import settings
from prediction_bridge.core.logger import logger, ServiceLogger
from prediction_bridge.models.event import Event
from prediction_bridge.models.market import Market
```

### Config Access

`settings` is a global singleton. YAML config via `settings.config.*`, env secrets via `settings.*`:

```python
from prediction_bridge.core.config import settings

settings.config.crawlers.platforms                # YAML: crawler configs
settings.config.llm.embedding_model              # YAML: "openai/text-embedding-3-small"
settings.config.whale_monitor.min_trade_value_usd # YAML: threshold
settings.OPENROUTER_API_KEY                       # ENV: API key
settings.CHAIN_RPC_URL                            # ENV: RPC endpoint
```

### DB Sessions

FastAPI endpoints use dependency injection. Services use `get_session()` generator:

```python
# In endpoints:
async def my_endpoint(session: AsyncSession = Depends(get_session)):
    stmt = select(Event).where(Event.source == "polymarket")
    result = await session.execute(stmt)
    events = result.scalars().all()

# In services:
async for session in get_session():
    result = await session.execute(stmt)
    break
```

Pool config: 20 base + 30 overflow, pre-ping, LIFO, 1800s recycle.

### Query Patterns

```python
# Eager loading (required for async — avoids MissingGreenlet)
stmt = select(Event).options(
    selectinload(Event.markets),
    selectinload(Event.translations),
)

# Aggregation
count_stmt = select(func.count()).select_from(stmt.subquery())
total = (await session.execute(count_stmt)).scalar_one()

# Vector similarity (pgvector)
stmt = (
    select(Event, EventEmbedding.vector.cosine_distance(query_vector).label("distance"))
    .join(EventEmbedding)
    .order_by(EventEmbedding.vector.cosine_distance(query_vector))
    .limit(limit)
)
```

### Upsert Pattern

Check existence → insert or update → handle IntegrityError with retry:

```python
result = await session.execute(select(Event).where(Event.source == src, Event.external_id == eid))
existing = result.scalar_one_or_none()

for attempt in range(2):
    try:
        if existing:
            for k, v in mapped.items():
                setattr(existing, k, v)
            session.add(existing)
        else:
            session.add(Event(**mapped))
        await session.flush()
        await session.commit()
        return
    except IntegrityError:
        await session.rollback()
        if attempt >= 1:
            raise
        # Re-fetch and retry as update
```

### Error Handling

```python
# Transient DB errors → dispose engine + exponential backoff
except Exception as e:
    if is_transient_db_error(e):
        self.logger.warning("Transient DB error (will retry): %s", e)
        await dispose_engine()
        await asyncio.sleep(min(max(1.0, backoff), 30.0))
        backoff = min(backoff * 2.0, 30.0)
        continue
    self.logger.error("Fatal error: %s", e, exc_info=True)
```

### Logging

Use `logger` (uvicorn.error) directly, or `ServiceLogger` for services with prefix:

```python
from prediction_bridge.core.logger import logger, ServiceLogger

# In services:
self.logger = ServiceLogger(logger, {'prefix': self.service_name})
self.logger.info("Processed %d events", count)
self.logger.error("Failed: %s", e, exc_info=True)

# Structured logging with timing:
logger.info("Search: limit=%d query_build_ms=%.1f execute_ms=%.1f results=%d",
            limit, query_build_ms, execute_ms, len(results))
```

### Naming

- Classes: `CamelCase` — `BaseIndexer`, `EmbeddingService`, `EventDTO`
- Functions: `snake_case`, verb-first — `save_event()`, `get_session()`, `is_transient_db_error()`
- DB fields: `snake_case` with explicit units — `volume_usd`, `liquidity_usd`, `created_at`
- Private: underscore prefix — `_lock_acquired`, `_notify_window_started_at`

### Pydantic Schemas

Located in `schemas/`. All fields have `Field(description=...)`:

```python
class SearchRequest(BaseModel):
    text: str = Field(..., description="Query text", examples=["who will win 2024 election"])
    limit: int = Field(10, ge=1, le=50)
    include_markets: bool = Field(True)

class EventDTO(BaseModel):
    id: int = Field(..., description="Unique internal ID")
    title: str
    status: str
    volume_usd: float
    markets: List[Dict[str, Any]] = Field(default=[])

    class Config:
        from_attributes = True
```

## Architecture

### Background Services

All services start in `main.py` lifespan as async tasks. Each runs its own loop with graceful shutdown via task cancellation:

| Service | Path | Behavior |
|---------|------|----------|
| IndexerManager | modules/indexer/ | Coordinates 9 platform crawlers with per-platform intervals |
| EmbeddingService | modules/embedding/ | Picks up new events, generates 1536-dim vectors via OpenRouter |
| TranslationService | modules/translation/ | Daily LLM translation to 8 languages |
| NewsService | modules/news/ | Daily at 00:00 UTC via Grok online model |
| WhaleMonitorService | modules/whale_monitor/ | Continuous blockchain polling + signal detection |

### Indexer Pattern

Each platform indexer extends `BaseIndexer` with 4 refresh cycles (`sync`, `active`, `backfill`, `closed`). Uses `SystemState` for cursor tracking and distributed locking (`locked_by` instance ID, timeout-based expiry).

Platform indexers: `modules/indexer/platforms/<name>.py` → `storage.py` (upsert) + `state.py` (cursors)

### Vector Search

Events → `text-embedding-3-small` (1536-dim) → `event_embeddings` table with HNSW index (m=16, ef_construction=64). Search via pgvector `cosine_distance`. Optional MMR reranking (lambda=0.5, max_candidates=60). In-memory TTL cache for hot queries.

### SWR Cache (Analytics)

`AnalyticsCacheEntry`: `key` (PK), `payload` (JSON), `expires_at`, `stale_until`. Serves stale data during upstream failures when `now < stale_until`.

### Raw Data Preservation

All models store complete API responses in `raw_data: JSON` field. Never discard original platform data.

## Key File Locations

```
prediction_bridge/
├── main.py                           # App + lifespan + middleware
├── core/config.py                    # settings singleton (YAML + ENV)
├── core/logger.py                    # logger + ServiceLogger
├── db/session.py                     # async engine, get_session(), pool config
├── models/                           # SQLModel entities
├── api/v1/api.py                     # Router registration
├── api/v1/endpoints/                 # All API routes
├── api/analytics/                    # Analytics routes (separate prefix)
├── modules/indexer/                  # Platform crawlers + manager
├── modules/search/similarity.py      # Vector search implementation
├── modules/embedding/service.py      # Embedding generation loop
├── modules/whale_monitor/            # On-chain listener + signals
├── modules/news/                     # News aggregation + matching
├── modules/translation/              # LLM translation service
├── schemas/                          # Pydantic DTOs
config.yaml                           # All service configuration
alembic/                              # DB migrations
docker-compose.yml                    # PostgreSQL (pgvector) + Redis
```

## Reference Documentation

- **All database model fields & relationships**: See [references/models.md](references/models.md)
- **Full API endpoint reference**: See [references/api-endpoints.md](references/api-endpoints.md)
- **Data flow diagrams & service architecture**: See [references/architecture.md](references/architecture.md)
- **config.yaml structure & ENV variables**: See [references/configuration.md](references/configuration.md)
