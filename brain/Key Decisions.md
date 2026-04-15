---
description: "Architectural and workflow decisions worth recalling across sessions — each links to its source work note"
tags:
  - brain
---

# Key Decisions

Architectural or workflow decisions worth recalling. Link to the full [[Decision Record]] when one exists.

## [[TradeBot]] — 2026-04-15

- **Trade `type` is the canonical source label** — Telegram open/close messages, dashboards, and analytics all derive the strategy label from `trade["type"]`. When adding a new strategy, always:
  1. Pick a distinct `type` string (e.g. `CHART_1H`, `KEY_LEVEL`, `BREAKOUT`, `RANGE`) and write it into the trade record.
  2. Add the mapping to `_type_labels` in BOTH close-message sites: `metals_executor.py` (~line 903) and `scalp_executor.py` (~line 1038). Unknown types now fall back to the raw type string, not `"Signal"`, so mislabels show up loudly.

- **`_is_win()` / `_trade_is_win()` is the canonical win classifier** — always import from `roadmap_tracker`. Never compare raw `trade["status"] == "WIN"` — it misses TP1/TP2/TP3 partials and trailing-SL exits. Aliased as `_trade_is_win` in `bot.py`.

- **Metals = 6 strategies (v5.8.0)** — MC (4H trend, 65% thresh), M1 (1H trend, 70% thresh), MB (breakout fallback), MK (key level bounce at $50/$1 rounds + prev day H/L), MR (range mean-reversion), MD (DCA). Crypto = 5 (SC, SR, SB, DCA, FA).

- **Legacy `execute_scalp()` / `execute_metals()` are retired** — still in the files but no live callers. Open-messages hardcode `"by Signal"`; do not re-enable without updating the label.

- **Don't lower TP/SL to chase win rate** — lowering TP/SL at fixed fees degrades net R:R (breakeven win rate climbs). Crypto 1H ATR (0.6-1.5%) also makes tight SLs get wick-stopped by noise. Metals can use tight SLs because XAU 4H ATR is ~0.3% in percent terms. Sizing does not transfer across instruments. The correct lever for "bot isn't trading" is the confidence threshold, not TP/SL.

- **Bot-idle → lower confidence threshold, not TP/SL** — when a symbol isn't firing, check bot.log first: if confidences are below threshold (e.g. 30-50% when threshold is 70%), drop the threshold by 5 (70→65). This is what unblocked both metals 4H and crypto in 2026-04-15.

- **`CONSEC_LOSS_LIMIT` scales with coin count and win rate** — 3 is too tight for crypto (4 coins × ~30% actual win rate → trips on noise). 5 is the working number. For metals (2 coins × 90%+ win rate), 3 stays fine.

## [[Guru Sys EMS]] — 2026-04-15 (v3.9.5)

