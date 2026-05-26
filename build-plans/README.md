# IHT Platform — Build Plan Index

## Current Status

| Phase | Name | Status |
|-------|------|--------|
| 1 | Foundation | Not started |
| 2 | Pioneer Dashboard | Not started |
| 3 | ANCESTRA | Not started |
| 4 | Daily Engagement & Gamification | Not started |
| 5 | AI Product Scanner | Not started |
| 6 | Frontend Polish & Design System | Not started |
| 7 | Scale & Security Hardening | Not started |

**Active phase:** None yet — ready to begin Phase 1.

**Context:** Sessions 1–22 (up to May 2 2026) built the working prototype in `IHT_test.html` — a self-contained HTML/CSS/JS file with full Blueprint generation, ANCESTRA, and dashboard features. The phase plan describes the Next.js + Supabase production build. The prototype is the reference implementation and design reference; the phase plan is what gets built.

---

## Phase Overview

### Phase 1 — Foundation
Next.js + Supabase setup, full database schema with RLS, auth pages, multi-step onboarding questionnaire (8 layers), async Blueprint generation via Claude, email notification when ready, waitlist page.
→ [phase-1-foundation.md](phase-1-foundation.md)

### Phase 2 — Pioneer Dashboard
Personalised dashboard per user: Ancestral Alias, Resonance Colour, Warrior Lineage, Soul Journey, Sovereign Checklist, Pioneer Score, all 9 Pillars, Protocols Tab (meal plan, training, supplements, Warriors Creed, Never List).
→ [phase-2-pioneer-dashboard.md](phase-2-pioneer-dashboard.md)

### Phase 3 — ANCESTRA
Streaming AI chat companion with full Blueprint context. Prompt caching on system prompt. Daily personalised morning check-in. Always addresses pioneer by Ancestral Alias. Rate-limited. Conversation history persisted.
→ [phase-3-ancestra.md](phase-3-ancestra.md)

### Phase 4 — Daily Engagement & Gamification
Akashic Log (journal), Three Sovereign Gratitudes, Human Design daily card, Pioneer Score calculation, milestone system (7-Day / 30-Day / 90-Day / 1-Year), streak tracking, Soul Journey Progress Map.
→ [phase-4-daily-engagement.md](phase-4-daily-engagement.md)

### Phase 5 — AI Product Scanner
Camera/image upload, Claude vision API, Blueprint-aware Approved / Not Approved verdict with biological and ancestral explanation, scan history.
→ [phase-5-scanner.md](phase-5-scanner.md)

### Phase 6 — Frontend Polish & Design System
Full IHT dark/gold visual identity matching the Netlify prototype. Framer Motion animations. PWA (installable on mobile). Resonance colour used dynamically throughout each pioneer's dashboard. Responsive audit. Accessibility audit.
→ [phase-6-design-system.md](phase-6-design-system.md)

### Phase 7 — Scale & Security Hardening
RLS policy testing, OWASP audit, Claude API cost controls and alerting, IP-level rate limiting (Upstash Redis), Sentry monitoring, GDPR data deletion and export, load testing, pen testing checklist.
→ [phase-7-security.md](phase-7-security.md)

---

## Key Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Blueprint generation | Async (Edge Function) | Claude output is long; avoids HTTP timeouts; better UX with decoding screen |
| AI model — Blueprint | `claude-opus-4-7` | Highest quality for the most important generation in the product |
| AI model — ANCESTRA | `claude-sonnet-4-6` | Fast enough for chat, high quality, cheaper per message |
| Prompt caching | Applied to ANCESTRA system prompt | Blueprint data is static; caching cuts per-conversation cost significantly |
| RLS | On every table from day one | Cannot retrofit later without data loss risk |
| Client data layer | TanStack Query | Consistent with SurgFlow patterns; handles loading/error/realtime |

---

## Security Hardening Log
*(Add entries here when a review flags something safe for now but needing hardening before scaling)*

| Finding | Source | Priority | Notes |
|---------|--------|----------|-------|
| — | — | — | — |
