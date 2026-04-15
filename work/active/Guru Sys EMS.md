---
date: 2026-04-15
description: "Guru Advertising employee management system — Django, dark UI, full business workflow (sales→contracts→invoices→AR)"
tags:
  - work-note
  - project/guru-ems
status: active
quarter: Q2-2026
version: v3.9.5
---

# Guru Sys EMS

Employee management system for **Guru Advertising Sole Co., Ltd.** (Vientiane, Laos). Full business operations platform — HR, sales pipeline, document approvals, payroll, procurement, attendance.

## Stack

- **Backend:** Django 4.2 + Django Channels (WebSocket) + Celery
- **DB:** SQLite (dev), PostgreSQL (prod)
- **Frontend:** Server-rendered templates, dark theme, Tailwind-like utility classes
- **Auth:** JWT + Session, 2FA, force-password-change middleware
- **Location:** `/Users/eddiesavankham/PROJECTS CODING/employee_management_v3.3.0/` *(migrated 2026-04-15, was `/Users/eddie/...`)*

## App Structure

| App | Purpose |
|-----|---------|
| `accounts` | Auth, login, 2FA, password change, audit logging |
| `employees` | Employee directory, dashboard, change requests, deactivation |
| `sales` | Products, clients, quotations, contracts, invoices, payment schedules |
| `documents` | Document approval system — central hub for all approval chains |
| `payroll` | Payroll runs, salary records, budgets, deductions |
| `leave` | Leave requests, balances, supervisor→HR approval |
| `attendance` | Clock in/out, holidays, disciplinary, announcements |
| `notifications` | WebSocket push + email notifications |
| `reports` | Financial dashboard, income, AR, expense reports |
| `messenger` | Real-time chat, unread counts, DMs |
| `meetings` | Meeting rooms, video calls (WebRTC), disciplinary meetings |
| `messageboard` | Department-filtered message boards |
| `procurement` | Purchase requests, multi-step approval |
| `projects` | Project management, tasks, milestones |
| `expense` | Expense claims, receipt uploads, reimbursement |

## Architecture

