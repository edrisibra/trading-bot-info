# Trading Bot v6

Algorithmic paper/live trading bot using Alpaca. Trades large-cap stocks, small-cap momentum stocks, and crypto 24/7.

## What it reads

The bot reads **hourly candlestick data** — each candle represents one hour of trading and has 4 values: open, high, low, close, and volume. From those it calculates:

| Indicator | What it measures |
|-----------|-----------------|
| **EMA 8/21/50** | Smoothed price averages. When 8 > 21 > 50 they're "stacked" — confirms a real uptrend, not just a blip |
| **RSI** | 0-100 scale of momentum. Below 45 = oversold/dipping, above 75 = overbought |
| **ADX** | How strong the trend is regardless of direction. Above 23 = trending, below 22 = ranging/choppy |
| **ATR** | Average candle size over 14 hours — how volatile the stock is right now. Used to set stop sizes |
| **Z-Score** | How far price is from its 20-period average in standard deviations. -1.5 = unusually cheap |
| **Volume** | Shares traded that hour. Low volume bounces are ignored — a real move needs buyers showing up |

## How it works

Every 60 seconds the bot scans 60+ symbols and asks two questions:

**1. What's the big picture? (Daily trend)**
Looks at whether the 8, 21, and 50-day moving averages are stacked up (bullish) or down (bearish). This decides if it's looking to buy or short.

**2. What's happening right now? (Hourly regime)**
Is the market trending hard or just ranging sideways? Uses ADX indicator to measure trend strength.

## The 4 strategies

**Long Pullback** — market is in an uptrend, price dipped for a few hours then started bouncing back up with volume. Buy the dip. Requires: EMA stacked (8>21>50), ADX>23, RSI dipped below 45 in last 12 hours, RSI back above 50, volume at least 80% of average. All conditions must be met — one failure = no trade.

**Long Mean Reversion** — market is ranging sideways, price stretched way too far below average (Z-score). Buy the snap back. Requires: ADX<22 (ranging), Z-score below -1.5, RSI below 38, both price and RSI turning up on the current bar.

**Short Pullback** — market is in a downtrend, price bounced up briefly then started rolling back over. Short the dead cat bounce. Requires: EMA inverted (8<21<50), ADX>23, RSI was above 55 recently and now fading below 50.

**Short Mean Reversion** — market is ranging, price stretched too far above average. Short the snap back down. Requires: ADX<22 (ranging), Z-score above 1.5, RSI above 62, both price and RSI turning down on the current bar.

## Position sizing

Uses **Kelly Criterion** — a math formula that calculates exactly how much to bet based on your historical win rate and average win/loss size. Cuts that in half to be conservative.

## How it exits

- **Stop loss** — 2× ATR below entry (ATR = average daily price range, so stops adapt to how volatile each stock is)
- **Take profit** — 3× ATR above entry
- **Trailing stop** — once up 1× ATR in profit, stop follows the price up so you lock in gains
- **Signal exit** — if RSI goes extremely overbought it closes regardless

## Risk guardrails

- Down 3% today → stops trading for the day
- Down 10% total → kills itself completely
- 4 losses in a row → 2 hour timeout

## Setup

**1. Install dependencies**
```bash
pip3 install alpaca-py pandas numpy ta
```

**2. Add your API keys**

Copy `.env.example` to `.env` and fill in your Alpaca keys:
```bash
cp .env.example .env
```

Get your keys from [alpaca.markets](https://alpaca.markets) → API → Generate New Key.

**3. Run backtest**
```bash
python3 bot.py backtest
```

**4. Run live (paper trading)**
```bash
python3 bot.py
```

**5. Watch logs**
```bash
tail -f bot.log
```

**6. Reset state**
```bash
python3 bot.py reset
```

## Files

| File | Purpose |
|------|---------|
| `bot.py` | Everything — strategies, risk, execution, backtest |
| `.env` | Your API keys (never committed) |
| `state.json` | Live bot state (positions, P&L history) — auto-generated |
| `trades.csv` | Trade log — auto-generated |
| `bot.log` | Live logs — auto-generated |

## Configuration

All tunable parameters are at the top of `bot.py` under `# CONFIG`. Key ones:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `PAPER` | `true` | Set to `false` for live trading |
| `MAX_OPEN` | 5 | Max simultaneous stock positions |
| `MAX_CRYPTO_OPEN` | 2 | Max simultaneous crypto positions |
| `MAX_DAILY_LOSS` | 3% | Daily loss limit before stopping |
| `MAX_DRAWDOWN` | 10% | Total drawdown limit (kills bot) |
| `SL_M` | 2.0 | Stop loss multiplier (× ATR) |
| `TP_M` | 3.0 | Take profit multiplier (× ATR) |

## Warning

This is for educational/paper trading purposes. Past backtest results do not guarantee future returns. Never risk money you can't afford to lose.
