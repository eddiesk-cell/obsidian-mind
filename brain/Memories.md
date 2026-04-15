---
description: "Index of memory topics — key decisions, patterns, gotchas, people context"
tags:
  - brain
  - index
---

# Memories

Persistent context and knowledge retained across sessions. Each topic lives in its own note — follow the links.

- [[Key Decisions]] — architectural and workflow decisions worth recalling
- [[Patterns]] — recurring patterns and conventions discovered across work
- [[Gotchas]] — things that have bitten before and will bite again
- [[People & Context]] — org structure, teams, review history, dynamics
- [[North Star]] — living goals document, read at session start
- [[Skills]] — custom slash commands and workflows

## Standing Rules
- **Update memory after EVERY fix** — any time we fix a bug, ship a feature, change a config, or make a decision, write it to the relevant project work note AND update Key Decisions / Patterns / Gotchas / Memories.md as appropriate. Do not batch — update as soon as the fix is verified. Confirmed by user on 2026-04-15.
- **Project memory is STRICTLY SCOPED** — obsidian-mind holds memory for multiple projects (EMS, TradeBot, and others). Each session must use ONLY the memory relevant to the active project. Do not surface decisions, patterns, gotchas, or references from other projects. Confirmed by user on 2026-04-15.
  - **TradeBot sessions** (`PROJECTS CODING/TRADEBOT/`) → read/write only [[TradeBot]] and its entries in Key Decisions / Patterns / Gotchas. Ignore EMS, Guru Sys EMS, and any unrelated notes.
  - **EMS sessions** (`employee_management_v3.3.0/`) → read/write only [[Guru Sys EMS]] and its entries. Ignore TradeBot and unrelated notes.
  - The brain notes (Key Decisions, Patterns, Gotchas) are organized by project heading — when loading context, jump to the section for the active project only.
- **Always update obsidian-mind** at end of every EMS session — Key Decisions, Patterns, Gotchas, Guru Sys EMS work note
- **Always update the app** — zip/export the latest version after changes
- **Always update the installer** — if deployment-related changes were made
- **Always bump EMS_VERSION** in `config/settings/base.py` after meaningful changes (semver: PATCH for fixes, MINOR for features, MAJOR for breaking)
- **Graphify-first navigation** — before reading source code, query the knowledge graph. Commands in order of preference:
  - `/graphify query "how does X work"` — broad context via BFS
  - `/graphify path "ModelA" "ModelB"` — trace shortest connection between two concepts
  - `/graphify explain "NodeName"` — full context for a single entity
  - `/graphify --update` — refresh graph after code changes
  - Only fall back to Read/Grep after the graph view is understood. This keeps the mental model in sync with the architecture, not individual lines.

## Recent Context

