# Database Models Reference

All models use SQLModel (SQLAlchemy). Located in `prediction_bridge/models/`.

## Table of Contents

- [Event](#event)
- [Market](#market)
- [EventEmbedding](#eventembedding)
- [News & NewsEventMatch](#news)
- [OnchainTrade](#onchaintrade)
- [WhaleAlert](#whalealert)
- [EventGroup](#eventgroup)
- [EventTranslation & MarketTranslation](#translations)
- [User Identity Models](#user-identity)
- [AnalyticsCacheEntry](#analyticscacheentry)
- [XAutoReplyLog](#xautoreplylog)
- [SystemState](#systemstate)

## Event

**File:** `models/event.py`
**Table:** `events`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK, auto |
| source | str | Platform name (e.g., "polymarket") |
| external_id | str | Platform-specific ID |
| event_group_id | int? | FK → event_groups |
| title | str | Event title |
| description | str? | Event description |
| category | str? | Category label |
| tags | JSON? | Tag array |
| image_url | str? | Cover image |
| status | str | "active" / "closed" / "resolved" |
| volume_usd | float? | Total trading volume |
| liquidity_usd | float? | Current liquidity |
| start_date | datetime? | Event start |
| end_date | datetime? | Event end/resolution |
| creation_date | datetime? | When created on platform |
| timeline_cache | JSON? | LLM-generated milestones |
| raw_data | JSON? | Complete API response dump |
| created_at | datetime | Auto |
| updated_at | datetime | Auto |

**Constraints:** Unique on `(source, external_id)`
**Relationships:** `markets`, `embeddings`, `translations`

## Market

**File:** `models/market.py`
**Table:** `markets`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| event_id | int | FK → events |
| external_id | str | Platform market ID |
| question | str? | Market question |
| market_type | str? | binary / categorical / scalar / range |
| outcomes | JSON? | Outcome names array |
| outcome_prices | JSON? | Prices dict/array |
| currency | str | USD / USDC / ETH (default "USD") |
| volume | float? | Market-specific volume |
| clob_token_ids | JSON? | Polymarket CLOB tokens |
| raw_data | JSON? | Full API response |
| active | bool | Default True |
| closed_at | datetime? | Resolution timestamp |
| created_at | datetime | Auto |
| updated_at | datetime | Auto |

**Constraints:** Unique on `(event_id, external_id)`
**Relationships:** `event`, `translations`

## EventEmbedding

**File:** `models/embedding.py`
**Table:** `event_embeddings`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| event_id | int | FK → events |
| model_name | str | Embedding model name |
| embedding_dimension | int | Vector size (1536) |
| vector | Vector(1536) | pgvector column |
| source_text_hash | str | Hash of source text for dedup |
| language | str? | Language code |
| created_at | datetime | Auto |

**Index:** HNSW on vector (m=16, ef_construction=64, L2 distance)
**Relationship:** `event`

## News

**File:** `models/news.py`
**Tables:** `news`, `news_event_matches`

### News Table

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| title | str | News headline |
| summary | str? | Brief summary |
| url | str? | Source URL |
| image_url | str? | Cover image |
| source | str? | News source name |
| published_at | datetime? | Publication time |
| vector | Vector(1536)? | For semantic matching |
| source_text_hash | str? | Dedup key |
| raw_data | JSON? | LLM response metadata |
| created_at | datetime | Auto |

### NewsEventMatch (junction)

| Field | Type | Notes |
|-------|------|-------|
| news_id | int | FK → news |
| event_id | int | FK → events |
| similarity_score | float | Cosine similarity |

## OnchainTrade

**File:** `models/onchain_trade.py`
**Table:** `onchain_trades`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| tx_hash | str | Transaction hash |
| log_index | int | Log index in tx |
| chain | str | Chain name |
| contract_address | str | Contract |
| event_name | str | Solidity event |
| block_number | int | Block height |
| block_time | datetime | Block timestamp |
| maker_address | str? | Order maker |
| taker_address | str? | Order taker |
| trader_address | str? | Resolved trader |
| asset_id | str? | Token/outcome ID |
| side | str? | "buy" / "sell" |
| price | float? | Execution price |
| size | float? | Token quantity |
| usdc_value | float? | Raw USDC value |
| value_usd | float? | Normalized USD value |
| event_id | int? | FK → events |
| market_id | int? | FK → markets |
| event_slug | str? | Polymarket slug |
| market_slug | str? | Market slug |
| gamma_market_id | str? | Gamma API ID |
| extra | JSON? | Debug data |

**Constraints:** Unique on `(tx_hash, log_index)`

## WhaleAlert

**File:** `models/whale_alert.py`
**Table:** `whale_alerts`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| tx_hash | str | Unique index |
| created_at | datetime | Auto |

## EventGroup

**File:** `models/event_group.py`
**Table:** `event_groups`

Groups cross-platform equivalent events (e.g., same election market on Polymarket + Kalshi).

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| created_at | datetime | Auto |
| updated_at | datetime | Auto |

## Translations

**File:** `models/translation.py`
**Tables:** `event_translations`, `market_translations`

### EventTranslation

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| event_id | int | FK → events |
| language | str | ISO code (en/zh/ja/ko/es/pt/ru/fr) |
| title | str | Translated title |
| description | str? | Translated description |
| category | str? | Translated category |
| tags | JSON? | Translated tags |
| ai_model | str? | Model used |
| translated_at | datetime | Auto |

### MarketTranslation

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| market_id | int | FK → markets |
| language | str | ISO code |
| title | str? | Translated question |
| description | str? | Translated description |
| outcomes | JSON? | Translated outcome names |
| ai_model | str? | Model used |
| translated_at | datetime | Auto |

## User Identity

**File:** `models/user_identity.py`
**Tables:** `users`, `user_wallets`, `user_sessions`, `user_login_nonces`, `telegram_link_tokens`, `user_telegrams`

### User
Basic user record: `id`, `created_at`, `updated_at`

### UserWallet
| Field | Type | Notes |
|-------|------|-------|
| user_id | int | FK → users |
| address | str | Unique wallet address |
| chain | str? | Chain name |

### UserSession
| Field | Type | Notes |
|-------|------|-------|
| user_id | int | FK → users |
| token_hash | str | SHA-256 of bearer token |
| expires_at | datetime | Session expiry |

### UserLoginNonce
SIWE nonce for wallet signature auth: `address`, `nonce`, `message`, `expires_at`

### TelegramLinkToken
Deep-link flow: `user_id`, `token`, `expires_at`, `used`

### UserTelegram
Linked Telegram: `user_id`, `chat_id`, `telegram_user_id`, `username`

## AnalyticsCacheEntry

**File:** `models/analytics_cache.py`
**Table:** `analytics_cache`

| Field | Type | Notes |
|-------|------|-------|
| key | str | PK (cache key) |
| payload | JSON | Cached response data |
| created_at | datetime | Auto |
| updated_at | datetime | Auto |
| expires_at | datetime? | Hard expiry |
| stale_until | datetime? | SWR window end |
| last_error | str? | Last error for debugging |

**Pattern:** Stale-While-Revalidate — serves stale `payload` if current time < `stale_until` even when `expires_at` has passed.

## XAutoReplyLog

**File:** `models/x_auto_reply.py`
**Table:** `x_auto_reply_logs`

| Field | Type | Notes |
|-------|------|-------|
| id | int | PK |
| tweet_id | str | Target tweet (indexed) |
| trigger | str | What triggered the reply (indexed) |
| source_url | str? | Source URL |
| news_id | int? | FK → news |
| status | str | pending / sent / failed |
| event_ids | JSON? | Matched event IDs |
| message | str? | Reply text |
| response | str? | API response |
| error | str? | Error details |
| created_at | datetime | Auto |
| updated_at | datetime | Auto |

## SystemState

**File:** `models/system.py`
**Table:** `system_state`

Tracks indexer progress and locking.

| Field | Type | Notes |
|-------|------|-------|
| service_name | str | PK (e.g., "polymarket_indexer") |
| last_cursor_newest | str? | Pagination cursor (newest) |
| last_cursor_oldest | str? | Pagination cursor (oldest) |
| is_backfill_complete | bool | Default False |
| refresh_active_offset | int? | Active refresh offset |
| refresh_closed_offset | int? | Closed refresh offset |
| locked_at | datetime? | Lock acquisition time |
| locked_by | str? | Instance ID |
| run_info | JSON? | Telemetry data |
| updated_at | datetime | Auto |
