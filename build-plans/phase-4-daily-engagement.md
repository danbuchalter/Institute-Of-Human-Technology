# Phase 4 — Daily Engagement & Gamification

**Status:** Not started
**Prerequisite:** Phases 1–3 complete. Real pioneers using the platform.

**Build order note:** Phase 3–5 order may be adjusted based on pioneer pilot feedback from Phase 2. Build the phase that addresses the highest-friction pilot finding first.

**Goal:** Make pioneers want to open the platform every morning. Not because they have to — because something meaningful is waiting for them. Daily logging, journaling, gratitudes, gamification, and the Soul Journey Progress Map.

---

## Deliverables Checklist

### 1. Akashic Log (Daily Journal)
Route: `/app/(dashboard)/dashboard/journal/page.tsx`

- [ ] Free-form text area for daily journal entry
- [ ] Saves to `daily_logs.journal_entry` for today's date (upsert)
- [ ] Auto-save on pause (debounced 2s after last keystroke)
- [ ] Past entries browsable via date picker (read-only for past dates)
- [ ] Header: "The Akashic Log — [Today's Date]"
- [ ] Copy of today's Three Sovereign Gratitudes shown at top of journal page

**Note:** The Akashic Records law is active here — what is written with intention is inscribed. The copy in this section should reflect that. Never call it "journal" in the UI — always "Akashic Log".

### 2. Three Sovereign Gratitudes
- [ ] Widget on main dashboard (not a separate page)
- [ ] Each morning: 3 text inputs labelled "First Sovereign Gratitude", "Second", "Third"
- [ ] Saves to `daily_logs.gratitudes[0..2]`
- [ ] Once submitted for today: shows in read-only display (can't re-edit today's gratitudes — they are inscribed)
- [ ] Yesterday's gratitudes shown greyed out below for reflection

### 3. Human Design Daily Card
- [ ] Widget on main dashboard, below the Sovereign Checklist
- [ ] Generated daily based on pioneer's `human_design_type` (from `pioneer_profiles`)
- [ ] Content rule per HD type:
  - **Generator / Manifesting Generator:** "Wait to respond. Your power is in saying yes to what lights up your sacral. Before making any decision today — pause, feel, respond."
  - **Projector:** "Wait for the invitation. Your guidance is a gift — offer it only when asked. Who is ready to receive you today?"
  - **Manifestor:** "Inform before you act. Your power moves fast — bring the people in your field with you. Who needs to know what you're about to do?"
  - **Reflector:** "Honour your lunar cycle. You are the mirror of the community. How does the collective energy feel today — and what does it tell you about the world around you?"
- [ ] Add one specific daily prompt question tailored to HD type + current protocol week
- [ ] Generates server-side once per day (cached in `daily_logs` or a separate `daily_cards` store — simple implementation: generate inline from a lookup table, no AI call needed for this)

### 4. Pioneer Score Calculation
- [ ] Score logic (applied each time a checklist item is ticked or a daily action is completed):
  - Each of 8 checklist items completed: +1 point
  - All 8 completed in one day (bonus): +2 points → max 10 points/day
  - Three Sovereign Gratitudes submitted: +1 point
  - Akashic Log entry written (> 50 words): +1 point
  - ANCESTRA message sent: +1 point (max 1/day for score purposes)
  - **Max possible per day: 13 points**
- [ ] Score updates immediately on action completion (optimistic update in TanStack Query)
- [ ] `usePioneerScore()` hook recalculates and syncs `pioneer_scores.total_score` + streak

### 5. Streak Tracking
- [ ] Streak = consecutive days with at least 1 checklist item completed
- [ ] Break = a day with zero checklist items (midnight UTC resets)
- [ ] `pioneer_scores.current_streak` incremented each day that has any activity
- [ ] `pioneer_scores.longest_streak` updated when current_streak > longest_streak
- [ ] Streak displayed prominently on dashboard: "🔥 Day [N]"

### 6. Milestone System
Milestones unlock automatically when conditions are met:

| Milestone | Condition | Reward |
|-----------|-----------|--------|
| 7-Day Activation | 7 consecutive days with checklist activity | Unlocks deeper ANCESTRA protocol access |
| 30-Day Pioneer | 30 cumulative days with activity | Unlocks full Ancestral Lineage Ritual guidance |
| 90-Day Sovereign | 90 cumulative days | Unlocks advanced supplement stack recommendations |
| 1-Year Lineage Keeper | 365 cumulative days | Full Starseed Activation deep-dive unlock |

- [ ] Check milestones on each score update
- [ ] On unlock: show a full-screen modal celebration (pioneer's Resonance Colour, Ancestral Alias, milestone title)
- [ ] Add to `pioneer_scores.milestones_unlocked` array
- [ ] Log to `audit_log`: `milestone_unlocked`
- [ ] Each milestone unlocks additional ANCESTRA knowledge — the `ancestra-prompt.ts` checks which milestones are unlocked and includes the additional context

### 7. Soul Journey Progress Map
Route: `/app/(dashboard)/dashboard/progress/page.tsx`

- [ ] Visual timeline from Day 1 to present
- [ ] Milestones marked on the timeline with their unlock date
- [ ] Total days active, total Pioneer Score, current streak all shown
- [ ] Each completed day shown as a dot or bar (colour = resonance colour if checklist completed, grey if not)
- [ ] Tapping/hovering a past day shows: points earned, checklist completion %, journal entry exists (yes/no)
- [ ] "Your sovereign journey began [date]. You have been a pioneer for [N] days."

---

## Data Hooks
- [ ] `useDailyLog(date)` — already from Phase 2; extend to include gratitudes + journal
- [ ] `useSubmitGratitudes()` — mutation to set `daily_logs.gratitudes`
- [ ] `useUpdateJournal()` — debounced mutation to update `daily_logs.journal_entry`
- [ ] `usePioneerScore()` — already from Phase 2; extend with milestone checking
- [ ] `useProgressHistory()` — fetches all `daily_logs` rows for this user (for Progress Map)

---

## Verification

- [ ] Submit gratitudes → read-only mode engages → tomorrow they are blank again
- [ ] Write journal entry → auto-saves → past entries browsable
- [ ] Complete all 8 checklist items in one day → Pioneer Score = 10+ → streak increments
- [ ] Skip a day entirely → streak resets to 0
- [ ] Unlock 7-Day milestone → celebration modal appears → `milestones_unlocked` updated in DB
- [ ] Progress Map shows correct history (matching `daily_logs` rows)
- [ ] HD daily card shows correct content for the pioneer's HD type
- [ ] `npx tsc --noEmit` — 0 errors

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout -b phase-4/daily-engagement` (from updated `main` after Phase 3 merge)
2. **Commit as you go:** `feat(phase-4): akashic log + gratitudes`, `feat(phase-4): pioneer score calculation`, `feat(phase-4): milestone system + unlock modal`, `feat(phase-4): progress map`, etc.
3. **Before pushing:** `npx tsc --noEmit` (0 errors)
4. **Push:** `git push -u origin phase-4/daily-engagement`
5. **Run `/review`** — fix all findings before PR
6. **Open PR:** Title = `Phase 4 — Daily Engagement & Gamification`
7. **PR body:** what was built, link to this plan file, confirmation that Verification checklist is complete
8. **Review + approve** (both founders)
9. **Squash merge to `main`** → delete branch
