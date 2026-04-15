---
description: "TradeBot — Claude Crypto + Metals trading bot (v5.8.0). Active work note."
tags:
  - work
  - active
  - tradebot
---

# TradeBot

**Path:** `/Users/eddie/PROJECTS CODING/TRADEBOT/`
**Version:** v5.8.0
**Mode:** DRY_RUN (as of 2026-04-15)
**Scope:** crypto (BTC/ETH/SOL/XRP, 1H) + metals (XAU/XAG, 4H + 1H)

## Architecture

- `bot.py` — main loop, 60s tick, orchestrates all cycles
- `scalp_executor.py` — crypto 1H chart trades (run_chart_cycle)
- `metals_executor.py` — metals 4H + 1H cycles, DCA, trailing, anti-liq
- `range_executor.py` — crypto + metals range trading (mean-reversion on BB)
- `chart_analysis.py` — indicator stack, trend, breakout, range, key level detection
- `funding_arb.py` — funding-rate arbitrage
- `roadmap_tracker.py` — $1M milestone tracker, `_is_win()` win classification
- `dashboard.py` — Flask dashboard on localhost:5002
- `messenger.py` — Telegram send/poll
- `win_tracker.py` — win/loss counters
- `config.py` — ALL settings live here

## Data files (JSON)
- `trades.json` — crypto trades
- `metals_trades.json` — metals trades
- `roadmap.json` — crypto roadmap state
- `metals_roadmap.json` — metals roadmap state
- `last_prices.json` — live prices for dashboard
- `intel_log.json` — market intel events
- `signals_log.json`, `metals_signals.json` — signal history
- `win_tracker.json` — W/L counters

## Current Strategies (v5.8.0)

### Crypto
| ID | Strategy | TF | Trigger |
|----|----------|-----|---------|
| SC | Chart Trend | 1H | conf ≥ 70%, 15-min cycle |
| SR | Range | 1H | ADX < 20, BB width < 3%, RSI extremes |
| SB | Breakout | 1H | BB squeeze + vol > 1.5x + ADX rising |
| DCA | DCA-at-support | 1H | Pullback to EMA21 in open 75%+ trade |
| FA | Funding arb | — | \|rate\| > 0.05% |

### Metals (6 strategies — v5.8.0)
| ID | Strategy | TF | Trigger |
|----|----------|-----|---------|
| MC | 4H Trend | 4H | conf ≥ 65%, 60-min cycle |
| M1 | 1H Trend | 1H | conf ≥ 70%, 15-min cycle, multi-TF (Daily+4H+1H) |
| MB | Breakout | 1H | BB squeeze + vol + ADX — fallback in 1H cycle |
| MK | Key Level | 1H | Round $50 (XAU) / $1 (XAG) + prev day H/L + RSI confirm |
| MR | Range | 1H | Same as SR, metals sizing, 0.5% risk |
| MD | DCA | 4H/1H | Pullback to EMA21 in 75%+ open trade |

## Key Config Constants (config.py)

- `DRY_RUN = True` — keep true until 5 days of testing
- `CHART_MIN_CONFIDENCE = 70` (crypto 1H)
- `METALS_CHART_MIN_CONFIDENCE = 65` (metals 4H)
- `METALS_1H_MIN_CONFIDENCE = 70` (metals 1H)
- `GLOBAL_MAX_OPEN_TRADES = 8` — hard cap across all strategies
- `METALS_CAPITAL = 10000.0`, `METALS_RESERVE_PCT = 0.20`
- XAU: 5x leverage, 50% alloc, 0.6% TP, 0.25% SL
- XAG: 3x leverage, 30% alloc, 0.7% TP, 0.30% SL
- Trailing: +0.6%/0.25% crypto, +0.3%/0.15% metals
- Key level round: XAU = $50, XAG = $1

## Recent Sessions

### 2026-04-15 — Crypto Threshold Loosened (70→65, 3→5)
**Trigger:** User asked whether to lower crypto TP/SL % to match metals for higher win rate. Pulled actual trade data to ground the answer:

| | Crypto | Metals (new 1H) |
|---|---|---|
| Closed trades | 7 | 15 |
| Win rate | **28.6%** | **93.3%** |
| Avg win / loss | $18 / -$30 | $0.78 / -$1.17 |
| Actual R:R | 0.61 | 0.66 |
| Net P&L | -$113.63 | +$9.72 |

