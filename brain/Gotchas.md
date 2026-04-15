---
description: "Things that have bitten before and will bite again — pitfalls, edge cases, and testing traps"
tags:
  - brain
---

# Gotchas

Things that have bitten before and will bite again.

## [[TradeBot]] — Launcher & Infra Gotchas

- **macOS quarantine blocks `.app` silently after copy/download** — apps copied from a zip or via AirDrop/sharingd get a `com.apple.quarantine` xattr. Double-clicking does nothing (or shows "can't reach server" because the script never runs). Fix: `xattr -dr com.apple.quarantine "/path/to/App.app"`. Always run this after installing any `.app` bundle. Check with `xattr -l App.app | grep quarantine`.

- **`Eddie's TradeBot.app` only opens Chrome if server is already running** — the `launch` script has two branches: (1) server up → open Chrome, (2) server down → start Terminal + exit. First double-click starts the server but Chrome never appears. Fixed 2026-04-15 by polling in the else-branch until Flask is ready, then opening Chrome. If the app stops working again, check `Contents/MacOS/launch` else-branch for Chrome open call.

- **No autostart on login — venv required** — `install_autostart.sh` creates a LaunchAgent but requires `venv/bin/python3` to exist. No venv in the repo. Without it, the server must be started manually each login. To enable autostart: `cd TRADEBOT && python3 -m venv venv && venv/bin/pip install python-binance pandas ta requests flask` then run `install_autostart.sh`.

## [[TradeBot]] — Telegram & Strategy Gotchas

- **Two-branch ternary on `trade["type"]` hides new strategies** — original close-message code used `"Chart" if type == "CHART" else "Signal"`. Any new strategy type (`CHART_1H`, `BREAKOUT`, `KEY_LEVEL`, `RANGE`, `DCA`) silently got labeled `"Signal"` in Telegram. Always use an explicit dict mapping, and make the default fall back to the raw type string so mislabels scream rather than hide.

- **`status == "WIN"` misses most wins** — TP1/TP2/TP3 partial exits write `TP1_WIN`/`TP2_WIN`/`TP3_WIN` and trailing-SL exits write `TRAIL_WIN`. Always use `_is_win()` from `roadmap_tracker` (aliased `_trade_is_win` in bot.py). Bit the startup/shutdown messages before the 2026-04-15 fix.

- **`load_roadmap()` must be called FRESH for notifications** — the module-level `roadmap = load_roadmap()` at import time goes stale. Startup/shutdown Telegram messages and the main loop must call `load_roadmap()` again to get current capital.

- **Metals open P&L must be USD, not %** — without `qty` in the formula, `(price_delta / entry) * 100` gives a percentage that doesn't match closed-trade dollar amounts. Use `price_delta * qty` to match the crypto monitor and closed-trade rows.

- **Dead signal functions still present** — `execute_scalp()` in `scalp_executor.py:334` and `execute_metals()` in `metals_executor.py:442` are no longer wired into `bot.py`, but their open-messages still say `"by Signal"`. If anyone re-enables them without updating the label, the user will see stale "by Signal" notifications again.

- **Cross-project contamination in `.claude/`** — if Claude Code runs in the wrong cwd during an EMS session (or another project), its `.claude/launch.json` and `.claude/settings.local.json` can absorb commands and configs from that project. Audit both files at the start of every session. For TradeBot, anything matching `employee_management|manage\.py|celery -A config|ollama|redis-cli|python@3\.11|localhost:8000` is contamination and must be removed.

## [[Guru Sys EMS]] — Django Gotchas

- **`seed_full_simulation` sets `status='PAID'` but leaves `paid_at=None`** — dashboard query `ProcurementRequest.filter(status='PAID', paid_at__date__gte=q_start)` returns nothing. Always call `mark_paid()` from `procurement/services.py`; it sets `paid_at` automatically. Directly setting the status field bypasses the service.

- **Sortable.js `draggable` must be explicit when mixed-children** — `Sortable.create(el, { draggable: '.db-widget' })` is required because the sortable container has non-widget children (`<script>` tags for calendar JS). Without `draggable`, Sortable treats ALL direct children as sortable, attempts to drag `<script>` elements, and breaks layout.



- **XFrameOptions DENY blocks iframes** — Django's `XFrameOptionsMiddleware` (in `MIDDLEWARE`) defaults to `X-Frame-Options: DENY`. Any view loaded in an `<iframe>` from the same site will show blank. Fix: `@xframe_options_sameorigin` decorator on the embedded view. Don't set `X_FRAME_OPTIONS = 'SAMEORIGIN'` globally — use per-view.

- **SCHEDULED invoices invisible to AR** — AR queries filter `status IN ('ISSUED', 'OVERDUE')`. Invoices with status `SCHEDULED` or `DRAFT` don't appear. If you want something in AR, it must be `ISSUED`.

- **Payment terms are plain text, not FK** — The dropdown stores the full text string (e.g., `"50% upfront, 50% on completion"`) directly in `Contract.payment_terms`. Auto-parsing in `auto_generate_schedules_from_terms()` relies on exact string matching. If dropdown labels change, parsing breaks.

