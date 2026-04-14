---
description: "Recurring patterns and conventions discovered across work — architecture, naming, tooling, and implementation patterns"
tags:
  - brain
---

# Patterns

Recurring patterns discovered across work.

## [[Guru Sys EMS]] — Django Patterns

### Document Approval System
Central `Document` model + `ApprovalStep` chain → `_dispatch_approval_callback()` routes to domain handlers. Categories define chains as JSON arrays (`["MANAGER", "COO", "CEO"]`). Used by: leave, payroll, quotation, contract, procurement, expense, schedule changes. Rejection has separate `_dispatch_rejection_callback()`.

### Role Hierarchy {#role-hierarchy}
```
EMPLOYEE(1) → SUPERVISOR(2) → MANAGER/HR(3) → DIRECTOR(4) → VP(5) → COO(6) → CEO(7) → ADMIN(99)
```
Stored in `common.constants.ROLE_HIERARCHY` dict. `_is_senior()` checks `>= 6`. Department-specific manager checks combine role + department name (e.g., Sales Manager = `role='MANAGER'` + `department.name='Sales'`).

### Number Generation
- `_generate_number("INV", Invoice, "invoice_number")` — sequential within prefix
- `generate_yearly_number` — `YYYY/DNNN` format (e.g., 2026/D001)
Both in `common/utils.py`.

### Notification Dual-Channel
- `send_notification(recipient, type, title, message, related_type, related_id)` — creates DB record + WebSocket push to `notifications_{user_id}`
- `notify_users_with_role(role, ...)` — broadcasts to all users with given role
- `_notify_stakeholders(...)` — Sales dept + Finance dept + COO + CEO
All in `apps/notifications/services.py`.

### Print Templates
Standalone HTML pages (no `{% extends "base.html" %}`). White background, company letterhead, `@media print` styles. Use `@xframe_options_sameorigin` when embedding in iframes. CEO signature + blue seal overlay on approved documents.

### TimestampedModel
All models inherit from `common.models.TimestampedModel`: UUID primary key, `created_at` (auto_now_add), `updated_at` (auto_now). Abstract model.

### Cache-Based Rate Limiting
Login brute force protection without external dependency. Pattern: `cache.get(f'login_attempts:{ip}:{username}')`, increment on fail, TTL = lockout duration. Clear on success. Works with any Django cache backend (Redis, memcached, locmem).

### Bulk Query Pattern for Dashboard Widgets
Instead of N+1 loops (`for emp in team: AttendanceRecord.objects.filter(employee=emp)`), use:
1. Collect all IDs: `team_ids = list(qs.values_list('pk', flat=True))`
2. Bulk fetch: `attendance_map = {att.employee_id: att for att in AttendanceRecord.objects.filter(employee_id__in=team_ids)}`
3. Aggregate counts: `leave_counts = dict(LeaveRequest.objects.filter(...).values_list('employee_id').annotate(cnt=Count('id')).values_list('employee_id', 'cnt'))`
4. Lookup in loop: `attendance_map.get(emp.pk)`

### Invoice State Machine
`DRAFT → ISSUED → PAID` (happy path)
`ISSUED → OVERDUE → PAID` (late payment)
`ISSUED/OVERDUE → DISPUTED → ISSUED/OVERDUE` (dispute resolved)
`ISSUED/OVERDUE/DISPUTED → VOIDED` (cancelled)
`ISSUED/OVERDUE/DISPUTED/PAID → CREDIT_ISSUED` (credit memo)
Credit memos are invoices with negative `amount` and `credit_memo_for` FK pointing to original.

### Payroll Proration
`prorate_factor = worked_days / month_days` where `worked_days = min(termination_date, month_end) - max(hire_date, month_start) + 1`. Applied to base_salary before any deductions. Returns `None` if employee wasn't active at all in the period.

### Ollama AI Chat with Context Injection
Three-layer architecture: (1) keyword-based intent detection (<1ms, no LLM call), (2) context builder registry maps intent → Django query function → formatted text, (3) system prompt = policies (markdown files) + user context + live data. All builders filter by `user.employee` for role-based isolation. Ollama is read-only — never writes to DB, only reads via context injection.

### SSE Streaming with StreamingHttpResponse
For LLM streaming: Django view yields `data: {json}\n\n` chunks via `StreamingHttpResponse(content_type='text/event-stream')`. Frontend: `fetch` + `ReadableStream` reader, parse `data: ` lines, update DOM as chunks arrive. Set `X-Accel-Buffering: no` to prevent nginx buffering. Simpler than WebSocket for one-shot request/streaming-response pattern.

### Telegram Bot Account Linking (OTP)
Secure bot linking without password exposure: (1) user types `/start <ems_username>` in Telegram, (2) system finds EMS user, generates 6-digit OTP, stores `TelegramLinkToken` with expiry, (3) OTP sent to user's EMS email, (4) user types `/verify 123456` in Telegram, (5) system validates OTP and binds `telegram_chat_id` to user. Email as second factor ensures only real account owner can link.

### Online/Offline Detection via Redis TTL
Track active web sessions: on WebSocket `connect()`, `redis.setex(f'user_online:{user_id}', 900, '1')` (15-min TTL). On `disconnect()`, delete key. Offline check = `not redis.exists(key)`. 15-min window tolerates brief network glitches without falsely marking offline.
