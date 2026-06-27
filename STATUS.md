# SMC System — Session Status

**Last updated:** 2026-06-27
**Last commit:** c0c16eb — Fix NY open kill zone

---

## What has been built (all 8 phases complete)

| Phase | What it does | Key file(s) |
|---|---|---|
| 1 — HTF Bias | H4 BOS detection as directional anchor. Rejects M15 setups that oppose the H4 trend. | `core/htf_engine.py` |
| 2 — Order Block | Identifies the last opposing candle before an impulsive move as the institutional entry zone. | `strategy/structure_detector.py` → `identify_order_block()` |
| 3 — Liquidity Pool | Classifies swept levels as single_swing / double_top / triple_top / session_high etc. | `strategy/liquidity_detector.py` |
| 4 — Kill Zone | Restricts setups to London open, NY open, London close. Hard filter currently OFF. | `core/sessions.py` → `is_kill_zone()` |
| 5 — Premium/Discount | Allows longs only in discount zone, shorts only in premium (below/above H4 midpoint). | `core/htf_engine.py` → `get_zone()` |
| 6 — Claude Prompt v3 | Replaced single confidence score with 7-criterion SMC checklist. | `ai/prompt_builder.py`, `ai/text_reviewer.py`, `ai/prompt_versions/` |
| 7 — Confluence Scorer | Weighted score from all mechanical + AI signals. Replaces binary AI gate. | `strategy/confluence_scorer.py` |
| 8 — Counterfactual Tracker | Monitors every skipped setup to measure the cost of each filter. 6 self-learning reports. | `journal/counterfactual_tracker.py`, `journal/reports.py` |

---

## Bugs fixed during development

| Bug | Fix | Commit |
|---|---|---|
| NY open kill zone was 13:30–15:30 Oslo (7:30 AM ET, pre-market) | Corrected to 15:30–17:30 Oslo (9:30 AM ET) | c0c16eb |
| MT5/MCP import blocked backtesting on Linux VPS | Lazy import — only loads when `--data-dir` is not provided | b73d4df |
| XAUUSD/NAS100 prices 100× too large from cTrader | Fixed divisor to always use 10^5 regardless of instrument digits | b73d4df |
| Duplicate `prompt_version` column in `ai_reviews` schema | Removed duplicate | f024c5a |

---

## Backtest results (mechanical filters only, no AI)

**90 days of cTrader demo data (CEST timezone, May 2026)**

### All filters OFF (no HTF, no confluence)
| Symbol | Setups | Win Rate | Total R |
|---|---|---|---|
| EURUSD | 339 | 21.7% | -44 R |
| GBPUSD | 44 | ~28% | flat |
| XAUUSD | 356 | 25.6% | +9 R |
| NAS100 | 333 | 29.0% | +53 R |

### HTF bias only (Phase 1)
| Symbol | Setups | Win Rate | Total R |
|---|---|---|---|
| EURUSD | 170 | 20.8% | -28 R |
| GBPUSD | 170 | 28.8% | +26 R |
| XAUUSD | 167 | 27.1% | +14 R |
| NAS100 | 145 | 37.2% | +71 R |

### All phases active (Phases 1–7, mechanical only, fixed kill zone)
| Symbol | Setups | Win Rate | Total R |
|---|---|---|---|
| EURUSD | 27 | 11.1% | -3 R |
| GBPUSD | 29 | 20.0% | 0 R |
| XAUUSD | 25 | 33.3% | +2 R |
| NAS100 | 28 | 50.0% | +17 R |