- **ContractPaymentSchedule.due_date was NOT NULL** — Made nullable in migration `0010_schedule_changes.py` for incomplete schedules. Any code assuming `due_date` is always set needs a null check.

- **Cache invalidation on financial changes** — Dashboard uses `cache.set()` with 10-min TTL. After activating contracts or recording payments, call `_clear_financial_caches()` (NOT `cache.clear()` which nukes everything). Import from `common.cache_signals`.

- **Payroll daily_rate must be defined before the update_or_create block** — Level 6+ path defines it inside its own block, but the general path at line ~190 needs its own `daily_rate = base_salary / 30` before deductions start.

- **Self-approval is possible if not explicitly blocked** — Django's approval step only checks role rank, not identity. Must add `if approver == document.author: raise` before the rank check.

- **Login rate limiting uses Django cache** — if cache is Redis and Redis is down, rate limiting silently fails (no lockout). Acceptable tradeoff vs blocking all logins.

- **Payroll proration returns None** — `calculate_employee_payroll()` now returns `None` for employees not active in the pay period. Callers must handle `if record is None: continue`.

- **Invoice credit memos have negative amounts** — `issue_credit_memo()` stores `amount=-credit_amount`. AR queries summing `Invoice.amount` will automatically subtract credits. But reports filtering `amount > 0` will miss them.

- **Ollama must be running for AI chat** — llama3.1:8b is ~4.9GB, on 8GB M2 it swaps with other processes. `ollama serve` must be running. Health check endpoint `/ai/health/` polls every 30s. Cold start (model load) takes 10-20 seconds on first request.

- **Telegram webhook requires HTTPS in production** — Telegram Bot API rejects HTTP webhooks. For dev, use `run_telegram_polling` management command instead. Webhook secret token header verification prevents unauthorized webhook calls.

- **Redis must be up for online/offline detection** — If Redis is down, `is_user_online()` returns False (fail-safe: always assume offline, better to send Telegram than miss notification). NotificationConsumer wraps Redis calls in try/except to avoid breaking WebSocket connect.

- **Knowledge markdown files cached at module load** — `_load_policies()` reads all `.md` files in `apps/ai_assistant/knowledge/` once, caches in `_POLICY_TEXT` global. Changes require Django restart to pick up. For live reload, set `_POLICY_TEXT = None` or remove the cache.

- **Intent detection is keyword-based, not semantic** — "how many leave days" matches LEAVE_BALANCE, but "when can I take vacation" falls to GENERAL (no keyword match). If users phrase questions unusually, expand `INTENT_KEYWORDS` in `intents.py`.

- **Lao language support in llama3.1 is weak** — Lao responses will be functional but not fluent. For production Lao-heavy deployments, upgrade server to 16GB+ and use qwen2.5:14b/32b. Current setup works for mixed English/Lao but prefer English phrasing for accuracy.

- **Lao translation is 3x slower than English** — Lao questions trigger 3 Ollama calls (translate in, answer, translate out) vs 1 for English. Expect 15-25 second total response time for Lao vs 5-10s for English. Status indicator shows `[ກຳລັງແປ...]` during translation.

- **Lao streaming isn't real streaming** — for Lao questions, the answer can't stream token-by-token because it needs to be fully translated before display. UI appears "stuck" during the 5-15s translation phase. Show translation indicator to the user.

- **Dev cache fragmentation with LocMemCache** — `LocMemCache` is per-process. Calling `cache.clear()` from a separate Python script clears a DIFFERENT process's memory than the runserver's. Switch dev to Redis cache to avoid this. Symptoms: dashboard shows correct numbers in DB queries but UI shows stale values that don't update after wipe/reseed. Fixed in v3.9.0.

- **Seed bypassing service layer creates inconsistent state** — when seeding payroll, setting `PayrollRun.status='APPROVED'` directly leaves child `PayrollRecord.status='CALCULATED'`. The real service `on_payroll_document_approved` cascades correctly, but seed scripts skip it. When seeding workflow data, prefer calling the actual service functions OR explicitly cascade status changes.

- **Dashboard "Q Expenses = $0" can be correct** — the dashboard shows current quarter only. Early in a quarter (before month-end payroll), expenses legitimately = $0. Don't treat as a bug without checking the date.

- **Service Worker caches HTML aggressively** — the EMS PWA service worker (`static/sw-ems.js`) was caching every HTML response. If the page is loaded when DB was empty (e.g., right after a wipe), the SW serves that empty version forever. Fixed in v3.9.1: HTML is now network-only; static assets remain cache-first. To evict old SW caches when SW is updated, bump `CACHE_NAME` constant — the install handler clears prior cache versions.

- **`dashboard_api` was rank>=7, excluded COO** — fix in v3.9.1 changed to `>= 6` so both CEO (rank 7) and COO (rank 6) get the financials block. If financials key missing in API response, the JS silently keeps stale display rather than zeroing out — which masked this bug.

- **CSRF blocks form submission via headless browser tools** — Django's CSRF protection rejects POST requests submitted via `preview_click` or `preview_eval`'s `form.submit()` because the cookie/token chain breaks. To test logged-in flows: use `django.test.Client.force_login(user)` from a Python script. Browser preview is good for verifying read-only pages but not auth flows.
