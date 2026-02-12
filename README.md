# Prediction Bridge Skill for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that gives Claude deep contextual knowledge of the **Prediction Bridge** backend codebase. Once installed, Claude understands the project's architecture, database models, API endpoints, configuration system, and coding conventions — enabling it to write accurate, idiomatic code that fits seamlessly into the existing codebase.

## What This Skill Does

Prediction Bridge is a production FastAPI + PostgreSQL (pgvector) backend that aggregates prediction market events from 9+ platforms (Polymarket, Kalshi, Limitless, Probable, and more), provides semantic search via vector embeddings, monitors on-chain whale trades, and enriches data with LLM-powered translations and news matching.

This skill **preloads Claude with comprehensive knowledge of the codebase**, including:

- **Project structure** — where every module, model, API route, and config file lives
- **12+ database models** — full field definitions, relationships, constraints, and indexes
- **All API endpoints** — routes, parameters, request/response shapes, and authentication flows
- **4 core data flows** — event ingestion, semantic search, news matching, whale trade detection
- **Coding patterns** — async sessions, configuration loading, SWR caching, background service lifecycle
- **Configuration system** — YAML + ENV merge, platform crawler settings, feature flags

Instead of Claude needing to `grep` and `read` dozens of files to understand the codebase before writing code, **it already knows the architecture and can start coding immediately**.

## Installation

```bash
npx skills add HQSV-Labs/prediction-bridge-skill@prediction-bridge -g -y
```

This installs the skill globally for Claude Code. It activates automatically when you work within the Prediction Bridge repository.

### Verify Installation

```bash
ls ~/.claude/skills/prediction-bridge/SKILL.md
```

### Uninstall

Remove the symlink or directory:

```bash
rm -rf ~/.claude/skills/prediction-bridge
```

## Use Cases

### 1. Adding a New Platform Indexer

**Prompt:**
> "Add a new indexer for Drift prediction markets"

**What Claude does with the skill:**
- Knows to create the file at `modules/indexer/platforms/drift.py`
- Extends the correct base indexer class with `sync()`, `refresh_active()`, `backfill()` methods
- Maps Drift's API data to the internal `Event` + `Market` models (knows all field names and types)
- Adds the platform config block to `config.yaml` under `crawlers.platforms`
- Adds the Pydantic config model in `core/config.py` following existing platform patterns
- Registers the indexer in `modules/indexer/manager.py`
- Generates an Alembic migration if new fields are needed

**Without the skill:** Claude would need to read 6+ files to discover the indexer pattern, model schemas, and config structure before writing any code.

---

### 2. Creating New API Endpoints

**Prompt:**
> "Add a GET endpoint that returns the top trending events by volume change in the last 24 hours"

**What Claude does with the skill:**
- Creates the endpoint in `api/v1/endpoints/` following the project's async pattern
- Uses `async_session_maker` correctly for database access
- Registers the router in `api/v1/api.py`
- Queries the `Event` model knowing its exact fields (`volume_usd`, `status`, `updated_at`, etc.)
- Adds Pydantic request/response schemas in `schemas/`
- Follows existing middleware patterns (request ID tracking, error handling)

---

### 3. Modifying Database Models & Migrations

**Prompt:**
> "Add a `sentiment_score` float field to the Event model and create the migration"

**What Claude does with the skill:**
- Knows `Event` is in `models/event.py` and its full field list
- Adds the field following SQLModel conventions used in the project
- Generates the Alembic migration command: `alembic revision --autogenerate -m "add sentiment_score to events"`
- Knows the migration lives in `alembic/versions/` and can review it

---

### 4. Extending the Analytics System

**Prompt:**
> "Add a new analytics endpoint that shows the most profitable wallets across all markets in the last 7 days"

**What Claude does with the skill:**
- Knows analytics routes live at `/api/analytics/` (separate from v1)
- Understands the Polymarket Subgraph provider and its GraphQL endpoints
- Uses the `AnalyticsCacheEntry` SWR pattern for caching (knows `expires_at`, `stale_until`, `payload` fields)
- Follows the analytics cache TTL conventions from `config.yaml`

---

### 5. Configuring and Debugging Crawlers

