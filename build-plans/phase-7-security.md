# Phase 7 — Scale & Security Hardening

**Status:** Not started
**Prerequisite:** Phases 1–6 complete. Platform in staging/pre-production.

**Goal:** Production-ready at 100k–1M users. Every security control is verified, not assumed. Cost controls prevent surprise Claude API bills. Infrastructure is configured to handle real load. Monitoring catches issues before pioneers do. Data deletion and export work correctly.

---

## Deliverables Checklist

### 1. RLS Policy Verification (Critical)

For every user-scoped table, run this test:
1. Sign up as User A → generate Blueprint → complete checklist → write journal
2. Sign up as User B
3. From User B's authenticated session, directly query each table filtering by User A's `user_id`
4. Expected result: 0 rows returned on every table

Tables to verify:
- [ ] `pioneer_profiles`
- [ ] `blueprints`
- [ ] `protocols`
- [ ] `daily_logs`
- [ ] `pioneer_scores`
- [ ] `ancestra_conversations`
- [ ] `scan_results`

Additionally:
- [ ] Verify `blueprints` and `protocols` cannot be inserted or updated from the client (server role only)
- [ ] Verify `waitlist` insert-only policy (no client reads)
- [ ] Verify service role key is NOT in any client-side code (`grep -r "service_role" src/` → 0 results)

### 2. OWASP Top 10 Checklist

- [ ] **Injection** — all DB access via Supabase parameterised queries (no raw SQL concatenation in app code)
- [ ] **Broken Authentication** — Supabase JWT with refresh rotation; auth middleware on all protected routes
- [ ] **Sensitive Data Exposure** — health data not in server logs; images in private storage; no PII in error messages to client
- [ ] **XML/XXE** — N/A (no XML processing)
- [ ] **Broken Access Control** — RLS verified above; API routes check `auth.uid()` before any operation
- [ ] **Security Misconfiguration** — no debug endpoints in production; `NEXT_PUBLIC_*` vars audited (none should contain secrets)
- [ ] **XSS** — Next.js escapes by default; no `dangerouslySetInnerHTML` with user content; ANCESTRA output rendered as text, not HTML
- [ ] **Insecure Deserialisation** — Blueprint JSON parsed with Zod schema before use; no `eval()` anywhere
- [ ] **Known Vulnerabilities** — `npm audit` → 0 high/critical
- [ ] **Insufficient Logging** — `audit_log` table has entries for all key events (see below)

### 3. Claude API Cost Controls

**Budget guardrails:**
- [ ] Token count logged for every Blueprint generation (store in `blueprints.token_count`)
- [ ] Token count logged for every ANCESTRA message (store in `ancestra_conversations` metadata)
- [ ] Alert sent to admin email if daily Claude API spend > $50 (set up via Anthropic usage API or webhook)
- [ ] Max output tokens enforced: Blueprint = 8000 tokens, ANCESTRA = 800 tokens, Scanner = 500 tokens

**Cost projections at scale (document before launch so pricing is informed):**
Calculate estimated Claude API cost per MAU at 1k / 10k / 100k tiers:
- Blueprint: 1 generation per user lifetime (~8k output tokens @ opus pricing = ~$0.12 per pioneer)
- ANCESTRA: estimate avg messages/active day × active days/month × avg tokens per exchange
- Daily check-in: 1 Haiku call/day × 30 days (cheapest line item, document separately)
- Scanner: avg scans/active day × avg tokens per scan
Document total per-MAU Claude cost so subscription pricing covers it at each scale tier. Revisit if usage patterns differ from estimates.

**Rate limit verification:**
- [ ] Blueprint: confirm 1 per user per 90 days enforced (test: second generate request returns 429)
- [ ] ANCESTRA: confirm 100/day enforced (test: 101st message returns 429)
- [ ] Scanner: confirm 20/day enforced

