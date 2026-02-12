# Architecture & Data Flows

## Table of Contents

- [Service Architecture](#service-architecture)
- [Data Flow: Event Ingestion](#data-flow-event-ingestion)
- [Data Flow: Semantic Search](#data-flow-semantic-search)
- [Data Flow: News Matching](#data-flow-news-matching)
- [Data Flow: Whale Trade Detection](#data-flow-whale-trade-detection)
- [Background Services](#background-services)
- [Error Handling Patterns](#error-handling-patterns)

## Service Architecture

```
┌─────────────────────────────────────────────────┐
│                  FastAPI App                      │
│  (main.py lifespan manages all services)         │
├──────────────┬──────────────┬────────────────────┤
│   API Layer  │  Middleware   │  Background Tasks  │
│  /api/v1/*   │  Logging     │  IndexerManager    │
│  /api/       │  DB Health   │  EmbeddingService  │
│  analytics/* │  CORS        │  TranslationSvc    │
│              │  Request ID  │  NewsService       │
│              │              │  WhaleMonitorSvc   │
│              │              │  LivePulseTopics   │
│              │              │  PlatformStats     │
├──────────────┴──────────────┴────────────────────┤
│              Modules (Business Logic)             │
│  indexer/ search/ embedding/ analytics/           │
│  translation/ news/ whale_monitor/ x_auto_reply/  │
├──────────────────────────────────────────────────┤
│              Data Layer                           │
│  PostgreSQL + pgvector │ Redis │ External APIs    │
└──────────────────────────────────────────────────┘
```

## Data Flow: Event Ingestion

```
Platform API (Polymarket, Kalshi, ...)
    │
    ▼
Indexer (modules/indexer/platforms/<name>.py)
    │  - Fetches events via platform API
    │  - Normalizes to internal Event + Market schema
    │  - Detects status changes (active → closed → resolved)
    │  - Preserves raw_data JSON for future reference
    ▼
Database (events + markets tables)
    │
    ▼
EmbeddingService (background loop)
    │  - Picks up new/updated events (via source_text_hash change)
    │  - Generates 1536-dim vector via OpenRouter text-embedding-3-small
    │  - Stores in event_embeddings with pgvector HNSW index
    ▼
TranslationService (daily background)
    │  - Translates titles/descriptions to 8 languages via LLM
    │  - Stores in event_translations + market_translations
    ▼
Event is searchable and discoverable
```

### Indexer Refresh Cycles

Each platform indexer runs multiple cycles:
- **sync** — Full sync for new events (default 60s)
- **active** — Refresh active events for price/volume updates (default 60s)
- **backfill** — Backfill older/inactive events (default 120s)
- **closed** — Refresh closed/resolved events (disabled by default)

The `IndexerManager` coordinates all platform indexers.

## Data Flow: Semantic Search

```
User: POST /search/query {"text": "bitcoin price prediction"}
    │
    ▼
SearchService
    │  1. Generate embedding for query text via OpenRouter
    │  2. pgvector L2 distance search against event_embeddings
    │  3. Optional MMR reranking (lambda=0.5, max_candidates=60)
    │  4. Join with events + markets tables
    │  5. Apply language filter if specified
    ▼
Response: ranked events with similarity scores
```

### MMR (Maximal Marginal Relevance)

When enabled, balances relevance with diversity:
- Fetch `max_candidates` (60) results from vector search
- Iteratively select results maximizing: `lambda * relevance - (1-lambda) * max_similarity_to_selected`
- Returns `top_k` diverse results

## Data Flow: News Matching

```
NewsService (daily at 00:00 UTC)
    │  1. Fetch hot news via Grok (online LLM model)
    │  2. Parse structured news items (title, summary, URL)
    ▼
Generate embeddings for news titles
    │
    ▼
Similarity search: match news → events
    │  - L2 distance between news vectors and event vectors
    │  - Store matches in news_event_matches with similarity_score
    ▼
Send Telegram alerts for high-similarity matches
    │
    ▼
NewsRematchService (daily at 00:10 UTC)
    │  - Re-runs matching for recent news against new events
```

## Data Flow: Whale Trade Detection

```
WhaleMonitorService (continuous polling)
    │  1. Subscribe to blockchain events (Polygon RPC)
    │  2. Listen for OrderFilled events on CTF Exchange contract
    ▼
WhaleDetector
    │  - Filter trades by min_trade_value_usd threshold ($10K)
    │  - Identify whale wallets
    ▼
SignalDetectors
    │  - Early Entry: price ≤ 10%, 3+ high-skill wallets (60% win rate)
    │  - Hedging Flow: opposite-leg trades > $20K within 30-min window
    ▼
Resolve trade to Event/Market (if mapped in DB)
    │
    ├─▶ Store OnchainTrade record (if trade_log_enabled)
    │
    └─▶ Send Telegram alert (if value > tg_alert_min: $100K)
```

## Background Services

All started in `main.py` lifespan:

| Service | Module | Schedule |
|---------|--------|----------|
| IndexerManager | modules/indexer/ | Continuous (per-platform intervals) |
| EmbeddingService | modules/embedding/ | Continuous (processes new events) |
| TranslationService | modules/translation/ | Daily batch |
| NewsService | modules/news/ | Daily at 00:00 UTC |
| NewsRematchService | modules/news/ | Daily at 00:10 UTC |
| LivePulseTopicsService | modules/live_pulse/ | Periodic LLM summarization |
| PlatformStatsService | services/ | Periodic stats aggregation |
| WhaleMonitorService | modules/whale_monitor/ | Continuous (blockchain polling) |

### Service Lifecycle

```python
# In main.py lifespan:
async with asynccontextmanager(lifespan):
    # Startup: create tasks for each service
    tasks = [asyncio.create_task(service.run()) for service in services]
    yield
    # Shutdown: cancel all tasks, await cleanup
    for task in tasks:
        task.cancel()
```

## Error Handling Patterns

### Database Transient Error Detection

`session.py` provides `is_transient_db_error()` to detect retryable failures (connection lost, pool timeout). The `db_unavailable_middleware` in `main.py` catches these and returns 503.

### Embedding Cooldown

On rate limit / API errors, EmbeddingService enters a cooldown period (default 300 minutes) before retrying, to avoid burning API credits.

### Analytics SWR Cache

```
Request → Check AnalyticsCacheEntry
    │
    ├─ Fresh (now < expires_at) → Return cached payload
    │
    ├─ Stale (expires_at < now < stale_until)
    │   ├─ Try refresh → Success → Update cache, return new
    │   └─ Try refresh → Fail → Return stale payload (log error)
    │
    └─ Expired (now > stale_until) → Force refresh or error
```

### Request ID Tracing

Every request gets an `X-Request-ID` header (auto-generated if not provided). This ID is propagated through logging for distributed tracing.
