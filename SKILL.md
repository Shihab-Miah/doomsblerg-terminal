---
name: doomsblerg-terminal
description: Run plain-English financial research, pure-Python quant valuations (DCF, WACC, Black-Scholes Greeks, RSI/MACD, Sharpe/VaR), SEC/FRED macro lookups, multi-agent bull/bear stock debates, and live geospatial market-signal scans using DoomsBlerg Terminal. Use when the user asks to analyze a stock, compare peers, check macro/yield curves, evaluate options, inspect insider/SEC filings, or correlate real-world events (wildfires, earthquakes, flights, maritime/energy) with markets.
---

# DoomsBlerg Terminal

Open-source financial intelligence and geospatial workstation built around **$0 public data APIs** and **pure-Python math** (no LLM arithmetic).

Source repository: `https://github.com/Shihab-Miah/doomsblerg-terminal`

## Core Rule: Never Let the LLM Do Financial Math

Always route calculations through the deterministic Python CLI (`backend/cli.py`) rather than estimating numbers in prose:

- **Valuations & Accounting:** DCF fair value, WACC, Altman Z-Score, Piotroski F-Score
- **Technicals:** RSI, MACD, moving averages, momentum screens
- **Options:** Black-Scholes pricing and Greeks (Delta, Gamma, Theta, Vega, IV)
- **Risk:** Beta, Sharpe ratio, Value at Risk (VaR), benchmark comparisons vs `SPY`
- **Fixed Income:** Bond pricing, yield-to-maturity, duration metrics

## Prerequisites & Setup

The core data and compute engines run on **Python 3.12+ stdlib** with zero required third-party packages. Optional packages (`fastapi`, `uvicorn`, `websockets`, `vaderSentiment`) are only needed for the web API gateway or VADER sentiment scoring.

If the repo is not already present in the workspace:

```bash
git clone https://github.com/Shihab-Miah/doomsblerg-terminal.git
cd doomsblerg-terminal
```

Check which optional API keys are configured (public feeds work with zero setup; keys raise rate limits):

```bash
python3 backend/cli.py keys
```

> Never print, log, or commit values from `.env`. Only report whether a key is configured (`present` / `missing`).

## Quick Command Reference

Run all commands from the root of the `doomsblerg-terminal` directory.

### 1. Equities & Filings
```bash
python3 backend/cli.py price AAPL
python3 backend/cli.py about NVDA
python3 backend/cli.py history TSLA 6mo
python3 backend/cli.py financials AAPL
python3 backend/cli.py forecasts MSFT
python3 backend/cli.py filings NVDA
python3 backend/cli.py insiders AAPL
python3 backend/cli.py compare AAPL MSFT NVDA
```

### 2. Deterministic Quant & Risk Math
```bash
python3 backend/cli.py valuation AAPL
python3 backend/cli.py technicals AAPL 6mo
python3 backend/cli.py options AAPL
python3 backend/cli.py options_greeks AAPL
python3 backend/cli.py risk TSLA SPY
python3 backend/cli.py score AAPL
python3 backend/cli.py bond 0.05 0.045 10
```

### 3. Macro, FX, Commodities & News
```bash
python3 backend/cli.py yield_curve
python3 backend/cli.py macro dashboard
python3 backend/cli.py fx USD EUR
python3 backend/cli.py energy
python3 backend/cli.py crops CORN
python3 backend/cli.py crypto
python3 backend/cli.py news NVDA
python3 backend/cli.py sentiment NVDA
```

### 4. Multi-Agent Debate & Geospatial Signals
```bash
python3 backend/cli.py debate AAPL
python3 backend/cli.py gods_eye
python3 backend/cli.py wildfires
python3 backend/cli.py earthquakes
python3 backend/cli.py flights nyc
python3 backend/cli.py weather
```

### 5. Plain-English Router & Web UI
```bash
python3 backend/cli.py ask "Show me Apple's financials"
python3 backend/cli.py ask "what is on fire"
python3 backend/cli.py serve 8000
```

## Recommended Agent Workflow

1. **Clarify the scope** if the ticker, timeframe, or goal is vague (e.g., valuation vs momentum vs macro check).
2. **Pull raw data & deterministic metrics first** (`price`, `financials`, `valuation`, `technicals`, `risk`, `filings`).
3. **Add real-world context when relevant** (`macro`, `yield_curve`, `news`, `wildfires`, `earthquakes`, `gods_eye`).
4. **Optionally run `debate <TICKER>`** to synthesize bull/bear arguments only after presenting the hard numbers.
5. **Present concise output** with exact figures, data source names, timestamps/ranges, and any missing-feed caveats.

## Safety & Honesty Rules

- Treat all outputs as **informational research**, never personalized financial advice.
- Never fabricate prices, filing numbers, or ratios if a public feed times out or hits a rate limit; state clearly which source failed.
- Never execute live real-money trades. Trading features are strictly backtesting and Alpaca paper-trading only.
- Respect upstream API rate limits and avoid tight polling loops.
- Keep user API keys strictly inside local `.env` or environment variables.
