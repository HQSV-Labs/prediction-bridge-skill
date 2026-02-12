# API Endpoints Reference

All endpoints are registered in `api/v1/api.py`. Base prefix: `/api/v1` (configurable).

## Table of Contents

- [Authentication](#authentication)
- [Search](#search)
- [Events](#events)
- [News](#news)
- [Stats](#stats)
- [Market Data](#market-data)
- [Whale Monitor](#whale-monitor)
- [User](#user)
- [Telegram User Binding](#telegram-user-binding)
- [Analytics API](#analytics-api)

## Authentication

**Router:** `api/v1/endpoints/auth.py`
**Prefix:** `/auth`

| Method | Path | Description |
|--------|------|-------------|
| POST | `/nonce` | Get SIWE nonce message for wallet signature |
| POST | `/verify` | Verify wallet signature, return bearer token |

**Flow:** Client requests nonce → signs message with wallet → submits signature → receives JWT-like bearer token stored as `UserSession`.

## Search

**Router:** `api/v1/endpoints/search/router.py`
**Prefix:** `/search`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/languages` | List supported search languages |
| POST | `/query` | Semantic search for events |
| POST | `/batch` | Batch semantic search (multiple queries) |

**Search query params:**
- `text` — search query string
- `top_k` — max results (default varies)
- `language` — filter by language
- `include_markets` — include market data in response
- `use_mmr` — enable MMR reranking for diversity

**Internal flow:** Query text → embed via OpenRouter → pgvector L2 distance search → optional MMR reranking → response with similarity scores.

## Events

**Router:** `api/v1/endpoints/events/router.py`
**Prefix:** `/events`

### List Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/list` | Paginated event listing with filters |
| GET | `/feed` | Feed-style event listing |
| GET | `/previews` | Quick event previews (lightweight) |

**Common filters:** `source`, `status`, `category`, `search`, pagination (`offset`, `limit`)

### Detail Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/{id}` | Full event detail with similar events |

**Detail sub-modules:**
- `detail_embedding.py` — embedding enrichment data
- `detail_match.py` — related/similar event matching
- `detail_news.py` — associated news articles
- `detail_timeline.py` — LLM-generated event timeline
- `detail_sentiment_routes.py` — sentiment analysis
- `detail_similarity.py` — similarity search from event

## News

**Router:** `api/v1/endpoints/news.py`
**Prefix:** `/news`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Paginated news list with event matches |

Returns news articles with `event_matches` containing similarity scores.

## Stats

**Router:** `api/v1/endpoints/stats.py`
**Prefix:** `/stats`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/summary` | Platform breakdown, event counts, translation coverage |

## Market Data

**Router:** `api/v1/endpoints/market_data/`
**Prefix:** `/market-data`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/{source}/{market_id}/history` | Price history for a market |
| GET | `/{source}/{market_id}/candles` | OHLCV candles |

**Supported sources:** Polymarket, Kalshi, Myriad

**Note:** Legacy alias `/markets/*` → `/market-data/*` for backward compatibility.

## Whale Monitor

**Router:** `api/v1/endpoints/whale_monitor.py`
**Prefix:** `/whale-monitor`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/trades` | Recent large on-chain trades |
| GET | `/trades/{address}` | Trades by specific wallet address |

## User

**Router:** `api/v1/endpoints/user.py`
**Prefix:** `/user`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/profile` | User profile (requires auth) |
| GET | `/positions` | User positions enrichment |

## Telegram User Binding

**Router:** `api/v1/endpoints/telegram_user.py`
**Prefix:** `/telegram`

| Method | Path | Description |
|--------|------|-------------|
| POST | `/link` | Create deep-link token for Telegram binding |
| GET | `/status` | Check if wallet is linked to Telegram |
| POST | `/unlink` | Unbind wallet from Telegram |
| POST | `/webhook` | Telegram bot webhook for binding confirmation |

## Analytics API

**Router:** `api/analytics/`
**Prefix:** `/api/analytics` (separate from v1)

### Market Analytics

| Method | Path | Description |
|--------|------|-------------|
| GET | `/market/{market_id}/smart-pnl` | Smart PnL (sum of top N wallets) |
| GET | `/market/{market_id}/top-holders-detailed` | Detailed holder breakdown |

### User Analytics

| Method | Path | Description |
|--------|------|-------------|
| GET | `/user/{address}/summary` | User portfolio summary |
| GET | `/user/{address}/pnl-all-time` | Realized PnL (all time) |

### Leaderboard

| Method | Path | Description |
|--------|------|-------------|
| GET | `/leaderboard` | Top trader rankings |

**Analytics provider:** Polymarket Subgraph (GraphQL). All responses cached via `AnalyticsCacheEntry` with SWR pattern.
