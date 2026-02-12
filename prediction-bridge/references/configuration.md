# Configuration Reference

Configuration is split between `config.yaml` (structure/behavior) and `.env` (secrets/overrides).

## Table of Contents

- [config.yaml Structure](#configyaml-structure)
- [Environment Variables](#environment-variables)
- [Configuration Loading](#configuration-loading)

## config.yaml Structure

### project

```yaml
project:
  name: "Prediction Bridge"
  version: "1.0.0"
  api_prefix: "/api/v1"
```

### crawlers

Controls multi-platform indexing.

```yaml
crawlers:
  closed_refresh_enabled: false  # Global toggle for closed event refresh
  platforms:
    polymarket:
      enabled: true
      base_url: "https://gamma-api.polymarket.com"
      clob_base_url: "https://clob.polymarket.com"
      intervals:
        sync: 60          # Full sync interval (seconds)
        active: 60        # Active events refresh
        backfill: 120     # Backfill older events
        closed: 999999999 # Effectively disabled
    kalshi:
      enabled: true
      base_url: "https://api.elections.kalshi.com/trade-api/v2"
      min_request_interval_seconds: 10
    opinion:
      enabled: false
      # ... WebSocket support
    limitless:
      enabled: true
    probable:
      enabled: true
    predict_fun:
      enabled: true
    sxbet:
      enabled: true
    myriad:
      enabled: true
    pancakeswap_prediction:
      enabled: true
```

Each platform has: `enabled`, `base_url`, `intervals`, and platform-specific fields.

### llm

```yaml
llm:
  base_url: "https://openrouter.ai/api/v1"
  translation_model: "google/gemini-2.5-flash-lite"
  embedding_model: "openai/text-embedding-3-small"
  embedding_dimension: 1536
  news_model: "x-ai/grok-4.1-fast:online"
```

### vector

```yaml
vector:
  search:
    default_top_k: 10
    similarity_threshold: 0.3
  mmr:
    enabled: true
    lambda_mult: 0.5
    max_candidates: 60
```

### translation

```yaml
translation:
  enabled: false
  supported_languages: [en, zh, ja, ko, es, pt, ru, fr]
  batch_size: 10
```

### news

```yaml
news:
  enabled: true
  daily_run_time_utc: "00:00"
  rematch:
    enabled: true
    daily_run_time_utc: "00:10"
```

### x_auto_reply

```yaml
x_auto_reply:
  enabled: true
  dry_run: false
  max_events: 10
  max_per_day: 20
  event_url_template: "https://example.com/events/{slug}"
```

### analytics

```yaml
analytics:
  provider: "polymarket_subgraph"
  polymarket:
    subgraphs:
      positions:
        url: "..."
      activity:
        url: "..."
      orderbook:
        url: "..."
    cache:
      smart_pnl_ttl_seconds: 300
      top_holders_ttl_seconds: 300
```

### whale_monitor

```yaml
whale_monitor:
  enabled: true
  min_trade_value_usd: 10000
  tg_alert_min_trade_value_usd: 100000
  trade_log_enabled: false
  backfill_days: 7
  signal_detectors:
    early_entry:
      enabled: true
      price_threshold: 0.10
      min_wallets: 3
      wallet_win_rate_threshold: 0.60
    hedging_flow:
      enabled: true
      min_opposite_value_usd: 20000
      time_window_minutes: 30
```

### telegram

```yaml
telegram:
  topics:
    business: <topic_id>
    devops: <topic_id>
    news: <topic_id>
```

### contracts

```yaml
contracts:
  usdc_address: "0x..."
  ctf_address: "0x..."
  exchange_address: "0x..."
```

## Environment Variables

**Required:**

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string (auto-converts to async) |
| `OPENROUTER_API_KEY` | LLM API key |

**Optional service keys:**

| Variable | Description |
|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Telegram bot for notifications |
| `TELEGRAM_BOT_USERNAME` | Bot username for deep links |
| `X_API_KEY` | Twitter API key |
| `X_API_KEY_SECRET` | Twitter API secret |
| `X_ACCESS_TOKEN` | Twitter access token |
| `X_ACCESS_TOKEN_SECRET` | Twitter access token secret |
| `CHAIN_RPC_URL` | Polygon RPC for on-chain monitoring |
| `BSC_RPC_URL` | BSC RPC for PancakeSwap |
| `REDIS_HOST` | Redis host (default: localhost) |
| `REDIS_PORT` | Redis port (default: 6379) |

**Feature flags:**

| Variable | Description |
|----------|-------------|
| `ENABLE_INDEXERS` | Enable/disable all indexers |
| `ENABLE_WHALE_MONITOR` | Enable/disable whale monitoring |
| `ANALYTICS_ENABLED` | Enable/disable analytics API |

**Cache tuning overrides (ENV overrides YAML):**

| Variable | Description |
|----------|-------------|
| `SMART_PNL_CACHE_TTL` | Smart PnL cache TTL |
| `TOP_HOLDERS_CACHE_TTL` | Top holders cache TTL |
| `SQL_SLOW_QUERY_MS` | Slow query logging threshold |

## Configuration Loading

```python
from prediction_bridge.core.config import load_settings

settings = load_settings()  # Returns GlobalSettings

# YAML config
settings.yaml.project.name
settings.yaml.crawlers.platforms.polymarket.enabled
settings.yaml.llm.embedding_model
settings.yaml.whale_monitor.min_trade_value_usd

# Environment config
settings.env.database_url
settings.env.openrouter_api_key
settings.env.enable_indexers
```

**Precedence:** Environment variable > YAML value > default value.

The `GlobalSettings` object combines:
- `YamlSettings` (from `config.yaml`) — all structured config
- `EnvSettings` (from `.env` / environment) — secrets and overrides
