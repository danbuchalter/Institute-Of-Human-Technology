# Phase 2 — Pioneer Dashboard

**Status:** Not started
**Prerequisite:** Phase 1 complete. Blueprint generation pipeline working end-to-end. At least one real Blueprint generated in the DB.

**Goal:** Every pioneer sees a unique, personalised dashboard that reflects their specific Blueprint. No two dashboards look the same — the Resonance Colour, Ancestral Alias, Warrior Lineage, Soul Journey, and protocol content are all different for every user.

---

## Deliverables Checklist

### 1. Dashboard Shell
- [ ] `/app/(dashboard)/dashboard/page.tsx` — main dashboard (server component, `requireAuth()`)
- [ ] Fetch user's Blueprint + profile on the server (initial load)
- [ ] Pass data to client components as props
- [ ] Loading skeleton for all dashboard sections (no blank screens)
- [ ] Error boundary for failed Blueprint fetch

**Layout:**
- Top bar: Ancestral Alias (large) + Pioneer Code (small, e.g. IHT-4821)
- Resonance Colour bar across the top (dynamic hex from `blueprints.resonance_colour_hex`)
- Main content grid (mobile: single column, tablet+: two column)

### 2. Blueprint Identity Section
Display the core identity outputs:

- [ ] **Ancestral Alias** — displayed large and prominently, in serif font
- [ ] **Resonance Colour** — colour swatch with hex value, THz frequency, and 2-sentence description of what the colour reveals
- [ ] **Life Path Number** — with brief numerological meaning
- [ ] **Starseed Origin** — primary + secondary lineage, with activation pathway text
- [ ] **Pioneer Code** (e.g. IHT-4821)

### 3. Name Frequency Analysis
- [ ] `/app/(dashboard)/dashboard/name-frequency/page.tsx` or expandable section on dashboard
- [ ] Display full decode for each name (first, middle, last) — etymological meaning, numerological value, phonetic vibration
- [ ] Synthesis paragraph combining all three into life path + soul mission

### 4. Warrior Lineage
- [ ] Full written warrior lineage displayed (from `blueprints.warrior_lineage`)
- [ ] Formatted as a narrative block (not bullet points)
- [ ] Include the ecological theatre description (foods, terrain, movement patterns)

### 5. Soul Journey
- [ ] `/app/(dashboard)/dashboard/soul-journey/page.tsx`
- [ ] 800-word personalised text displayed with good typography (readable, scrollable)
- [ ] "Written directly to this pioneer" — second-person address throughout

