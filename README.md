# Prediction Bridge Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that lets Claude query live prediction market data from the [Prediction Bridge](https://prediction-bridge.onrender.com) API. Once installed, Claude can search events, check market prices, monitor whale trades, analyze trader PnL, and more — all by running a single Python script.

## What This Does

Prediction Bridge aggregates prediction market events from 9+ platforms (Polymarket, Kalshi, Limitless, Probable, PredictFun, SxBet, Myriad, PancakeSwap) into a unified API with semantic search, on-chain whale monitoring, and analytics.

This skill gives Claude a CLI tool (`scripts/prediction_bridge.py`) that calls the live API. When you ask Claude about prediction markets, it runs the script and returns real-time data.

**No dependencies required** — the script uses only Python stdlib (`urllib`, `json`).

## Installation

```bash
npx skills add HQSV-Labs/prediction-bridge-skill@prediction-bridge -g -y
```

### Verify

```bash
ls ~/.claude/skills/prediction-bridge/scripts/prediction_bridge.py
```

### Uninstall

```bash
rm -rf ~/.claude/skills/prediction-bridge
```

## What You Can Ask Claude

### Search & Discovery

> "Find prediction markets about AI regulation"

Claude runs `search "AI regulation"` and returns semantically matched events across all platforms.

> "What are the top prediction markets right now?"

Claude runs `events --limit 10` to show the highest-volume active markets.

> "Show me prediction markets about the 2028 election"

Claude runs `search "2028 election"` to find relevant events.

### Market Analysis

> "What are the current odds for the Democratic Presidential Nominee 2028?"

Claude runs `event 1839` to get detailed market data with outcome prices.

> "Show me the price history for this market"

Claude runs `market-history polymarket 18454` for historical price data.

> "What's the Smart PnL for this market? Are top wallets bullish or bearish?"

Claude runs `smart-pnl <market_id>` to show the aggregate position of top holders.

### Whale Monitoring

> "Show me the biggest trades in the last hour"

Claude runs `whale-trades --limit 10` to show recent large on-chain trades with wallet stats.

> "What has this wallet been trading?"

Claude runs `whale-trades --address 0x1234...` to show a specific wallet's trading activity.

> "Show me only the really large trades"

Claude runs `whale-trades --only-alerts --limit 10` for trades above the alert threshold.

### Trader Analytics

> "Who are the top traders on Polymarket?"

Claude runs `leaderboard --limit 20` for the top trader rankings.

> "Analyze this wallet's portfolio"

Claude runs `user-summary 0x1234...` for portfolio breakdown, then `user-pnl 0x1234...` for realized PnL.

> "Who are the biggest holders of this market and what's their PnL?"

Claude runs `top-holders <market_id>` for a detailed holder breakdown.

### News & Events

> "Any news moving prediction markets today?"

Claude runs `news --limit 10` to show recent news articles matched to prediction market events.

> "How many events does each platform have?"

Claude runs `stats` to show platform breakdowns, event counts, and crawler status.

## Available Commands

| Command | Description |
|---------|-------------|
| `search <query>` | Semantic search for events |
| `events` | List events (feed view, sorted by volume) |
| `event <id>` | Event detail by ID |
| `news` | Recent news with matched events |
| `stats` | Platform statistics |
| `whale-trades` | On-chain whale trades |
| `market-history <source> <id>` | Price history |
| `market-candles <source> <id>` | OHLCV candles |
| `smart-pnl <market_id>` | Smart PnL (top wallets signal) |
| `top-holders <market_id>` | Detailed holder breakdown |
| `leaderboard` | Top trader rankings |
| `user-summary <address>` | Wallet portfolio summary |
| `user-pnl <address>` | Realized PnL (all time) |
| `languages` | Supported search languages |

Common options: `--limit N`, `--offset N`, `--source X`, `--status X`, `--address X`, `--min-value N`

## Configuration

By default the skill calls `https://prediction-bridge.onrender.com`. Override with:

```bash
export PREDICTION_BRIDGE_URL=https://your-custom-deployment.com
```

## Skill Structure

```
prediction-bridge/
├── SKILL.md                              # Skill metadata + usage guide
└── scripts/
    └── prediction_bridge.py              # API client (stdlib only, no deps)
```

## License

MIT