### 3b. Supabase Connection Pooler (PgBouncer)
Without this, Postgres hits its connection limit at ~500 concurrent users and starts refusing requests.

- [ ] Enable PgBouncer in **Transaction mode** in the Supabase dashboard (Settings → Database → Connection Pooling)
- [ ] Update all server-side Supabase clients to use the pooled connection string (port `6543`, not `5432`)
- [ ] Verify direct port `5432` is used only for migrations — never in application code
- [ ] Test: run 200 concurrent authenticated requests → confirm no "too many connections" errors

### 3c. Blueprint Generation Queue Upgrade (scale gate ~50k users)
The current fire-and-forget Edge Function invocation works for moderate load. Before ~50k users it needs replacing.

- [ ] Document current Edge Function limits (timeout window, max concurrent invocations for your Supabase plan)
- [ ] Evaluate queue options: Supabase Queue (native), `pg_boss` (Postgres-based), Inngest (managed)
- [ ] Implement chosen queue: Blueprint generation requests enqueued → workers process them → retries on failure
- [ ] Benefits at scale: no lost jobs on timeout, retry on failure, queue depth visibility, backpressure during signup spikes
- [ ] Schema doesn't change — `blueprints.status` flow is the same. This is purely infrastructure.

### 4. IP-Level Rate Limiting

Use Vercel's built-in rate limiting middleware or Upstash Redis:

- [ ] `/api/blueprint/generate`: 1 request per user per 90 days (user-level) + 10 requests per IP per hour (IP-level)
- [ ] `/api/ancestra/chat`: 100 per user per day (user-level) + 30 per IP per 5 minutes (IP-level, burst protection)
- [ ] `/api/scanner/analyse`: 20 per user per day + 10 per IP per 10 minutes
- [ ] Auth endpoints: 5 failed login attempts per IP per 15 minutes → temporary block

### 5. Audit Log Completeness

Verify `audit_log` has entries for:
- [ ] `user_signed_up`
- [ ] `blueprint_generation_requested`
- [ ] `blueprint_generation_complete`
- [ ] `blueprint_generation_failed`
- [ ] `ancestra_session_started`
- [ ] `ancestra_message_sent`
- [ ] `product_scanned`
- [ ] `milestone_unlocked`
- [ ] `account_deleted`
- [ ] `data_export_requested`

Audit log must NOT contain: health conditions, blood type, biometrics, journal content, ANCESTRA message content.

### 6. Monitoring

- [ ] **Sentry** — install `@sentry/nextjs`, configure for both client and server (Edge Runtime compatible). Alert on: any unhandled error, Blueprint generation failure
- [ ] **Vercel Analytics** — enable for Core Web Vitals tracking
- [ ] **Supabase Dashboard alerts** — set alert if average query time > 200ms or if DB connections > 80% of limit
- [ ] **Uptime monitoring** — simple ping check on `/api/health` endpoint every 5 minutes (use BetterUptime or similar free tier)

### 7. Data Privacy (GDPR-Style)

- [ ] `/app/(dashboard)/account/delete/page.tsx` — confirmation flow ("Type your Ancestral Alias to confirm deletion")
- [ ] `DELETE /api/account/delete` — authenticated route:
  1. Delete all rows from: `pioneer_profiles`, `blueprints`, `protocols`, `daily_logs`, `pioneer_scores`, `ancestra_conversations`, `scan_results`
  2. Delete all images from Supabase Storage (`scan-images/{user_id}/`)
  3. Delete `auth.users` record (via Supabase Admin API)
  4. Log event: `account_deleted` (log only user_id and timestamp — no other data)
- [ ] `/app/(dashboard)/account/export/page.tsx` — "Download all my data" button
- [ ] `GET /api/account/export` — returns JSON with all user data (profile, blueprint, protocols, daily_logs, scan history) as a downloadable file

### 8. Load Testing