### Role Hierarchy
`EMPLOYEE(1) → SUPERVISOR(2) → MANAGER/HR(3) → DIRECTOR(4) → VP(5) → COO(6) → CEO(7) → ADMIN(99)`
See [[Patterns#Role Hierarchy]] for details.

### Document Approval System
Central `Document` model with `ApprovalStep` chain. Category defines the chain (e.g. `["MANAGER", "COO", "CEO"]`). Callbacks dispatch to domain handlers on approval/rejection. Used by: leave, payroll, quotations, contracts, procurement, expenses, schedule changes.

### Sales Pipeline Flow
`Quotation → Contract → Payment Schedules → Invoices → AR`
- Quotation approved → auto-create contract
- Contract activated → auto-issue invoices (ISSUED status, appears in AR immediately)
- Payment terms dropdown auto-generates schedules
- Schedule changes require [[Key Decisions#Schedule Change Approval|Finance Manager → COO → CEO approval]]

### Print Templates
Standalone HTML (no base.html). Invoice, quotation, contract formats matching real Guru Advertising letterhead. English + Lao. CEO signature + blue seal stamp on approved docs.

## Key Files

| File | Purpose |
|------|---------|
| `apps/sales/services.py` | All sales business logic — quotation/contract/invoice workflows |
| `apps/sales/views.py` | Sales views — product, client, quotation, contract, invoice CRUD |
| `apps/documents/services.py` | Approval engine — submit, approve, reject, callbacks |
| `apps/employees/views.py` | Dashboard (Level 7 financials, pipeline), employee management |
| `common/constants.py` | Role, status enums, notification types |
| `common/models.py` | `TimestampedModel` (UUID PK, created_at, updated_at) |
| `templates/sales/contract_detail.html` | Contract management UI — setup, preview, schedules, activation |

## Session History

### v3.8.3 (2026-04-14)
- Fixed contract preview iframe (XFrameOptions DENY → sameorigin)
- Fixed AR to use invoices only (removed contract schedule inflation)
- Auto-generate payment schedules from payment terms dropdown
- Invoices created as ISSUED on activation (not SCHEDULED)
- Schedule change approval workflow (Finance Manager → COO → CEO)
- Incomplete schedule detection + notifications
- Product image upload on edit, guru logo default

### Audit Fixes (2026-04-14) {#system-audit}
**P0 Critical:**
- Fixed `daily_rate` undefined in payroll (crashed for non-Level-6 employees)
- Added self-approval block in `approve_document_step()` — author cannot approve own document
- Login rate limiting: 5 attempts per IP+username, 5-min lockout
- Open redirect fix: `url_has_allowed_host_and_scheme()` on login `next` param

**P1 Serious:**
- Leave overlap check + negative balance validation in `submit_leave_request()`
- Replaced `cache.clear()` with targeted `_clear_financial_caches()` in `activate_contract()`
- Dashboard N+1 eliminated: bulk-fetch attendance/leave/tasks (3 queries instead of 3×N)
- Celery beat schedule: `check_upcoming_invoices` (daily 8am), `check_overdue_invoices` (daily 7:30am), `check_rental_renewals` (Monday 9am)

**P2 Features:**
- Invoice void/dispute/credit memo workflow (new statuses: DISPUTED, VOIDED, CREDIT_ISSUED)
- Partial month payroll proration (hire_date/termination_date aware)

### Telegram Bot + AI Assistant (2026-04-14)
**Phase 1 — Telegram bot:**
- New app `apps/telegram/` with webhook view, bot commands (/start, /verify, /status, /unlink, /help), OTP link flow (email verification)
- `TelegramLinkToken` model for OTP
- Online/offline tracking via Redis key `user_online:{user_id}` (15-min TTL, set on WebSocket connect)
- `send_notification()` extended: when type in `TELEGRAM_NOTIFICATION_TYPES` and user offline + has `telegram_chat_id`, enqueue Celery task
- Dev polling command: `python manage.py run_telegram_polling`
- Production: webhook at `/telegram/webhook/` with `X-Telegram-Bot-Api-Secret-Token` verification

**Phase 2 — Ollama AI assistant (static policies):**
- New app `apps/ai_assistant/` with `ChatSession` + `ChatMessage` models
- Knowledge files in `apps/ai_assistant/knowledge/`: general_policies, leave_policy, expense_policy, payroll_rules, approval_chains, sales_pipeline
- System prompt builder injects user context (role, department) + policy markdown
- Chat UI at `/ai/` with session sidebar, streaming messages, health indicator
- Sidebar link added under "Tools" section in base.html

**Phase 3 — Live EMS data in AI chat:**
- `intents.py` — keyword-based classification (11 intents) with <1ms detection
- `context_builders.py` — decorator-registered functions map intent → Django query → formatted text
- Intents wired: LEAVE_BALANCE, LEAVE_STATUS, EXPENSE_STATUS, PAYROLL_INFO, ATTENDANCE_SUMMARY, TASK_LIST, APPROVAL_PENDING, PROCUREMENT_STATUS, MEETING_SCHEDULE, POLICY_QUESTION, GENERAL
- Role-based data isolation: all builders filter by `user.employee` only
- Read-only guardrails: Ollama cannot write to DB, only reads via context injection
- Full `chat_stream` flow: user message → intent → data context → system prompt + data → Ollama stream → save ChatMessage with metadata

**Settings/env:**
- `OLLAMA_BASE_URL=http://localhost:11434`, `OLLAMA_MODEL=llama3.1:8b`, `OLLAMA_TIMEOUT=120`
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `TELEGRAM_WEBHOOK_URL`
- `TELEGRAM_NOTIFICATION_TYPES` list (9 types)
- `httpx>=0.27` added to requirements.txt

### AI Assistant Expansion (2026-04-14, second wave)
**More intents (6 new):**
- CONTRACT_INFO — contract summary, role-filtered
- CLIENT_INFO — active clients (Manager+ only)
- TEAM_STATUS — today's team attendance, who's late/on leave (Manager+ scoped to dept, Senior sees all)
- SALES_PIPELINE — open quotes, active contracts, AR, overdue (Manager+)
- FINANCIAL_SUMMARY — quarterly revenue/AR/expenses/profit (Senior only, Level 6+)
- DASHBOARD_SUMMARY — combined personal + team + financial summary, role-aware

**Knowledge files added (5):** onboarding.md, benefits.md, holidays.md, procurement_details.md, grievance.md

**AI in Telegram:**
- Non-command messages routed to Ollama via `handle_ai_chat()`
- Explicit `/ask <question>` command also works
- Async via Celery `process_ai_chat_task` so polling doesn't block during LLM generation
- Telegram message split for >4000 chars (Telegram limit)
- Lao translation pipeline applies in Telegram too

**Proactive AI alerts:**
- New app `apps/ai_alerts/`
- `collect_executive_metrics()` gathers AR/contracts/approvals/payroll/procurement
- `generate_executive_summary()` feeds metrics to Ollama → 200-word natural language brief
- `daily_executive_summary_task` Celery beat → 8:30 AM daily → sent to all CEO/COO via Telegram
- Falls back to raw facts if Ollama unavailable

### AI in Messenger (2026-04-14, third wave)
- **`guru_ai` system user** created via migration `messenger/0003_create_guru_ai_user`
- Auto-creates DM with Guru AI for every user on first messenger access (`apps/messenger/views.py:conversation_list`)
- Pinned to top of conversation list with 🤖 icon, "AI" badge, indigo styling
- User picker (new conversation modal) sorts Guru AI first
- `_handle_message()` in ChatConsumer detects AI conversations via `_is_ai_conversation()` query
- Triggers `generate_ai_reply_task` Celery task → runs Ollama → saves response as Message from guru_ai → broadcasts via channel layer to `chat_{conversation_id}` group
- Per-user "Messenger AI" ChatSession keeps conversation context separate from web /ai/ session
- Lao translation pipeline applies in messenger too
- **Auto-provisioning** (2026-04-14): Migration `messenger/0004_backfill_guru_ai_conversations` creates the AI DM for all existing active users. New `apps/messenger/signals.py` post_save signal auto-creates the AI DM for any new user added afterwards. `apps/messenger/apps.py` `MessengerConfig.ready()` loads signals on startup. Result: every user always has Guru AI ready to chat in their messenger, no setup required.

### Demo Simulation (2026-04-14)
Two new management commands in `apps/employees/management/commands/`:
- **`seed_demo_simulation`** — additive 60-day simulation. 8 clients (BCEL, Lao Telecom, Beerlao, etc.), 12 products (billboards, social media, web dev), 18+ quotations, 13 active contracts, 22 invoices across all statuses (PAID, ISSUED, OVERDUE, DISPUTED, VOIDED, CREDIT_ISSUED), 7 leave requests, 6 expense claims, 5 procurement requests at different stages, 5 projects with 30 tasks, 330 attendance records, 1 completed payroll run. Email backend silenced during run.
- **`wipe_business_data`** — surgical wipe. Preserves users/departments/positions/holidays/Telegram links/AI chats. Deletes all transactional data (invoices, contracts, quotations, leave, expenses, procurement, projects, tasks, attendance, payroll, documents, notifications, messenger conversations). Auto-recreates Guru AI DMs after wipe. Requires typing "wipe" to confirm (or `--yes` flag).

Use case: clean slate for production deployment. Run wipe → start adding real clients/products.

Current state after seeding: AR $105,700, 13 active contracts $149,910, payroll Mar 2026 $109,037 net.

### Full 90-day simulation (2026-04-15)
New command `seed_full_simulation` extends `seed_demo_simulation` to cover EVERY module:
- Holidays (8 Lao public holidays for 2026)
- Announcements (3 active)
- Message Board: 14 boards (general, social, dept-scoped) with 10 posts + 17 comments
- 1:1 chats: 8 conversations with realistic chat history (54 messages)
- Group chats (Sales, Engineering, Marketing) with 15 messages
- Meetings: 5 rooms (text + video), with chat history and AI-style transcripts
- Documents in approval flow at various stages (DRAFT/SUBMITTED/IN_REVIEW/APPROVED)
- 3 months of payroll runs (45 records)
- 960 attendance records over 90 days
- 336 notifications generated naturally from approval workflows

Final state: AR $88,935, 16 contracts, 31 invoices across all states, 27 conversations, 8 meetings.

Use case: showcase a system that "looks lived-in" — for demos, screenshots, browsing-as-CEO experience.

### Audit & Bug Fixes — v3.9.0 (2026-04-15)
Used Django test client to load every page as CEO and inspect rendered HTML (Chrome MCP wasn't available). Findings:

**Real bugs found and fixed:**
- Dashboard cache fragmentation — dev was using `LocMemCache` (per-process), so `cache.clear()` from external script didn't affect runserver's cache. Switched dev to Redis cache (matches prod). Fixed in `config/settings/development.py`.
- Live AJAX poll overwriting dashboard with stale numbers — root cause was the same cache fragmentation.

**Seed quality issues fixed (data, not code):**
- PayrollRecord status stayed `CALCULATED` even when PayrollRun was `APPROVED`. Real service `on_payroll_document_approved` already cascades correctly — seed bypassed it. Patched directly: `PayrollRecord.objects.filter(payroll_runs__in=runs).update(status='APPROVED')`.
- All seeded quotations went straight to `ACCEPTED`, leaving pipeline empty. Added 5 SENT quotations.

**Validated as correct (not bugs):**
- Q Expenses = $0 — correct because no payroll has run for Q2 yet (today is Apr 15, payroll runs at month-end).
- Chat detail 404 — correct security (CEO blocked from random other DMs they're not part of).

**All key pages return 200 OK** with no template errors:
- Dashboard, Sales (quotations/contracts/invoices/clients/products), Reports, Leave approvals, Expense, Procurement, Projects, Documents, Attendance, Holidays, Disciplinary, Payroll, Message Board, Meetings, AI Assistant, Notifications.

**Final dashboard renders correctly:**
| Metric | Value |
|---|---|
| Q Revenue | $22,020 |
| AR | $88,935 |
| Q Expenses | $0 (correct — no Q2 payroll yet) |
| Operating Profit | $22,020 |
| Open Quotations | 5 |
| Active Contracts | 15 |
| Outstanding Invoices | 19 |
| Overdue | 4 ($32,202.50) |

### v3.9.3 — Sidebar Collapse + Widget Collapse + Nav Arrows (2026-04-15)

**Sidebar collapse (desktop, ≥1025px):**
- Small circular toggle button (`#sb-collapse-btn`) pinned to the right edge of the sidebar at 50% height
- Click collapses sidebar from `w-72` (288px) to 56px icon-only mode; click again to expand
- Collapsed state: text labels hidden, section headers hidden, user name/role hidden, logout hidden, avatar centres
- Icon-only tooltip: `title` attribute set on each `.sidebar-link` from its span text — browser native tooltip on hover
- State persisted in `localStorage` key `ems_sb_collapsed`
- Early-init inline `<script>` applies `body.sidebar-collapsed` synchronously before first paint to prevent margin flash
- `main { transition: margin-left 0.28s }` and `aside { transition: width 0.28s }` for smooth animation

**Widget collapse (dashboard only):**
- Each `.db-widget` gets a collapse button (hover-reveal, top-right) + a title bar (shown only when collapsed)
- Click minimize → widget body hidden, title bar (`data-widget-title`) shown as 38px strip; click strip or chevron to expand
- State persisted in `localStorage` key `ems_db_wstate_{uid}` per user
- Edit (Customize) mode: all widgets temporarily uncollapsed while dragging; collapse states restored on "✓ Done"
- CSS: `.db-widget.widget-collapsed > *:not(.widget-title-bar):not(.widget-collapse-btn):not(.db-handle-bar) { display: none !important }`

**Header nav arrows:**
- Replaced static `<h1>{% block page_title %}</h1>` in top bar with three icon buttons: back (`history.back()`), forward (`history.forward()`), home (link to dashboard)
- Same style as notification bell — `w-9 h-9 rounded-xl`, gold hover tint

### v3.9.2 — Procurement Payment Proof + Dashboard Customisation (2026-04-15)

**Procurement payment proof upload:**
- Added `payment_proof` (FileField, `procurement/payment_proofs/`) and `payment_notes` (TextField) to `ProcurementRequest` model
- Migration `apps/procurement/migrations/0004_payment_proof_and_notes.py`
- `mark_paid(pr, user, payment_proof=None, payment_notes="")` service updated to accept and save both
- `request_detail.html` Finance action: "Confirm Payment Made" now expands an inline form requiring proof upload + notes. Shows payment record (paid_by, paid_at, amount, proof download) once paid.

**Q Expenses dashboard fix:**
- Root cause: `seed_full_simulation` creates PAID procurement records but leaves `paid_at = None`. Dashboard query `ProcurementRequest.filter(status='PAID', paid_at__date__gte=q_start)` skips them.
- Fix: patched existing PAID records to have realistic `paid_at` dates; created 8 new historical PAID records across Jan–Apr 2026.
- Q2 2026 result: Q Expenses now shows $3,920 (3 April records).

**Customisable dashboard (per-user drag-to-reorder):**
- All 9 widget sections in `templates/dashboard.html` wrapped with `class="db-widget"` + `data-widget-id` + `data-widget-title`
- Parent `<div id="db-sortable" data-uid="{{ user.id }}">` wraps everything (closes before Live Dashboard Updates `<script>`)
- "Customize" button in header — enters edit mode; shows gold dot-grip handle bars (border-bottom only, no outer box)
- Sortable.js 1.15.3 from CDN (lazy-loaded first time only), `draggable: '.db-widget'` (leaves `<script>` siblings in place)
- Order saved to `localStorage` key `ems_db_order_{uid}` on "✓ Done"
- Sticky "✓ Done" button (fixed bottom-right) so user doesn't scroll back up
- Order restored on page load via `container.appendChild()` reordering
- CSS normalises widget spacing: `#db-sortable .db-widget { margin-top: 0; margin-bottom: 1.5rem }` — overrides per-widget `mt-6`/`mb-8` inconsistencies

### v3.9.1 — Stale Cache Fix (2026-04-15)
**Real bug found via user observation:** dashboard showed $162K briefly then dropped to $0. Two root causes identified:

1. **Service Worker caching HTML** — `static/sw-ems.js` was caching every HTML page response. After the wipe (when DB was empty), it cached an EMPTY-numbers dashboard. Even after reseed, the SW served the stale cached HTML. Fix: bumped cache version `ems-v2` → `ems-v3-no-html-cache`, removed HTML caching entirely (network-only now). Static assets still cache-first.

2. **`dashboard_api` excluded COO from financials** — `if user_rank >= 7:` only let CEO (rank 7) see financials. COO (rank 6) got a response with no `financials` key → JS silently kept stale display. Fixed to `>= 6`.

**Action required for users:** hard refresh (Cmd+Shift+R) once to evict the old SW cache. After that, every page load fetches fresh HTML.

### v3.9.4 — Payroll Visibility, Document Registry, Humanize, Expense Nav (2026-04-15)

**Payroll visibility fix (critical):**
- `seed_full_simulation` was setting `PayrollRun.status='APPROVED'` — INVALID. PayrollRun only has RUNNING/COMPLETED/FAILED. Records stayed `CALCULATED`, invisible to reports.
- Fixed 4 report query sites: `status='APPROVED'` → `status__in=['APPROVED','PAID']` in `apps/reports/views.py` (~lines 30, 80) and `apps/employees/views.py` (2 places, quarterly payroll widget).
- Dashboard now falls back to last completed run with "(last run)" label if no current-month payroll.

**Document Registry (new page):**
- URL: `/documents/registry/` — name: `documents:document_registry`
- Access: ADMIN / COO / CEO only (HR explicitly excluded — 403 otherwise). This rule is permanent.
- Two tabs: Pending (urgency bar, step dots, Review button) + Archive (dept→category grouped, collapsible)
- Files: `apps/documents/views.py` → `document_registry()`, `apps/documents/urls.py`, `templates/documents/registry.html`
- Sidebar link in `base.html` — same role guard

**Comma separators everywhere:**
- Added `'django.contrib.humanize'` to `INSTALLED_APPS`
- Added as template builtin — all templates use `|intcomma` without `{% load humanize %}`
- Rule: all currency → `|floatformat:2|intcomma`, no exceptions

**Expense report navigation:**
- Quarterly view: Q1–Q4 sub-selector + year ← → arrows
- Monthly view: Jan–Dec explicit buttons + year ← → arrows
- `quarter` and `month` passed to template context as strings

**Widget overlap fix:**
- CSS in `templates/dashboard.html`: `#db-sortable .db-widget > *:first-child { padding-right: 30px }` — prevents collapse button overlapping header text

### v3.9.5 — Machine Migration + AI Model Swap (2026-04-15)

**Machine migration (old: `/Users/eddie/`, new: `/Users/eddiesavankham/`):**
- Extracted project from `EMS_Session_Handoff_2026-04-15.zip` to `~/PROJECTS CODING/employee_management_v3.3.0/`
- `brew install python@3.11 redis` (machine had python@3.14 but project requires 3.11)
- Created `.venv` with python3.11, installed all requirements from `requirements.txt`
- `manage.py migrate` — no new migrations to apply (pre-existing unapplied model warnings in expense/meetings/messenger/notifications/sales — pre-existing, not addressed)
- `manage.py collectstatic` — 169 files copied
- `manage.py check` — 0 issues
- `brew services start redis` — running
- Dev server confirmed: `http://localhost:8000` → HTTP 302 → `/accounts/login/` ✓
- Skipped setup.sh step 12 (claude_config.zip unzip) — would have overwritten current `~/.claude/` config

**AI model swap: llama3.1:8b → qwen2.5:14b:**
- Reason: user requested Qwen for better reasoning and multilingual (Lao) quality
- Investigation: `/Applications/Qwen.app` is an Electron desktop UI (not an API server) — no local endpoint
- Decision: use Ollama as runtime, pull `qwen2.5:14b` (M5 Pro 24GB constraint — see Key Decisions)
- `brew install ollama && brew services start ollama && ollama pull qwen2.5:14b`
- Updated `.env`: `OLLAMA_MODEL=qwen2.5:14b`
- Updated fallback defaults in: `config/settings/base.py`, `apps/ai_assistant/services.py`, `apps/ai_assistant/translation.py`, `apps/ai_alerts/services.py`
- No API code changes needed — app already speaks Ollama's `/api/chat` endpoint

## Knowledge Graph

A graphify map of the entire codebase lives at:
`/Users/eddie/PROJECTS CODING/employee_management_v3.3.0/graphify-out/`

| Output | Purpose |
|--------|---------|
| `graph.json` | Persistent graph — 1,121 nodes, 4,842 edges, 76 communities. Query with `/graphify query "..."` |
| `graph.html` | Interactive browser visualization — open directly |
| `obsidian/` | 1,197-note Obsidian vault — open as separate vault for graph view |
| `GRAPH_REPORT.md` | Full audit: god nodes, communities, surprising connections |

### God Nodes (most connected)
1. **Document** (138 edges) — approval engine hub, bridges 8+ communities
2. **DocumentStatus** (124) — status enum used everywhere
3. **Role** (120) — permission layer across all apps
4. **Employee** (116) — core entity
5. **Invoice** (79) — financial pipeline key
6. **Contract** (76) — sales pipeline anchor

### Key Communities (76 total)
| # | Label | Cohesion | Nodes |
|---|-------|----------|-------|
| 0 | Django Admin Layer | 0.04 | 81 |
| 1 | User Auth & Accounts | 0.03 | 68 |
| 2 | Sales Pipeline (Contracts/Invoices) | 0.13 | 91 |
| 3 | Messenger & Chat | 0.06 | 57 |
| 4 | Attendance & Payroll | 0.08 | 70 |
| 5 | Document Approval Engine | 0.13 | 69 |
| 6 | Employee Management & Requests | 0.09 | 48 |
| 7 | Business Logic Services | — | — |
| 8 | Projects & Tasks | — | — |
| 9 | Message Board & Announcements | — | — |
| 11 | Meeting Rooms & Video | — | — |

### Bridge Insights
- `Document` model is the central hub connecting Sales, Payroll, Leave, Procurement, Expense, Contracts, Schedule Changes, and Holidays through `_dispatch_approval_callback()`
- `Role` enum bridges Attendance, Admin, Auth, Sales, Documents, Employees, Services, and Message Board
- `TimestampedModel` is the structural base connecting every community (UUID PK + timestamps)

### How to Query
```bash
cd "/Users/eddie/PROJECTS CODING/employee_management_v3.3.0"
/graphify query "how does the approval chain work"
/graphify path "Invoice" "Dashboard"
/graphify explain "ContractPaymentSchedule"
/graphify --update   # after code changes
```

## Related

- [[Key Decisions]] — architectural decisions made this session
- [[Patterns]] — recurring Django patterns in this codebase
- [[Gotchas]] — pitfalls encountered