### 6. Daily Activation Tracker (12 items)
- [ ] Daily activations widget on the main dashboard
- [ ] 12 items tracked in `daily_logs.checklist` — power bar fills as items complete, streak trigger fires at 12/12
- [ ] Ticking each item updates `daily_logs.checklist` for today's date via `useUpdateChecklist()`
- [ ] Completed items shown with visual strike-through or checkmark
- [ ] State persists on refresh (reads from today's `daily_logs` row)

### 7. Pioneer Score Widget
- [ ] Displayed in the pioneer's Resonance Colour
- [ ] Shows total_score (max 100), current_streak, longest_streak, XP level tier
- [ ] Score formula: `Activation (40%) + Biometric (40%) + Streak Bonus (20%)`
  - Activation = (completedItems / 12) × 40
  - Biometric = ((energy + sleep + mood) / 30) × 40
  - Streak Bonus = min(streakDays × 2, 20)
- [ ] XP level tiers: Initiate (0–99) → Pioneer (100–299) → Warrior (300–599) → Sovereign (600–999) → Ancestor (1,000–1,499) → Legend (1,500+)
- [ ] Mini progress bar toward next XP milestone

### 8. Day-of-Protocol Tracker
The dashboard must always surface **today's specific content** from the 7-day rotation — not a static document the pioneer sees the same way every day.

- [ ] Create `lib/utils/day-of-protocol.ts`
  ```ts
  export function getDayOfProtocol(generatedAt: Date): number {
    const today = new Date()
    const daysSince = Math.floor((today.getTime() - generatedAt.getTime()) / 86400000)
    return (daysSince % 7) + 1  // returns 1–7, cycling forever
  }
  ```
- [ ] Dashboard home page: show **today's meal block only** (not the full 7-day grid)
  - AM anchor + PM anchor for today's day number
  - Label: "Day [N] of Your Protocol · Resets every 7 days"
- [ ] Dashboard home page: show **today's training block only**
  - Exercise list, sets/reps for today's day number
- [ ] Sovereign Schedule widget pre-fills today's specific schedule (not a generic template)
- [ ] Full 7-day grids still available in the Protocols Tab for reference — today's day highlighted

### 9. Protocols Tab
Route: `/app/(dashboard)/dashboard/protocols/page.tsx`

Sub-sections (tabbed or accordion):

- [ ] **7-Day Meal Plan** — full 7-day grid; today's day highlighted; AM anchor, PM anchor, protein target (in grams), notes
- [ ] **7-Day Training Programme** — full 7-day grid; today's day highlighted; exercises, sets, reps/intensity, ancestral movement note
- [ ] **Supplement Stack** — each supplement with dose, timing, reason (biological + ancestral), interactions to note
- [ ] **Warriors Creed** — formatted for reading aloud; "Copy to clipboard" button; print-friendly version
- [ ] **Never List** — foods to avoid, each with a concise biological and ancestral explanation
- [ ] **Sleep Protocol** (shown if `sleep_quality < 7`)

### 10. The 9 Pillars
Routes: `/app/(dashboard)/dashboard/pillars/[pillar]/page.tsx`
Pillar slugs: `light`, `air`, `water`, `food`, `environment`, `movement`, `mindset`, `community`, `spirituality`

- [ ] Each pillar reads from `protocols.nine_pillars[pillar]`
- [ ] Displays full pillar-specific protocol: rules, timing, why, specific instructions for this pioneer
- [ ] Pillar index page at `/dashboard/pillars` with all 9 listed

### 10. Dashboard Cards (33 + Integration Path)

Build all 33 cards in morning→evening flow order. Phase 2 covers the data-driven cards; visual polish is Phase 6.

**Top of dashboard (full-width, renders above all other cards):**
- [ ] **Day-of-Protocol Hero** — phase banner with protocol phase name (Foundations / Activation / Deepening / Sovereign Threshold / Pioneer Path / Warrior Forging / Sovereign Living) computed from `getDayOfProtocol()`; time-aware greeting (morning/midday/evening) using pioneer first name; milestone callouts on days 1, 7, 14, 21, 30, 60, 90, 100

**Grid cards (2-col, build in Phase 2):**
- [ ] **Daily Goal Setting** — Warrior / Sovereign / Superhuman / Recovery selection; saved to `daily_logs.goal`
- [ ] **Breath Session** — Box / 4-7-8 / Physiological Sigh / Vagus Hum; auto-stops after N rounds
- [ ] **Daily Activation Tracker** — 12-item power bar (see §6)
- [ ] **9-Pillar Protocol Cards** — click to expand pillar content from `protocols.nine_pillars`
- [ ] **Hormetic Challenge** — 10 rotating ancestral challenges (static array, one per day)
- [ ] **Biometric Self-Tracking** — energy / sleep / mood / hunger sliders 1–10; saves to `daily_logs.biometrics`
- [ ] **Warriors Creed** — display creed from `blueprints.warriors_creed`; Web Speech API "speak aloud" button
- [ ] **Streak & Milestones** — 30-day dot grid; milestone badges at 7/30/90-day/1-year; Discipline Stack (5 sub-streaks: Sunrise, Training, Voice Rite, Earth, Nourish — tracked independently)
- [ ] **Body Metrics** — weight / waist / feel; saves to `daily_logs.body_metrics`
- [ ] **Workout Logger** — AM + PM sessions, intensity, feel; saves to `daily_logs.workout`
- [ ] **Weekly Check-in** — free-text input sent to ANCESTRA; response displayed
- [ ] **Today's Meals** — reads 7-Day Meal Plan from `protocols.meal_plan` by today's day name; shows AM Primer + PM Feast with done checkboxes + rating + swap notes + tomorrow preview strip; day badge showing "Day X"; saves to `daily_logs.meal_log`
- [ ] **Today's Training** — reads 7-Day Training Programme from `protocols.training_programme` by today's day name; shows AM Session + PM Session with done checkboxes + tomorrow preview strip; day badge; saves to `daily_logs.training_log`

**Full-width cards (build in Phase 2):**
- [ ] **Ancestral Warrior Wisdom** — 15 wisdoms across warrior cultures (Spartan, Maasai, Samurai, Viking, Zulu, Stoic, Aztec, Apache, Lakota, Maori, Celtic, Mongol, Persian, Bushido, Roman); deterministic day-of-year rotation (same wisdom for all pioneers on same date); browse prev/next arrows; Share button to clipboard; library structured to expand to 60+ entries without code changes
- [ ] **Country Flame Card** — gradient panel above Pioneer Blueprint Card; shows pioneer's nationality flag + country name + 2-line viral hook from `COUNTRY_HOOKS` map (123 countries); Share button to clipboard
- [ ] **Pioneer Blueprint Card** — avatar + starseed + warrior lineage + galactic signature + HD type + BMI + key stats
- [ ] **ANCESTRA Daily Message** — generated once/day via cron, cached; displayed at top of ANCESTRA on first open
- [ ] **Moon Phase + Sunrise/Sunset** — sunrise/sunset from stored lat/long (city fallback table in CLAUDE.md); moon phase from date calc
- [ ] **Ancestral Wisdom Quote** — 15 rotating quotes (static array, deterministic by day)
- [ ] **Daily Ancestral Quiz** — 1 question per day (static bank)
- [ ] **Sleep Optimisation Protocol** — display from `protocols.sleep_protocol`
- [ ] **Daily Motivation Mantra** — 3-round conviction system; saves to `daily_logs.mantra`
- [ ] **Gratitude + Manifestation** — side by side; saves to `daily_logs.gratitudes` and `daily_logs.manifestation`
- [ ] **Manifestation Architecture** — 7 rotating daily prompts; speak aloud via Web Speech API
- [ ] **Resonance Frequency Activator** — pioneer's solfeggio Hz; binaural / mono toggle; 1 / 5 / 11 min durations
- [ ] **Biorhythm Intelligence** — Physical 23-day / Emotional 28-day / Intellectual 33-day cycles from birth_date
- [ ] **Biological Age Gap** — protocol-adjusted age estimate (formula: chronological age − protocol adherence offset)
- [ ] **Ancestral Voice Rite** — 7-step guided voice activation; mic waveform visualiser
  - Step 1: Sacred Hum (60s)
  - Step 2: Ancient Toning A–E–I–O–OM (60s)
  - Step 3: Ancestral Singing (90s) — free-form singing, connects to lineage music
  - Step 4: Daily Decree (manual)
  - Step 5: Frequency Chant (60s)
  - Step 6: Lineage Invocation (manual) — speaks to ancestral lineage with personalised text showing ethnicity + warrior lineage
  - Step 7: Power Declaration (manual)
- [ ] **Pioneer Tribe** — shared community feed from `tribe_posts`; post + like
- [ ] **Today's Galactic Activation** — Tzolkin/Dreamspell Kin, Solar Seal, Galactic Tone, daily decree, power-day highlight if pioneer's own Kin is active today; uses Galactic Signature from `blueprints.galactic_signature`
- [ ] **Today's Hermetic Principle** — 7 principles cycling Mon–Sun; pioneer's chosen hermetic_principles highlighted when it's that principle's day
- [ ] **Gene Keys Daily Frequency** — today's transit Gene Key calculated from sun ecliptic position; Shadow/Gift/Siddhi display; pioneer's Life's Work Key + Venus Key highlighted when matched; daily contemplation; power-day banner when transit matches pioneer's keys
- [ ] **Activation Heatmap** — 84-day (12-week) Sun–Sat grid of daily completion percentages; 5 colour levels (empty → gold for 100%); click cell to jump to that day's log entry; footer stats: perfect days · active days · avg activation %
- [ ] **Celebrations Modal** — full-screen overlay with confetti burst (90 pieces) + C-major triad chime (C5/E5/G5/C6 via Web Audio); localStorage dedup key prevents re-fire; triggers: perfect 12/12 day, streak milestones (7/14/21/30/60/90/100), sub-streak milestones (7/21/30/60/90)

**Bottom (full-width):**
- [ ] **30-Day Integration Path** — 5 phases, 3 tasks/day, XP rewards; state from `integration_path` (lives exclusively in the dashboard)

### 11. Data Hooks (TanStack Query)
- [ ] `useBlueprint()` — fetches `blueprints` for current user, subscribes to status changes
- [ ] `useProtocols()` — fetches `protocols` for current user
- [ ] `useDailyLog(date)` — fetches or creates today's `daily_logs` row
- [ ] `useUpdateChecklist()` — mutation to update `daily_logs.checklist`
- [ ] `useUpdateBiometrics()` — mutation to update `daily_logs.biometrics`
- [ ] `useUpdateWorkout()` — mutation to update `daily_logs.workout`
- [ ] `useUpdateBodyMetrics()` — mutation to update `daily_logs.body_metrics`
- [ ] `usePioneerScore()` — fetches `pioneer_scores` for current user
- [ ] `useIntegrationPath()` — fetches `integration_path` rows for current user
- [ ] `useTribePosts()` — fetches `tribe_posts`, subscribes to new posts via Realtime
- [ ] `useTodayMeals()` — reads today's meal from `protocols.meal_plan` (by day name from start_date)
- [ ] `useTodayTraining()` — reads today's training from `protocols.training_programme` (by day name from start_date)
- [ ] `usePioneerMeta()` — fetches `pioneer_meta` (start_date, dash_card_settings)
- [ ] `useAncestralWarriorWisdom()` — resolves today's wisdom from 15-entry static array by day-of-year; exposes prev/next navigation with index state
- [ ] `useCountryFlame()` — resolves nationality flag + hook text from COUNTRY_HOOKS map
- [ ] `useGeneKeysTransit()` — calculates today's active Gene Key from sun ecliptic position
- [ ] `useGalacticActivation()` — today's active Kin from Tzolkin + checks if it matches pioneer's own Kin
- [ ] `useSubStreaks()` — reads/writes 5 sub-streak counters from `pioneer_meta`

---

## Verification

- [ ] Log in as two different test users — confirm completely different Alias, Colour, Warrior Lineage on each dashboard
- [ ] Tick each checklist item → DB updates → score widget updates without full page refresh
- [ ] Navigate to each pillar page — content loads correctly from `nine_pillars` JSON
- [ ] Protocols tab: meal plan, training, supplement stack all display correctly
- [ ] Pioneer Score formula correct: tick 12 checklist items + enter biometrics → score calculated as Activation(40%) + Biometric(40%) + Streak(20%)
- [ ] XP tier label updates correctly as XP accumulates
- [ ] All 33 dashboard cards render without error (data or skeleton state)
- [ ] Day-of-Protocol shows correct day number (generate Blueprint, advance system clock 3 days, confirm Day 4 appears)
- [ ] Day-of-Protocol rotates correctly after Day 7 (Day 8 = Day 1)
- [ ] Protocols tab: today's day is highlighted in both meal plan and training grids
- [ ] Mobile layout (375px): dashboard is usable, readable, no overflow
- [ ] **Real iPhone test (Safari):** `http://[mac-local-ip]:3000` — connect phone to same WiFi as your Mac
- [ ] Slow network simulation: loading skeletons appear, no blank screens
- [ ] `npx tsc --noEmit` — 0 errors

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout -b phase-2/dashboard` (from updated `main` after Phase 1 merge)
2. **Commit as you go:** `feat(phase-2): dashboard shell + blueprint identity`, `feat(phase-2): 33 dashboard cards`, `feat(phase-2): pioneer score + XP tiers`, etc.
3. **Before pushing:** `npx tsc --noEmit` (0 errors)
4. **Push:** `git push -u origin phase-2/dashboard`
5. **Run `/review`** — fix all findings before PR
6. **Open PR:** Title = `Phase 2 — Pioneer Dashboard`
7. **PR body:** what was built, link to this plan file, confirmation that Verification checklist is complete
8. **Review + approve** (both founders)
9. **Squash merge to `main`** → delete branch

---

## Pioneer Pilot — Run After Phase 2 Merges

**Do NOT proceed to Phase 3 until pilot feedback is collected.** The pilot tells you what to build next. Phases 3–5 order may change based on what pioneers actually needed most.

### Cohort
3–5 pioneers. Profile:
- Health-conscious, not technical — they'll report what's broken without knowing why
- Committed daily user — needs to open the app every morning for 2–3 weeks
- Diverse eating styles: at least one carnivore, one ancestral/omnivore
- At least one female pioneer
- At least one pioneer with children (tests the children field)
- Someone who gives brutal honest feedback, not polite feedback

### How to run it

**Week 1 — Onboarding (on a call)**
- Generate their Blueprint with them present (voice or video call)
- Walk through the dashboard live — what each card does, how to use it
- Set the expectation: "Open this every morning before your phone. 5 minutes."
- Give them a simple daily log: 3 questions only
  1. What did you use today?
  2. What was missing or broken?
  3. What confused you?

**Weeks 2–3 — Independent daily use**
- No handholding. Let them use it.
- Collect daily logs passively (WhatsApp voice note, simple Google Form)
- Flag anything mentioned more than twice = confirmed friction point

**End of Week 3 — Debrief call (30 min)**
- What became habit vs what they skipped
- What they wanted that wasn't there
- This becomes the feature priority input for Phases 3–5

### What to track
- Which dashboard cards get opened daily (ask directly — no analytics yet)
- Whether ANCESTRA gets used and for what topics
- Whether Voice Rite gets done
- Mobile vs desktop friction points

### Mobile access for external pioneers
- Same WiFi as your Mac: `http://[mac-local-ip]:3000`
- External pioneers (different network): `ngrok http 3000` → gives a public HTTPS URL (free tier sufficient)
- For permanent access: deploy to Vercel (already in the tech stack)
- Voice Rite and mic access require HTTPS — use ngrok or Vercel, not plain HTTP

### Output
Use the pilot debrief to set the Phase 3–5 build order. The current order (ANCESTRA → Daily Engagement → Scanner) may change based on what pioneers actually asked for. Build whichever phase addresses the highest-friction finding first.