### Skip reason distribution (all phases, 90 days, all 4 symbols combined)
| Reason | Count | % | Notes |
|---|---|---|---|
| SKIP_HTF_BIAS_CONFLICT | 12,427 | 51.9% | Biggest filter — H4 says opposite direction |
| SKIP_NO_SWEEP | 9,272 | 38.7% | Most bars are not sweep candles — expected |
| SKIP_LEVEL_ALREADY_SWEPT | 703 | 2.9% | Level used up |
| SKIP_SWEEP_CLOSED_BEYOND_LEVEL | 617 | 2.6% | Close didn't get back inside level |
| SKIP_CONFLUENCE_SCORE_TOO_LOW | 443 | 1.9% | Near-misses — most important for counterfactual data |
| SKIP_WRONG_CANDLE_COLOUR | 250 | 1.0% | |
| **PASSED** | **109** | **0.46%** | Made it through all mechanical filters |

---

## What has NOT been done yet

### 1. AI-filtered backtest — THE MOST IMPORTANT NEXT STEP
The text reviewer (`--use-text-ai`) has never been run against the full dataset.
This requires Anthropic API credit. It is the missing comparison point for Phases 6 and 7.

**Command to run first after returning:**
```bash
source /etc/environment
PYTHONPATH=/path/to/SMC/mt5_rectangle_ai python3 \
  mt5_rectangle_ai/backtesting/mechanical_backtest.py \
  --data-dir mt5_rectangle_ai/data/historical \
  --symbol EURUSD --days 90 --use-text-ai

# Repeat for GBPUSD XAUUSD NAS100
```

Compare results against the "all phases, mechanical only" baseline above.
Expected: fewer setups, hopefully higher win rate — if not, the prompt needs revision.

### 2. Hard-filter decisions pending data
These filters are currently `hard_filter: false` — they log but don't reject:
- Kill zone filter (Phase 4) — run Report 4 first to see inside vs outside win rate
- Premium/discount filter (Phase 5) — run Report 2 first to see zone win rate breakdown

Do NOT flip to `hard_filter: true` without data from the live/paper trading journal.

### 3. Per-symbol kill zone times
Currently one global window for all symbols.
Plan: per-symbol times once Report 4 has 50+ trades per symbol.
See `project_kill_zone_roadmap` in memory.

### 4. Live/paper trading daemon
`main.py` only initialises the database. The daemon loop (continuous scan + execution)
has not been built. This is the next major build phase after the AI backtest validates
the prompt.

### 5. Self-learning loops (post 50+ live trades)
- Loop 1: Prompt evolution (every 4 weeks, compare Report 6)
- Loop 2: RAG — inject 3 similar historical setups into prompt
- Loop 3: ML — retune confluence weights from Report 2 distribution
- Loop 4: RL — parameter sensitivity from 200+ trades

---

## Config state (config.yaml key settings)

```yaml
kill_zones:
  new_york_open: "15:30–17:30"   # FIXED — was wrong (13:30)
  hard_filter: false              # logging only, not enforcing

premium_discount:
  hard_filter: false              # logging only, not enforcing

confluence:
  min_score: 40                   # threshold not yet data-validated

ai:
  prompt_version: "v3_smc_checklist"
  min_confluence_count: 5         # out of 7 criteria
  require_would_trade: true
```

---

## Data that is NOT in git

These must be re-fetched/re-generated on a new machine:
- `data/historical/` — cTrader candle CSVs (run `fetch_historical_ctrader.py`)
- `data/journal.sqlite` — live/paper trade journal (fresh DB on new machine)
- `data/reports/backtests/` — backtest output CSVs/JSONs (re-run backtest)
- `data/screenshots/` — chart screenshots (re-generated during live trading)

See `INSTALL.md` for the full setup procedure.

---

## Credentials needed on new machine

All stored as environment variables in `/etc/environment`:

| Variable | Purpose |
|---|---|
| `CTRADER_CLIENT_ID` | cTrader Open API app ID |
| `CTRADER_CLIENT_SECRET` | cTrader Open API app secret |
| `CTRADER_ACCOUNT_ID` | Demo account ID |
| `CTRADER_ACCESS_TOKEN` | OAuth access token (30-day TTL — renew if expired) |
| `ANTHROPIC_API_KEY` | Claude API key for AI filter |
