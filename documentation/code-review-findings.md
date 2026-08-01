# Code review findings — full-project audit

Five-dimension review (Security, Correctness, Code Quality, Architecture,
Performance) of the rwayve backend (`backend/crates/wayve-server`,
`wayve-security`, `wayve-db`) and frontend (`frontend/src/`). 4 parallel
audits, 60 raw findings; deduplicated and verified against actual code into
**35 actionable items below**.

Findings are static-analysis grade. None of these are reproduced under
real load — for that, follow with `/code-review ultra` and a load test.

## Executive summary

| Severity | Count | What it means |
|---|---|---|
| **Critical** | **4** | Concurrent-load data corruption or auth bypass. Fix before next deploy. |
| **High** | **9** | User-visible breakage or sprint-priority security. Fix this sprint. |
| **Medium** | **14** | Quality / maintainability cost; pick the cheap ones opportunistically. |
| **Low** | **8** | Nits and polish. Background queue. |

Top 3 to address first (by exploit × ease):
1. `body_worker` row-level race ([Critical #1](#critical-1)) — 1-line fix
2. Stripe webhook check-then-act idempotency race ([Critical #2](#critical-2)) — 3-line fix
3. Mnemonic recovery has no rate limit ([Critical #3](#critical-3)) — small middleware addition

---

## Critical

### <a id="critical-1"></a>C1. `body_worker` SELECT has no row lock — duplicate email decryption under multi-replica
**File:** [backend/crates/wayve-server/src/email/body_worker.rs:60-74, 152-167](backend/crates/wayve-server/src/email/body_worker.rs#L60-L74)
**Dimension:** Correctness
**Effort:** Trivial

```rust
SELECT e.id, e.account_id, e.gmail_id, ea.user_id, ea.refresh_token_encrypted, ea.provider
FROM emails e
JOIN email_accounts ea ON ea.id = e.account_id
WHERE (e.body_encrypted = '' OR e.body_encrypted IS NULL …)
LIMIT $1
```

Two body-worker replicas (or one worker + a manual `cargo run`) pick the
same row, both fetch the Gmail body, both write `body_encrypted + body_iv`.
Last write wins; if the two `UPDATE`s interleave, `body_iv` and
`body_encrypted` end up from different writers and the row is permanently
undecryptable.

**Fix:** add `FOR UPDATE SKIP LOCKED` to both SELECTs (the one at L60-74
batched-across-accounts; the per-account one at L152-167).

### <a id="critical-2"></a>C2. Stripe webhook idempotency check is not atomic
**File:** [backend/crates/wayve-server/src/billing/webhook_handler.rs:48-100](backend/crates/wayve-server/src/billing/webhook_handler.rs#L48-L100)
**Dimension:** Correctness / Security
**Effort:** Small

```rust
let already = sqlx::query_scalar::<_, i32>("SELECT 1 FROM webhook_events WHERE stripe_event_id = $1")
    .bind(event_id).fetch_optional(pool).await?;
if already.is_some() { return …; }
// … process subscription change …
sqlx::query("INSERT INTO webhook_events …  ON CONFLICT (stripe_event_id) DO NOTHING")…
```

Stripe retries flaky deliveries with the same `event.id`. With the SELECT
outside any transaction, two concurrent deliveries both see "not yet
processed", both write the side effects, and the `ON CONFLICT DO NOTHING`
on the insert just hides the second insert — the side effects (subscription
upsert, plan change, audit row) happened twice.

**Fix:** wrap the whole handler in `pool.begin()` + `tx.commit()`; do the
INSERT INTO webhook_events FIRST (lets `ON CONFLICT DO NOTHING` short-
circuit the duplicate) then process based on the insert's `RETURNING`
rowcount or a `xmax = 0` check. Reuses the new `db::with_tx` helper from
`backend/crates/wayve-server/src/db.rs`.

### <a id="critical-3"></a>C3. Mnemonic recovery endpoint has no rate limit
**File:** [backend/crates/wayve-server/src/routes/auth.rs:368](backend/crates/wayve-server/src/routes/auth.rs#L368) + [middleware/rate_limit.rs:37](backend/crates/wayve-server/src/middleware/rate_limit.rs#L37)
**Dimension:** Security
**Effort:** Small

`/api/auth/recover-with-mnemonic` runs **600,000 PBKDF2-SHA256 iterations
per request** and is reachable without auth. The rate-limit middleware map
in `middleware/rate_limit.rs` only protects `/api/forgot-password`; the
recovery endpoint is wide open.

Two attacks: (1) CPU DoS — a single attacker can burn one core per
concurrent request indefinitely; (2) offline-grade brute force at server
expense — the attacker tries plausible 24-word phrases and lets the
server do the work.

**Fix:** add `/api/auth/recover-with-mnemonic` to the `auth_limit_rule`
map in `rate_limit.rs` with a tight per-IP/email limit (e.g. 5 attempts
per hour). The dispatching pattern is already there.

### <a id="critical-4"></a>C4. Email `send.rs` accepts `fake-*` refresh tokens unconditionally in prod
**File:** [backend/crates/wayve-server/src/email/send.rs:54-79](backend/crates/wayve-server/src/email/send.rs#L54-L79)
**Dimension:** Security
**Effort:** Trivial

```rust
if refresh_token.starts_with("fake-") {
    // Bypass OAuth, deliver via local SMTP trap (Mailpit)
    …
}
```

The comment swears no production refresh token starts with `fake-`, but
there is no compile-time or runtime guard. If a seed script row, a manual
DB insert, or a copy-paste from staging ever lands in prod, that account's
emails silently disappear into a local SMTP trap that production doesn't
have running.

**Fix:** gate on `#[cfg(debug_assertions)]` or on a `WAYVE_DEV_MAIL_TRAP=1`
env var read at startup. Reject with a clear log otherwise.

---

## High

### H1. `home/handler.rs` "today" uses `Local::now()` instead of UTC
**File:** [backend/crates/wayve-server/src/home/handler.rs:82](backend/crates/wayve-server/src/home/handler.rs#L82)
**Dimension:** Correctness
**Effort:** Trivial — change `Local::now()` to `Utc::now()` for the "today" boundary; per-user TZ adjustment is a separate feature.

### H2. WebSocket `?token=` query-param fallback is not rate-limited
**File:** [backend/crates/wayve-server/src/chat/websocket.rs](backend/crates/wayve-server/src/chat/websocket.rs), [call/handler.rs](backend/crates/wayve-server/src/call/handler.rs)
**Dimension:** Security
**Effort:** Small — apply per-IP throttle to WS upgrade attempts with invalid/expired tokens. The Bearer-header path inherits the API middleware's limit; the query-param one doesn't.

### H3. Chat read receipt has no cross-org isolation
**File:** [backend/crates/wayve-server/src/chat/websocket.rs:115-131](backend/crates/wayve-server/src/chat/websocket.rs#L115-L131)
**Dimension:** Security
**Effort:** Small
```sql
UPDATE messages SET status = 'read' WHERE receiver_id = $1 AND sender_id = $2
```
A crafted WS message lets one user mark messages between any two arbitrary user IDs as read. The "marked read" set isn't the attacker's, but it pokes other tenants' state. **Fix:** restrict via `WHERE receiver_id = $caller AND sender_id = $other`.

### H4. Schema-drift risk: `init.sql` and `startup::ensure_email_schema` are mirrored by hand
**File:** [infra/postgres/init.sql](infra/postgres/init.sql) vs [startup.rs:44-150](backend/crates/wayve-server/src/startup.rs#L44-L150)
**Dimension:** Architecture
**Effort:** Medium — pick ONE source of truth. Easiest path: keep `init.sql` for first-init, make the runtime block a no-op idempotent re-apply of the same statements via a single file read.

### H5. `provider_message_id` column is still called `gmail_id`
**File:** [backend/crates/wayve-server/src/routes/email.rs:136, 190, 366](backend/crates/wayve-server/src/routes/email.rs#L136) + repo
**Dimension:** Architecture (abstraction leak)
**Effort:** Medium — the schema discriminates `source` (Gmail / Outlook / IMAP / Wayve native) but the row ID column for the external provider is still named after Gmail. Outlook + Yahoo writes go through the same column.

### H6. 5 handler modules have **zero** integration tests
**File:** `home/handler.rs`, `scim/handler.rs`, `call/handler.rs`, `docs/handler.rs`, `embed/handler.rs` (embed has token tests but not handler tests)
**Dimension:** Code quality
**Effort:** Medium — start with SCIM (highest risk; bearer-token authn endpoints) and home (highest-traffic surface).

### H7. N+1 reply-count subquery on channel messages
**File:** [backend/crates/wayve-server/src/chat/channel_messages.rs:37-40](backend/crates/wayve-server/src/chat/channel_messages.rs#L37-L40)
**Dimension:** Performance
**Effort:** Trivial
```sql
SELECT m.*, (SELECT COUNT(*) FROM channel_messages r WHERE r.parent_message_id = m.id) AS reply_count
```
Replace with a window function or LATERAL JOIN; 50 messages = 50 subqueries today.

### H8. `Layout.tsx` at 768 LOC mixes routing, sidebar, header, auth-gate
**File:** [frontend/src/components/Layout.tsx](frontend/src/components/Layout.tsx)
**Dimension:** Architecture
**Effort:** Medium — extract `Sidebar`, `TopNav`, `AuthGate`; keep `Layout` as composition.

### H9. `webhooks::dispatcher` swallows mark-delivered errors with `let _ = …`
**File:** [backend/crates/wayve-server/src/webhooks/dispatcher.rs:253, 269, 278, 359](backend/crates/wayve-server/src/webhooks/dispatcher.rs#L253)
**Dimension:** Correctness
**Effort:** Trivial — `let _ = sqlx::query(...).execute(pool).await;` hides DB failures. If `mark_delivered` fails, the row stays "pending" forever and the dispatcher hot-loops on it. **Fix:** `if let Err(e) = … { error!(target: "webhook", error = ?e, …) }`.

---

## Medium

### M1. AES-GCM nonce uses `thread_rng()` instead of `OsRng`
**File:** [backend/crates/wayve-security/src/encryption.rs:40, 231, 232](backend/crates/wayve-security/src/encryption.rs#L40)
**Dimension:** Security
**Note:** `thread_rng()` is ChaCha12-CSPRNG seeded from OsRng, so this is acceptable in practice. Convention for cryptographic nonces is OsRng; switch costs two lines.

### M2. Password reset token: check-then-set is not atomic
**File:** [backend/crates/wayve-server/src/routes/auth.rs:273-329](backend/crates/wayve-server/src/routes/auth.rs#L273)
**Dimension:** Security
**Effort:** Small — wrap the SELECT + UPDATE in a tx with `FOR UPDATE` on the token row. The window is narrow (the token leaks to attacker only when the email is intercepted) but the fix is a 3-line transaction.

### M3. `forgot-password` rate-limits at endpoint, not per-target-email
**File:** [middleware/rate_limit.rs:37](backend/crates/wayve-server/src/middleware/rate_limit.rs#L37)
**Dimension:** Security
**Effort:** Small — attacker can DOS a target's inbox by triggering many resets from different IPs. Add per-email cache key in addition to per-IP.

### M4. PBKDF2 floor for secure-email is 100k, intent is 600k
**File:** [backend/crates/wayve-server/src/email/secure.rs:102](backend/crates/wayve-server/src/email/secure.rs#L102)
**Dimension:** Security
**Effort:** Trivial — change `.max(100_000)` → `.max(600_000)` to match the documented intent ("never accept a weakly-derived KEK"). Existing rows already have 600k stored.

### M5. CORS allowlist isn't validated at startup
**File:** [backend/crates/wayve-server/src/startup.rs::build_cors](backend/crates/wayve-server/src/startup.rs)
**Dimension:** Security
**Effort:** Trivial — reject `*`, missing scheme, or trailing path in `FRONTEND_URL` at startup. An operator-set wildcard would un-gate every CORS-protected endpoint.

### M6. Frontend duplicate component: `tasks/Tasks 2.tsx`
**File:** [frontend/src/tasks/Tasks 2.tsx](frontend/src/tasks/Tasks%202.tsx)
**Dimension:** Code quality
**Effort:** Trivial — 613 LOC parallel copy of `Tasks.tsx`. Delete after verifying it's not imported.

### M7. `organization/keys.rs` at 927 LOC — handlers + audit + queries all in one file
**File:** [backend/crates/wayve-server/src/organization/keys.rs](backend/crates/wayve-server/src/organization/keys.rs)
**Dimension:** Architecture
**Effort:** Medium — extract `write_audit_row` to `audit.rs` (it's already isomorphic to the new `crate::audit` helpers) and split each handler into its own file or a `handler/` subdir.

### M8. `organization/keys.rs` uses `try_get(...).unwrap_or_default()` for envelope fields
**File:** [backend/crates/wayve-server/src/organization/keys.rs:400-403](backend/crates/wayve-server/src/organization/keys.rs#L400-L403)
**Dimension:** Correctness
**Effort:** Trivial — if `iv`/`ct`/`salt` is NULL, the unwrap silently produces empty string; subsequent decrypt then yields garbage. Replace with `.map_err(|e| AppError::Internal(…))?`.

### M9. Missing index on `channel_members(channel_id)`
**File:** [infra/postgres/init.sql](infra/postgres/init.sql)
**Dimension:** Performance
**Effort:** Trivial — the existing composite is `(user_id, channel_id)`; broadcast queries filter by `channel_id` first and don't use it. Add a single-column index.

### M10. Missing index on `shared_inbox_members(account_id)`
**File:** [infra/postgres/init.sql](infra/postgres/init.sql)
**Dimension:** Performance
**Effort:** Trivial.

### M11. Email-list query uses correlated `EXISTS` for `has_attachments`
**File:** [backend/crates/wayve-server/src/email/repo.rs:116-118](backend/crates/wayve-server/src/email/repo.rs#L116-L118)
**Dimension:** Performance
**Effort:** Trivial — 50 emails = 50 EXISTS subqueries. Replace with LEFT JOIN + DISTINCT or a GROUP BY aggregate.

### M12. Chat broadcast string-clones the message payload per recipient
**File:** [backend/crates/wayve-server/src/chat/websocket.rs:321-328](backend/crates/wayve-server/src/chat/websocket.rs#L321-L328)
**Dimension:** Performance
**Effort:** Small — wrap the JSON string in `Arc<String>` once and clone the Arc (8 bytes) instead of the heap-allocated string per member.

### M13. `body_worker` uses `println!` for errors instead of `tracing::error!`
**File:** [backend/crates/wayve-server/src/email/body_worker.rs:119, 202, 217, 225](backend/crates/wayve-server/src/email/body_worker.rs#L119)
**Dimension:** Code quality
**Effort:** Trivial — 4 lines; tracing filters and dev.log won't see these errors today.

### M14. Disabled observability scaffolding left commented in code
**File:** [backend/crates/wayve-server/src/observability/](backend/crates/wayve-server/src/observability/) + `main.rs:46-50`
**Dimension:** Code quality
**Effort:** Trivial — either re-enable behind a feature flag or delete and note in CLAUDE.md.

---

## Low

### L1. `#[allow(dead_code)]` on freshly-added helpers (auth_extractor, db, audit, pagination)
**File:** the helper modules added in commit `5e34120`
**Dimension:** Code quality
**Note:** These are intentional — they're tagged dead until the first migration of an existing handler. Remove the allows opportunistically as handlers adopt them. Tracked.

### L2. SCIM tokens have no rotation / expiry
**File:** [scim/handler.rs](backend/crates/wayve-server/src/scim/handler.rs)
**Dimension:** Security
**Effort:** Small — add optional `expires_at` and a 90-day default.

### L3. SQL error context could leak via 5xx body
**File:** [backend/crates/wayve-server/src/error.rs:64-77](backend/crates/wayve-server/src/error.rs#L64-L77)
**Note:** Current `error_response()` correctly replaces DB body with a generic message. **Verdict:** false-positive on the agent's initial flag. Audit other handler-local error responses.

### L4. Inconsistent module naming (`organization/keys.rs` vs `email/handler.rs`)
**File:** various
**Dimension:** Code quality
**Effort:** Trivial — pick one convention and rename.

### L5. `_reserved_imports` shim in `org_keys_test.rs`
**File:** [tests/org_keys_test.rs:629-634](backend/crates/wayve-server/src/tests/org_keys_test.rs#L629)
**Effort:** Trivial — document why the shim exists or replace with `#[allow(unused_imports)]` on the actual imports.

### L6. Sync-worker tick is fixed at 30s (no per-account adaptive interval)
**File:** [workers.rs](backend/crates/wayve-server/src/workers.rs)
**Dimension:** Performance
**Effort:** Medium — quiet accounts back off well; very chatty accounts could be polled more often. Defer.

### L7. SSO `recover-with-mnemonic` not server-side-validated against BIP-39 wordlist
**File:** [routes/auth.rs:369-420](backend/crates/wayve-server/src/routes/auth.rs#L369)
**Note:** Frontend converts wordlist → entropy before POSTing. Re-deriving on the server is defense-in-depth, not a current exploit. Low priority.

### L8. Vite bundle: confirm `recharts` / `openpgp` are in lazy chunks
**File:** [frontend/vite.config.ts](frontend/vite.config.ts) + `App.tsx`
**Effort:** Small — `App.tsx` does `lazy(() => import(…))` for protected routes, so heavy deps should be code-split. Worth a `vite-bundle-visualizer` check to confirm.

---

## Verified as NOT a problem (would-be false positives)

- **"AES-GCM nonce thread_rng is unsafe"** — `thread_rng()` is a CSPRNG (ChaCha12) seeded from `OsRng` on first use per thread; it is cryptographically appropriate for nonces. Demoted to M1 (convention nit).
- **"Org key bootstrap accepts wrap from non-owner"** — `add_key_holder_wrap` is gated by `OrgKeysBootstrap` (owner-only permission). The wrap shape isn't verified by signature, but the gate makes the attack require already-stolen owner credentials. Not a real path.
- **"5xx leaks SQL"** — `error::AppError::error_response` already collapses Db/Internal errors to `"Internal server error"` on the wire. Audit individual handlers' inline error responses, but the central path is safe.

---

## Out of scope (noticed but separate)

- **Dependency audit** — run `cargo audit` and `npm audit` separately.
- **Threat-model document** — architectural security review beyond
  finding-level scope.
- **Load testing** — performance findings here are static-analysis grade.
- **Frontend a11y / WCAG** — separate audit dimension.
- **CSS migration sweep** — adopting the new `u-*` utilities across the
  ~50 feature CSS files. Tracked in the previous plan.

---

## How to use this report

1. **Critical** items get fix PRs **first**, ideally each as its own PR
   so risk is localized.
2. **High** items can batch into a sprint PR per dimension (one PR for
   the test-coverage gap, one for the Architecture cleanup, etc.).
3. **Medium / Low** are opportunistic — fix when you're already in the
   file for another reason.
4. After fixing any item, **add a failing test first** (per CLAUDE.md
   discipline). The fix lands with both the test and the regression
   protection.
5. Re-run this audit on the branch after each fix-PR lands to confirm
   the finding is gone and nothing else has regressed.
