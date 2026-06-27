# SMC System — Installation Guide

## What this is

A Smart Money Concepts (SMC) trading system built in Python.
It runs on a Linux VPS for backtesting and paper trading.
Live execution requires MetaTrader 5 on Windows (not covered here).

---

## Requirements

- Linux VPS (Ubuntu 22.04+ recommended)
- Python 3.12+
- Git
- A cTrader demo account with Open API access
- An Anthropic API key (for the AI filter — needed for `--use-text-ai` backtests)

---

## 1. Clone the repo

```bash
git clone https://github.com/Skog88/SMC.git
cd SMC
```

---

## 2. Install Python dependencies

```bash
pip3 install -r mt5_rectangle_ai/requirements.txt
```

**Note:** `MetaTrader5` and `mcp` are commented out in requirements.txt — they are
Windows-only and not needed for backtesting on a Linux VPS.

---

## 3. Set environment variables

The cTrader fetcher and Claude AI client read credentials from environment variables.
Add these to `/etc/environment` (system-wide, survives reboots):

```bash
sudo nano /etc/environment
```

Add the following lines:

```
CTRADER_CLIENT_ID=your_client_id
CTRADER_CLIENT_SECRET=your_client_secret
CTRADER_ACCOUNT_ID=your_demo_account_id
CTRADER_ACCESS_TOKEN=your_access_token
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Then reload:

```bash
source /etc/environment
```

**Where to get cTrader credentials:**
- Log into your cTrader broker portal
- Go to API → Open API → Create application
- Use the demo endpoint (`demo.ctraderapi.com:5035`)
- `CTRADER_ACCESS_TOKEN` has a 30-day TTL — renew it from the Open API portal when expired

---

## 4. Fetch historical data

Historical candles are not stored in git. Run the fetcher to download 90 days:

```bash
source /etc/environment
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 \
  mt5_rectangle_ai/backtesting/fetch_historical_ctrader.py \
  --symbols EURUSD GBPUSD XAUUSD NAS100 \
  --days 90
```

This writes CSV files to `mt5_rectangle_ai/data/historical/`.
Runtime: ~2–5 minutes depending on connection.

**Known quirks:**
- cTrader always encodes prices at 10^5 precision regardless of instrument digits.
  The fetcher already handles this — XAUUSD and NAS100 prices are divided correctly.
- If you get `CANT_ROUTE_REQUEST`, the account is on the demo endpoint (correct)
  but your access token may have expired. Renew it.

---

## 5. Initialise the journal database

```bash
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 -c "
from journal.db import initialize_database
initialize_database()
print('Journal database initialised.')
"
```

This creates `mt5_rectangle_ai/data/journal.sqlite` with the full Phase 1–8 schema.

---

## 6. Run a mechanical backtest (no AI, no API key needed)

```bash
source /etc/environment
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 \
  mt5_rectangle_ai/backtesting/mechanical_backtest.py \
  --data-dir mt5_rectangle_ai/data/historical \
  --symbol EURUSD \
  --days 90
```

Repeat for GBPUSD, XAUUSD, NAS100. Expected output: summary JSON + trades CSV
in `mt5_rectangle_ai/data/reports/backtests/`.

**Useful flags:**
- `--no-htf` — disable the H4 bias filter (for baseline comparison)
- `--use-text-ai` — run the Claude AI filter on every setup (requires ANTHROPIC_API_KEY and credit)

---

## 7. Run the AI-filtered backtest (requires API credit)

```bash
source /etc/environment
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 \
  mt5_rectangle_ai/backtesting/mechanical_backtest.py \
  --data-dir mt5_rectangle_ai/data/historical \
  --symbol EURUSD \
  --days 90 \
  --use-text-ai
```

This is the **first thing to do after summer** — it produces the AI-filtered baseline
needed to validate Phases 6 and 7. See STATUS.md for context.

---

## Directory structure after setup

```
SMC/
├── INSTALL.md              ← this file
├── STATUS.md               ← where we are, what's next
├── CLAUDE.md               ← implementation plan (all 8 phases)
├── .gitignore
└── mt5_rectangle_ai/
    ├── config.yaml         ← all thresholds live here
    ├── requirements.txt
    ├── main.py
    ├── core/               ← data engine, HTF bias, sessions, config loader
    ├── strategy/           ← state machine, OB classifier, liquidity, confluence scorer
    ├── ai/                 ← Claude client, prompt builder, text reviewer
    ├── journal/            ← SQLite schema, migrations, counterfactual tracker, reports
    ├── backtesting/        ← mechanical backtest runner, cTrader fetcher
    ├── execution/          ← risk engine, MT5 executor (Windows only)
    └── data/               ← gitignored: historical CSVs, journal.db, backtest reports
```

---

## Troubleshooting

**`ModuleNotFoundError` on any import**
Always run with `PYTHONPATH` pointing to the `mt5_rectangle_ai/` directory:
```bash
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 ...
```

**`CANT_ROUTE_REQUEST` from cTrader**
Access token expired (30-day TTL). Log in to the Open API portal and generate a new one.
Update `CTRADER_ACCESS_TOKEN` in `/etc/environment` and run `source /etc/environment`.

**`No module named 'MetaTrader5'`**
This is a Windows-only package. It is commented out in requirements.txt.
The backtesting system does not need it — it uses `LocalDataEngine` instead.

**`ValueError: latest M15 candle must be closed`**
Harmless — the backtest catches and skips this. It happens on the very last bar.