- 2026-04-15: **v3.9.5 shipped** — machine migration to `/Users/eddiesavankham/` complete (python3.11 venv, redis, collectstatic, check all green). AI model swapped from llama3.1:8b → qwen2.5:14b via Ollama (M5 Pro 24GB; 14b=9GB fits comfortably; 72b=43GB won't load; 32b=20GB risky). Updated `.env`, `base.py`, `services.py`, `translation.py`, `ai_alerts/services.py`. See [[Guru Sys EMS#v3.9.5]].
- 2026-04-15: **v3.9.4 shipped** — payroll visibility fix (4 query sites), Document Registry page (ADMIN/COO/CEO only — HR excluded permanently), humanize intcomma as template builtin, expense report Q/M navigation, widget overlap CSS fix. See [[Guru Sys EMS#v3.9.4]].

- 2026-04-15: **Memory scope rule confirmed** — TradeBot sessions use only [[TradeBot]] memory; EMS sessions use only [[Guru Sys EMS]] memory. Brain notes (Key Decisions/Patterns/Gotchas) are organized by project heading. See Standing Rules above.
- 2026-04-15: **TradeBot metals multi-strategy upgrade shipped** (v5.8.0) — 1H metals cycle, key-level bounce, metals range trading, threshold 70→65. See [[TradeBot#2026-04-15 — Metals Strategy Upgrade]].
- 2026-04-15: **TradeBot close-message label bug fixed** — close notifications were labeling all non-`CHART` trade types as "(Signal)". Replaced the two-branch ternary with a full type→label dict in both `metals_executor.py:903` and `scalp_executor.py:1038`. See [[TradeBot#2026-04-15 — Close-Message Source-Label Fix]].
- 2026-04-15: **EMS contamination scrubbed from TradeBot `.claude/`** — `launch.json` had 4 Django/Celery/EMS configs; `settings.local.json` had ~30 EMS-only Bash allow-entries (`manage.py`, `celery`, `redis-cli`, `ollama`, `python@3.11`, port 8000, EMS telegram token). Both rewritten to TradeBot-only content. New Gotcha added about auditing `.claude/` at session start. See [[TradeBot#2026-04-15 — EMS Contamination Scrubbed from .claude/]].
- 2026-04-15: **Crypto threshold loosened** — `CHART_MIN_CONFIDENCE` 70→65, new `CONSEC_LOSS_LIMIT = 5` (was hardcoded default 3). Data-grounded decision: crypto actual 29% win rate, idle because confidences 30-53% < 70 threshold. Declined to lower TP/SL — math on fees and ATR doesn't work for tighter stops on volatile crypto. See [[TradeBot#2026-04-15 — Crypto Threshold Loosened]] and [[Key Decisions#TradeBot — 2026-04-15]] for full reasoning.


- 2026-04-14: Deep session on [[Guru Sys EMS]] — fixed AR calculation, invoice auto-issuance, payment schedule auto-generation, schedule change approval workflow, contract preview iframe, product image upload. See [[Key Decisions]], [[Patterns]], [[Gotchas]] for details.
- 2026-04-14: **Graphify knowledge graph built** for EMS codebase — 1,121 nodes, 4,842 edges, 76 communities. Stored at `/Users/eddie/PROJECTS CODING/employee_management_v3.3.0/graphify-out/`. Use `/graphify query` or `/graphify path` to navigate. God nodes: Document(138), Role(120), Employee(116), Invoice(79), Contract(76). See [[Guru Sys EMS#Knowledge Graph]] for full map.
- 2026-04-14: **Full system audit + 10 fixes applied** — 4 P0 critical (payroll crash, self-approval, brute force, open redirect), 4 P1 serious (leave validation, cache fix, N+1 elimination, Celery beat), 2 P2 features (invoice void/dispute/credit, payroll proration). See [[Key Decisions#Full System Audit & Fixes — 2026-04-14]] for complete list + remaining gaps.
- 2026-04-14: **Telegram bot + Ollama AI assistant built** (3 phases) — Telegram for offline notifications with OTP account linking, Ollama llama3.1:8b local AI chat with streaming SSE, 11 intent-detected live data builders (leave/payroll/tasks/approvals etc.), knowledge markdown policies, role-based data isolation, read-only guardrays. Two new apps: `apps/telegram/`, `apps/ai_assistant/`. AI chat at `/ai/`. See [[Guru Sys EMS#Telegram Bot + AI Assistant]] for details.
- 2026-04-14: **AI assistant expansion** — 6 new intents (contracts, clients, team status, sales pipeline, financial summary, dashboard summary), 5 new knowledge files (onboarding, benefits, holidays, procurement details, grievance). AI now accessible via Telegram (just type a question). Daily executive summary at 8:30 AM via Celery beat → sent to CEO/COO via Telegram. New app `apps/ai_alerts/`. See [[Guru Sys EMS#AI Assistant Expansion]] for details.
- 2026-04-14: **Guru AI in messenger** — `guru_ai` system user created, auto-creates DM for every employee on first messenger access. Pinned to top of conversation list with 🤖 icon. User just types in messenger like any other contact, AI replies via Celery task. Same Ollama + intent + Lao translation pipeline as web `/ai/`. See [[Guru Sys EMS#AI in Messenger]].
- 2026-04-15: **v3.9.2 shipped** — procurement payment proof upload (new model fields + finance form + proof download), Q Expenses dashboard fix (seeded PAID records had `paid_at=None`), customisable dashboard (Sortable.js drag-to-reorder, localStorage per-user persistence, sticky Done button, uniform widget spacing via CSS specificity). See [[Guru Sys EMS#v3.9.2]].
- 2026-04-15: **v3.9.1 stale dashboard fix** — service worker was caching HTML pages including an empty post-wipe dashboard. SW HTML caching removed; dashboard_api rank check fixed to include COO. Users need one-time hard refresh (Cmd+Shift+R) to evict the old SW cache.