**Prompt:**
> "Polymarket indexer is running too frequently and hitting rate limits. Reduce the sync interval and add better error handling"

**What Claude does with the skill:**
- Knows the config location: `config.yaml` → `crawlers.platforms.polymarket.intervals`
- Understands the 4 refresh cycles: `sync`, `active`, `backfill`, `closed`
- Knows the `IndexerManager` coordinates all platform indexers in `modules/indexer/manager.py`
- Can adjust `min_request_interval_seconds` and add retry logic matching existing patterns

---

### 6. Working with the Whale Monitor

**Prompt:**
> "Add a new signal detector that flags trades where the same wallet buys the same outcome 3+ times within an hour"

**What Claude does with the skill:**
- Knows signal detectors live in `modules/whale_monitor/`
- Understands existing detector patterns (early entry: price threshold + wallet win rate; hedging flow: opposite-leg detection)
- Can query `OnchainTrade` model (knows fields: `trader_address`, `asset_id`, `side`, `block_time`, `value_usd`)
- Adds config to `config.yaml` → `whale_monitor.signal_detectors` following existing structure
- Knows Telegram alert thresholds and how to trigger notifications

---

### 7. Adding LLM-Powered Features

**Prompt:**
> "Add a feature that generates a brief AI summary for each event using the existing LLM setup"

**What Claude does with the skill:**
- Knows OpenRouter is the LLM provider, configured in `config.yaml` → `llm`
- Understands existing LLM usage patterns (translation service, news summarization, live pulse)
- Knows to store results on the `Event` model or create a new cache model
- Can add a background service following the lifespan pattern in `main.py`

---

### 8. Debugging and Understanding Data Flows

**Prompt:**
> "Why are some events not showing up in search results?"

**What Claude does with the skill:**
- Traces the full ingestion flow: Platform API → Indexer → DB → EmbeddingService → pgvector
- Checks if embeddings are being generated (source_text_hash deduplication)
- Verifies vector search configuration (similarity threshold, MMR settings)
- Knows the EmbeddingService has a 300-minute cooldown on errors
- Can identify if the issue is in indexing, embedding, or search configuration

---

### 9. Modifying the Translation System

**Prompt:**
> "Add Thai language support to the translation service"

**What Claude does with the skill:**
- Knows translations are in `models/translation.py` (`EventTranslation`, `MarketTranslation`)
- Understands the `TranslationService` runs daily as a background service
- Adds `th` to `config.yaml` → `translation.supported_languages`
- Knows the LLM model used: `google/gemini-2.5-flash-lite` via OpenRouter

---

### 10. Writing Tests

**Prompt:**
> "Write tests for the search endpoint"

**What Claude does with the skill:**
- Knows the search router is at `api/v1/endpoints/search/router.py`
- Understands the search flow: query → embed → pgvector L2 distance → MMR reranking
- Can mock `async_session_maker` and the embedding service
- Knows test conventions: `pytest` with async support, located in `tests/`

## Skill Contents

```
prediction-bridge/
├── SKILL.md                          # Main skill file (loaded into Claude's context)
└── references/                       # Detailed docs (loaded on-demand)
    ├── models.md                     # All 12+ database model schemas
    ├── api-endpoints.md              # Full API route reference
    ├── architecture.md               # Service architecture & data flow diagrams
    └── configuration.md              # config.yaml + .env reference
```

**SKILL.md** (~130 lines) is always loaded when the skill triggers. Reference files are loaded by Claude only when it needs deeper detail for a specific task — keeping the context window efficient.

## How It Works

[Claude Code skills](https://docs.anthropic.com/en/docs/claude-code) are modular knowledge packages that extend Claude's capabilities. When you open your terminal in the Prediction Bridge repo and ask Claude to write code:

1. Claude sees the skill's `name` and `description` in its context
2. If your request matches (e.g., anything about prediction markets, indexers, API endpoints), the skill activates
3. Claude loads `SKILL.md` — gaining full knowledge of the project structure, patterns, and conventions
4. If Claude needs deeper detail (e.g., exact model fields), it reads the relevant reference file
5. Claude writes code that follows existing patterns and fits the codebase

## License

MIT