Bot log showed crypto idle because confidences were 30-53% (below 70% threshold). Not a TP/SL issue.

**Decision:** Keep crypto TP/SL as-is; loosen threshold and consec guard instead.

- `CHART_MIN_CONFIDENCE`: 70 → **65** (same reasoning as the metals 4H drop earlier today)
- `CONSEC_LOSS_LIMIT`: 3 → **5** (at 29% win rate with 4 coins, 3 tripped on noise)

**Reasoning recorded:**
- Lowering TP/SL does NOT improve expectancy. At round-trip fee of 0.10%, TP 0.5%/SL 0.25% gives net R:R 1.14 (breakeven win rate 47%). Current TP 1.0%/SL 0.5% gives net R:R 1.5 (breakeven 40%). Tighter SLs also sit inside crypto 1H ATR (0.6-1.5%) and get wick-stopped. Metals can use tight SLs because XAU 4H ATR is ~0.3% — metals moves less in % terms. Cannot copy sizing across instruments.
- 29% crypto win rate is below the 40% breakeven — the real problem, not threshold or TP/SL. Worth investigating MTF alignment logic and whether ADX is checked before trend entries.

**Files changed:** [config.py:55-58](file:///Users/eddie/PROJECTS%20CODING/TRADEBOT/config.py) — `CHART_MIN_CONFIDENCE = 65`, new `CONSEC_LOSS_LIMIT = 5`. Both picked up by `_reload_config()` regex in scalp_executor.py and also by direct `from config import` (after restart).

Bot restarted (PID 39097 → 46073) to pick up the import-time config values.

### 2026-04-15 — EMS Contamination Scrubbed from `.claude/`
**Found:** `.claude/launch.json` and `.claude/settings.local.json` inside TRADEBOT folder had EMS-specific entries.

- `launch.json`: all 4 configs (django, celery-worker, celery-beat, telegram-polling) pointed at `employee_management_v3.3.0`. Replaced with a single TradeBot dashboard config (Flask on :5002).
- `settings.local.json`: ~30 EMS-only Bash allow-entries (`manage.py runserver/migrate/seed_*`, `celery -A config worker`, `redis-cli ping/flushall`, `ollama list/serve`, `python@3.11 manage.py ...`, `http://localhost:8000/...`, `employee_management_v*.zip`, EMS telegram bot token `8798338933`). Kept only TradeBot-relevant entries (dashboard on :5002, bot/dashboard py_compile/pkill, TradeBot telegram bot token `8663846335`, build_installer.sh, graphify).

**Rule learned:** When starting a TradeBot session, if Claude Code was recently used in EMS from the TRADEBOT directory (wrong cwd), its `.claude/` files can absorb EMS permissions and launch configs. Audit `.claude/` at session start if anything looks off.

Verification command that should stay clean:
```bash
grep -irlE "employee_management|Guru Sys|\bEMS\b|manage\.py|celery -A config|ollama (list|serve)|redis-cli|python@3\.11" \
  /Users/eddie/PROJECTS\ CODING/TRADEBOT
# → should return nothing
```

### 2026-04-15 — Close-Message Source-Label Fix
**Bug:** User received a Telegram WIN notification for XAU labeled `(Signal)` even though the bot is no longer using the legacy signal-based strategy. The winning trade was `type=CHART_1H` from the new 1H cycle.

**Root cause:** Both close-message builders used a two-branch ternary that only recognized the legacy `"CHART"` type; every other type (`CHART_1H`, `BREAKOUT`, `KEY_LEVEL`, `RANGE`, `DCA`) fell into the `else` branch and was labeled `"Signal"`:
```python
_src = "Chart" if trade.get("type") == "CHART" else "Signal"
```

**Fix:** Replaced with a full type→label dict in both files:
- [metals_executor.py:903](file:///Users/eddie/PROJECTS%20CODING/TRADEBOT/metals_executor.py) — dict now maps `CHART`→"Chart 4H", `CHART_1H`→"Chart 1H", `BREAKOUT`, `KEY_LEVEL`, `RANGE`, `DCA`, and keeps `"METALS"`→"Signal" for truly legacy records only. Unknown types fall back to the raw type string (so new types show up visibly rather than silently mislabeling).
- [scalp_executor.py:1038](file:///Users/eddie/PROJECTS%20CODING/TRADEBOT/scalp_executor.py) — same treatment, plus `FUNDING`→"Funding Arb" and `SCALP`→"Signal" for legacy.

**Dead code noted but NOT removed this session:**
- `execute_metals()` (metals_executor.py:442) — only called by `run_metals_cycle()` which is no longer invoked from bot.py. Its open-message still hardcodes `"by Signal"`.
- `execute_scalp()` (scalp_executor.py:334) — zero callers. Also says `"by Signal"`.
- `run_metals_cycle()` (metals_executor.py:923) — not imported by bot.py. Dead.

Bot restarted (old PID 33796 → new PID 39097) to pick up the fix.

### 2026-04-15 — Metals Strategy Upgrade
Full plan implemented (was in [`~/.claude/plans/hazy-tumbling-zephyr.md`](file:///Users/eddie/.claude/plans/hazy-tumbling-zephyr.md)):
- Added 1H metals cycle with Trend → Breakout → Key Level fallback chain (`run_metals_1h_cycle` in metals_executor.py:1552)
- Added `detect_metals_key_level()` — round-number + prev day H/L bounce with RSI confirm (chart_analysis.py:529)
- Added `run_metals_range_cycle()` — metals range trading, 0.5% risk, own sizing (range_executor.py:474)
- Lowered 4H metals threshold: 70% → 65%
- Dashboard Metals Settings shows all 6 strategies with badges
- Bot wired both new cycles into 15-min tick (bot.py:256-278)

### 2026-04-15 — Earlier fixes (previous session)
- `bot.py` startup/shutdown Telegram messages now use `_trade_is_win()` helper (was `status == "WIN"`, missed TP1/TP2/TP3 and trailing-SL wins)
- Startup message calls `load_roadmap()` fresh instead of stale module cache
- `dashboard.py` metals open-trade P&L now shows `$USD` using `(price_delta × qty)` instead of `%` — matches crypto monitor

## Standing Reminders

- TradeBot sessions use ONLY TradeBot memory from obsidian-mind. Ignore Guru Sys EMS and any other project notes (user rule, 2026-04-15).
- Always preserve `DRY_RUN = True` unless user explicitly flips it.
- When editing config.py, NEVER commit or share — contains real API keys.
- Dashboard runs on port 5002, bot writes PID to `bot.pid`.
- Anti-liq rule: if `sl_pct >= liq_pct * 0.80`, clamp SL to that — don't skip the trade.
- `_is_win()` (roadmap_tracker) is the canonical win classifier — includes TP1/TP2/TP3 and trailing exits. Never compare raw `status == "WIN"`.

### 2026-04-15 — App Launcher Fix (Eddie's TradeBot.app)

**Issue:** Double-clicking `Eddie's TradeBot.app` (Desktop shortcut) opened Terminal but Chrome never appeared. User saw "can't reach server" when opening Chrome manually.

**Root cause:** `Contents/MacOS/launch` script had two branches:
- If `localhost:5002` is already up → open Chrome ✓
- If NOT up → run `Start Bot.command` in Terminal, sleep 4s, minimize Terminal, **exit** — Chrome never opened ✗

The server was never set to auto-start on login (no LaunchAgent plist exists; `install_autostart.sh` requires a venv which doesn't exist). So the first double-click always hit the else-branch and Chrome was never opened.

**Fix:** Patched `Contents/MacOS/launch` else-branch to poll `localhost:5002` every 2s (up to 20s) after starting the server, then open Chrome once Flask is ready. Updated both copies: Desktop .app and `/tmp/tradebot_graphify/.../desktop-items/`.

**Note:** Graphify knowledge graph built for TradeBot codebase on 2026-04-15. Graph at `/tmp/tradebot_graphify/TradeBot_Migration_2026-04-15/graphify-out/` (493 nodes, 1066 edges, 26 communities). `bot.run()` is the god node (46 edges).

## Open Questions / Next Steps

- Monitor 2-3 days of 1H cycle running in DRY_RUN — expect 3-8 metals trades/week
- Verify `[METALS 1H]`, `[METALS RANGE]`, `[METALS BREAKOUT]`, `[METALS KEY]` entries appearing in bot.log
- Check `metals_trades.json` for new `type` values: `CHART_1H`, `BREAKOUT`, `KEY_LEVEL`, `RANGE`
- Consider setting up autostart via LaunchAgent (requires creating venv first: `python3 -m venv venv && venv/bin/pip install python-binance pandas ta requests flask`)