Simulate launch day traffic:
- [ ] 100 concurrent users completing onboarding questionnaire → measure DB write time
- [ ] 50 concurrent Blueprint generation requests → measure Edge Function queue depth
- [ ] 200 concurrent dashboard loads → measure page load time + DB query time
- [ ] Acceptable thresholds: onboarding submit < 2s, dashboard load < 1s (with TanStack cache), Blueprint generation queue drains within 10 mins for 50 requests

Tool: use `k6` or `artillery` for load testing against a staging environment.

### 9. Dependency Audit

- [ ] `npm audit` → 0 high/critical
- [ ] Review all `NEXT_PUBLIC_*` env vars — confirm none contain secrets
- [ ] Confirm `.env.local` is in `.gitignore` and not committed
- [ ] Confirm `supabase/functions/` Edge Functions use env vars for all secrets (not hardcoded)
- [ ] `supabase gen types typescript --local` run → TypeScript DB types are up to date

### 10. Pre-Launch Checklist

- [ ] All Phase 1–6 verification items still pass
- [ ] Staging environment tested with real pioneers (5+ people) for 1 week
- [ ] Email deliverability: Blueprint ready email lands in inbox (not spam) for Gmail, Outlook, Apple Mail
- [ ] PWA installable on iOS 16+ and Android 12+
- [ ] Waitlist: existing signups imported to `waitlist` table; invitation flow ready to send
- [ ] Error pages: custom 404 and 500 pages styled with IHT design system
- [ ] Privacy policy and terms of service pages exist at `/privacy` and `/terms`

---

### 10. Index Audit
Confirm all Phase 1 indexes are present and actively used:
- [ ] Run `EXPLAIN ANALYZE` on the 5 highest-volume queries: blueprint fetch, daily log fetch by date, checklist update, ANCESTRA conversation history, scan history
- [ ] Confirm each query uses an index scan (not a sequential scan)
- [ ] Add any missing indexes that show up as sequential scans under load
- [ ] Document query times at baseline (pre-load-test) so you have a reference for regression detection

---

## Verification

- [ ] RLS test: User B cannot read User A's data on any table
- [ ] OWASP checklist complete — all items marked
- [ ] `npm audit` — 0 high/critical
- [ ] Blueprint generation failure: status set to `failed`, error logged, user sees friendly error message
- [ ] Account deletion: all user data deleted across all tables; storage images deleted; auth user deleted
- [ ] Data export: downloaded JSON contains all user data, no other user's data
- [ ] Load test: 100 concurrent onboarding completions succeed without timeouts
- [ ] Sentry receives test error event
- [ ] `npx tsc --noEmit` — 0 errors

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout -b phase-7/security` (from updated `main` after Phase 6 merge)
2. **Commit as you go:** `feat(phase-7): RLS policy tests`, `feat(phase-7): IP rate limiting`, `feat(phase-7): account deletion + data export`, `feat(phase-7): monitoring setup`, etc.
3. **Before pushing:** `npx tsc --noEmit` (0 errors) + `npm audit` (0 high/critical)
4. **Push:** `git push -u origin phase-7/security`
5. **Run `/security-review`** — run on every file changed in this phase. This is the pre-launch security gate. Fix every finding before PR.
6. **Run `/review`** — fix all findings before PR
7. **Run `/ultrareview`** on the PR — final multi-agent review before production
8. **Manual IHT Content Review:** Generate a Blueprint for a carnivore pioneer and an omnivore pioneer. Verify all IHT Content Rules from CLAUDE.md are respected in both outputs (protein tables, eating style rules, sunrise rule, no "10,000 years").
9. **Open PR:** Title = `Phase 7 — Scale & Security Hardening`
10. **PR body:** what was built, link to this plan file, OWASP checklist attached, load test results, `npm audit` output (0 high/critical)
11. **Review + approve** (both founders — security sign-off required from both)
12. **Squash merge to `main`** → delete branch
13. **Tag the release:** `git tag v1.0.0` on `main` after merge — this is production-ready