- **AI model: qwen2.5:14b on M5 Pro 24 GB** — replaced llama3.1:8b. Model size constraints: 72b needs ~43 GB (won't load), 32b needs ~20 GB (risky with OS + Redis + Django running), 14b needs ~9 GB (comfortable). qwen2.5:14b chosen: fully in-memory on M5 Pro, better reasoning and Lao multilingual quality than llama3.1:8b. Delivered via Ollama — zero code change, only env var `OLLAMA_MODEL` changed.

- **Document Registry is ADMIN/COO/CEO only — permanent** — HR is explicitly excluded. This is a deliberate access policy, not an oversight. Never add HR to the `document_registry` access gate.

- **Machine path changed** — project moved from `/Users/eddie/...` to `/Users/eddiesavankham/PROJECTS CODING/employee_management_v3.3.0/`. obsidian-mind at `/Users/eddiesavankham/obsidian-mind/`. graphify graph at same project location.

## [[Guru Sys EMS]] — 2026-04-15 (v3.9.2)

- **Procurement expenses need `paid_at` set** — `mark_paid()` sets `paid_at = timezone.now()` and the dashboard query filters `paid_at__date__gte=quarter_start`. Records with `paid_at = None` are invisible to Q Expenses even if `status = 'PAID'`. Always call the service, never set `status = 'PAID'` directly.

- **Dashboard widget customisation via Sortable.js + localStorage** — each widget section has `data-widget-id` on its outermost div. The sortable wrapper `#db-sortable` contains them as direct children. Non-widget siblings (`<script>`, `<style>`) are skipped because `draggable: '.db-widget'` is explicit. Order persisted per-user in `localStorage['ems_db_order_{uid}']`. Conditional widgets (`{% if is_level7 %}` etc.) are simply absent from the DOM — the restore loop silently skips missing IDs.

- **Widget spacing normalised via CSS specificity** — individual Tailwind classes (`mt-6`, `mb-8`) on widgets create inconsistent gaps when widgets are reordered. Fix: `#db-sortable .db-widget { margin-top:0; margin-bottom:1.5rem }` — the ID+class selector wins over any single-class Tailwind utility. No HTML edits needed.

## [[Guru Sys EMS]] — 2026-04-14

- **AR uses invoices only** — removed `ContractPaymentSchedule` amounts from AR calculation. Invoices are the single source of truth for accounts receivable. Dashboard, reports, and API all query `Invoice.status IN ('ISSUED', 'OVERDUE')`.

- **Invoices ISSUED on activation** — `activate_contract()` creates invoices as `ISSUED` with `issued_date=today` (was `SCHEDULED`, invisible to AR). Incomplete schedules get `DRAFT` invoices + notification chain.

- **Payment schedules auto-generated** — `auto_generate_schedules_from_terms()` parses payment terms dropdown text into schedule entries on save. Supports: 100% upfront, 50/50, 30/40/30, Net 15/30/60, monthly installments. Custom terms = manual entry.

- **Schedule change approval** — Finance can edit payment schedules but changes require Document approval: `MANAGER → COO → CEO`. Uses existing Document approval system with `ScheduleChangeRequest` model and callback in `_dispatch_approval_callback()`. {#schedule-change-approval}

- **Contract preview iframe fix** — `@xframe_options_sameorigin` decorator on `contract_print` view. Django's `XFrameOptionsMiddleware` defaults to DENY, blocking same-origin iframes.

- **Document model is NOT too much** — 135/138 edges are INFERRED (graph over-counting). It's a clean hub-and-spoke: one generic approval container, callbacks route to 8 domain handlers. Cohesion 0.13. Alternative (per-domain approval models) would duplicate the entire chain/step/notification logic 8x. Leave it.

- **Quotation: no signed proof needed** — signing happens at contract stage, not quotation. Removed upload form from quotation detail. Quote flow: Draft → Approved → Sent to client → Create Contract or Invoice.

- **Contract: ink signing, not digital stamp** — internal approval (Manager → COO → CEO) does NOT auto-activate or apply seal. After approval, print contract, get ink signatures from both parties, scan and upload. Then Sales Manager activates. Seal+signature in print template only shows for ACTIVE/COMPLETED status.

- **Invoices ISSUED on activation, emailed 5 days before due** — `activate_contract()` creates invoices as ISSUED immediately (visible in AR). Email/print happens via `check_upcoming_invoices()` periodic task or on activation if due within 5 days.

- **Payroll: prepare day before** — deadline changed from 3 business days to 1 business day before payday.

## Full System Audit & Fixes — 2026-04-14

Comprehensive audit as experienced EMS CEO. All P0/P1/P2 fixes applied same session.

### P0 Critical (fixed)
- **Payroll daily_rate crash** — variable used but never defined for non-Level-6 employees in `payroll/services.py:253`. Added `daily_rate = base_salary / 30` before the deduction block.
- **Self-approval vulnerability** — no check that approver ≠ document author. Manager could approve own expense/leave/contract. Added block in `documents/services.py:approve_document_step()`.
- **Login brute force** — unlimited attempts on `/accounts/login/` and `/api/token/`. Added cache-based rate limiter: 5 attempts per IP+username, 5-min lockout. In `accounts/views.py`.
- **Open redirect** — `next` param not validated. Attacker could redirect to `https://evil.com` after login. Fixed with `url_has_allowed_host_and_scheme()` on all redirect paths (login + 2FA).

### P1 Serious (fixed)
- **Leave overlap** — could submit overlapping leave (Wed-Fri + Thu-Sat both approved). Added overlap check in `leave/services.py:submit_leave_request()`.
- **Negative leave balance** — no check that used days don't exceed allowance. Added balance validation for vacation/sick leave.
- **cache.clear() nuclear option** — every `activate_contract()` wiped entire cache. Replaced with targeted `_clear_financial_caches()` from `cache_signals.py`.
- **Dashboard N+1** — team widget fired 3 queries per employee (attendance, leave, tasks). Replaced with 3 bulk queries using `values_list + annotate`. 50 employees: 150+ queries → 3.
- **Dead Celery tasks** — `check_upcoming_invoices`, `check_overdue_invoices`, `check_rental_renewals` existed but never called. Created `sales/tasks.py` with `@shared_task` wrappers. Added `CELERY_BEAT_SCHEDULE` to `base.py`.

### P2 Features (added)
- **Invoice void/dispute/credit memo** — 3 new statuses (DISPUTED, VOIDED, CREDIT_ISSUED). Service functions: `void_invoice()`, `dispute_invoice()`, `issue_credit_memo()`. Full UI on invoice detail with dispute resolution. Migration `0011_invoice_void_credit.py`.
- **Payroll proration** — partial month calculation using `hire_date`/`termination_date`. Factor = worked_days / month_days. Employees not active in month are skipped entirely.

## Telegram Bot + Ollama AI Assistant — 2026-04-14

- **Ollama (local LLM) chosen as AI backend** — llama3.1:8b already installed, fully offline, no API costs, data stays on server. Same concept as Gemma but better model for 8GB RAM.
- **Telegram bot for offline notifications** — employees receive high-priority alerts in Telegram when not logged into EMS (detected via Redis heartbeat with 15-min TTL).
- **OTP-based account linking** — `/start <username>` sends code to EMS email, `/verify <code>` binds Telegram chat to user. Email acts as second factor.
- **Keyword-based intent detection** — no LLM call for classification (<1ms), falls back to GENERAL for unmatched queries. Keeps response latency low.
- **Context injection over vector RAG** — direct DB queries (LeaveBalance, PayrollRecord, etc.) filtered by `user.employee`, injected as formatted text into system prompt. Faster and more accurate than vector search for structured data.
- **SSE streaming instead of WebSocket** — `StreamingHttpResponse` with `text/event-stream` is simpler than Channels consumer for one-shot LLM streaming, avoids holding Channels connection during long generation.
- **Read-only AI** — Ollama never writes to DB, cannot trigger actions. If user asks to "submit leave", AI explains how in UI but doesn't claim to have done it.
- **Bilingual support** — system prompt instructs "if user asks in Lao, respond in Lao; if English, respond in English". Quality depends on model — llama3.1 handles English well, Lao is fair. Future: deploy qwen2.5:14b or 32b for better Lao on 16GB+ server.

- **Lao translation pipeline (2026-04-14)** — Option 2 chosen over fine-tuning or switching models. Reuses Ollama/llama3.1 for 3-pass translation: Lao→English (input) → English answer (main) → English→Lao (output). Zero extra dependencies, zero extra RAM, fully offline. Lao detected via Unicode range U+0E80–U+0EFF. Rationale: employees use Lao rarely, mostly status/rules questions — translation is simpler than full Lao fluency. See `apps/ai_assistant/translation.py`.

### Known remaining gaps (not fixed yet)
- No shift management (single global schedule)
- No overtime tracking in payroll
- No tax/statutory deduction framework (hard-coded percentage)
- No vendor/RFQ management in procurement
- No 3-way matching (PO → Receipt → Invoice)
- No concurrent edit protection (optimistic locking)
- No soft delete / GDPR compliance
- No password reset flow (self-service)
- WebSocket re-auth gap (removed user still receives messages until disconnect)
- `employees/views.py` is 1,459 lines (needs split)
- `contract_detail` POST handler has 14 elif branches (needs dispatch refactor)
