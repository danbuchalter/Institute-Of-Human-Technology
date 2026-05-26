# DASHBOARD SPECIFICATION
## IHT Skills File — All 20+ Cards

---

## FORM ANCESTRY FIELDS (Updated Apr 21 2026)

The generator form now has 5 ancestry fields:
1. `#feth` — Ethnicity / Ancestry (primary, required)
2. `#feth-mom` — Mother's Ancestry (optional)
3. `#feth-dad` — Father's Ancestry (optional)
4. `#feth-region` — Grandparents' Region / City (optional)
5. `#feth-lang` — Heritage Languages (optional)

All 5 are combined into `heritageStr` in `generateProtocol()` and injected into 4 protocol prompt locations (Pillar 9 SOUL MISSION, ANCESTRA system prompt, Mindset protocol, Sovereign Schedule).

All fields have `autocorrect="off" spellcheck="false" autocapitalize="words"`.

---

## ANCESTRA SCOPE (Updated Apr 21 2026)

ANCESTRA is a full life guide, not just a health advisor. Her system prompt includes a SCOPE block:

> "You are a full life guide — not just health. When this pioneer asks about relationships, marriage, family, love, emotions, career, purpose, or personal challenges, engage with the same depth and warmth as you would health questions."

Relationship and life questions are handled with full engagement — not deflected.

---

## DASHBOARD STRUCTURE

The dashboard has two states:
- **Empty state** (`id="dash-empty"`): shown when no protocol generated. Prompts pioneer to generate.
- **Active state** (`id="dash-content"`): shown when `pioneerData` and `fullProtocol` exist.

Dashboard header shows: Pioneer Code | Pioneer Name | Season + Protocol Active | Alias

---

## CARD ORDER (Morning → Evening Flow — Updated Apr 20 2026)

### Grid cards (2-col, top section)
1. Daily Goal Setting ← set your mission first thing
2. Breath Session + Mudra ← morning activation
3. Daily Activation Tracker ← track the full day
4. 9-Pillar Protocol Cards ← protocol access
5. Hormetic Challenge ← push comfort zone
6. Biometric Self-Tracking ← daily check-in sliders
7. Warriors Creed ← midday spoken decree
8. Streak & Milestones ← momentum tracking
9. Body Metrics ← weight/waist logging
10. Workout Logger ← training log
11. Weekly Check-in ← Sunday reflection + ANCESTRA response

### Full-width cards (single column, below grid)
1. Pioneer Blueprint
2. ANCESTRA Daily Message
3. Moon Phase
4. Ancestral Wisdom Quote
5. Daily Ancestral Quiz
6. Sleep Optimisation Protocol
7. Daily Motivation Mantra ← spoken 3 rounds
8. Gratitude + Manifestation (side by side row)
9. Manifestation Architecture
10. Pioneer Tribe
11. 30-Day Integration Path ← bottom of dashboard

---

## CARD LIST & SPECIFICATIONS

### 1. Pioneer Blueprint Card
**Purpose:** Identity summary — who this pioneer is at the deepest level
**Extracts from protocol:**
- Pioneer Alias (searches for "YOUR PIONEER ALIAS:" or "PIONEER ALIAS:")
- Starseed origin (searches for "starseed origin" or "primary lineage")
- Warrior lineage (searches for "WARRIOR LINEAGE:" or "YOUR WARRIOR")
- Ancestry terrain (from `pioneerData.ethnicity`)
- BMI + BMI status
**Always shows:** Eye colour, height, weight, blood type, age (correctly calculated)
**Age calculation:** Must check if birthday has passed this year: `if(month < 0 || (month === 0 && day < birthDay)) age--`
**Avatar (updated Apr 21 2026):** 130×192 portrait canvas (`border-radius:12px`). Full-body bezier humanoid figure (head ellipse, torso, arms spread ~30°, hips/legs). Effects: specular shine, heart energy core radial gradient at chest, spine/collarbone/rib/hip/arm energy lines, 12 power ring dots around figure perimeter, aura haze background, subtle grid. Pioneer's resonance colour used as glow tint. Power level increases as tracker items completed.

### 2. ANCESTRA Daily Message
**Purpose:** Personal daily message from ANCESTRA, freshly generated each day
**API call:** Claude Sonnet, max_tokens: 200, cached daily by date string
**Refresh button:** Deletes cache, regenerates
**Caching key:** `anc-daily-[date]`

### 3. Moon Phase Card
**Purpose:** Current moon phase with ancestral protocol guidance + sunrise/sunset times
**Calculation:** Julian day calculation from current date → 8 phases
**Shows:** Phase name, emoji, specific guidance, sunrise time, sunset time, daylight hours, location label
**Phases:** New Moon → Waxing Crescent → First Quarter → Waxing Gibbous → Full Moon → Waning Gibbous → Last Quarter → Waning Crescent
**Sunrise/Sunset logic (3-tier fallback):**
1. Pioneer's stored latitude/longitude (from form) — instant
2. Browser geolocation (5s timeout)
3. Open-Meteo Geocoding API — geocodes pioneer's city name (e.g. "Cape Town") → lat/lon → NOAA sun calculation
**Elements:** `#card-sunrise`, `#card-sunset`, `#card-daylight`, `#sun-location-label`
**Also updates:** `#tg-dawn-time` and `#tg-sunset-time` in the Today's Protocol timeline

### 4. Ancestral Wisdom Card
**Purpose:** Daily wisdom quote from ancestral teachers
**15 quotes** covering ancestral health, fasting, sun, water, earth, soul
**Rotates:** Next button cycles through. Random start index.
**Sources:** Hippocrates, Aristotle, IHT Ancestral Wisdom, Jeffrey Tsoutsos

### 5. Daily Activation Tracker
**Purpose:** 12 daily protocol activations to check off
**Items:**
1. 💧 Hydrate — 500ml spring water + sea salt (Wake)
2. ☀️ Morning sun — face to sunlight, no sunglasses, 10+ min (+5m)
3. 🌿 Barefoot grounding on earth, grass, or sand (+15m)
4. 🌬️ Morning breath stack — full protocol (+25m)
5. 💪 AM training or morning movement — fasted (+45m)
6. 🥩 AM Primer — ancestral nutrition, hit protein target (AM)
7. 🧠 Speak your name frequency decree and Warriors Creed aloud (Mid)
8. 🏃 PM kinetic flush — 45-90 minutes of movement (PM)
9. 🍖 PM Anchor — ancestral nutrition, hit PM protein target (PM)
10. 🌙 Screens off at sunset — no phone, no blue light (Sunset)
11. 📓 Journal entry locked — daily reflection completed
12. 🧬 Integration Path — today's integration step completed
**Power bar:** Updates as items checked. Feeds Pioneer Score.
**Storage:** `pioneer-tracker` — array of completed indices
**Body score indices:** 0,1,2,4,5,7,8 (Hydrate, Sun, Grounding, Training, AM Primer, PM Flush, PM Anchor)
**Streak trigger:** Auto-increments streak when all 12 items completed. `streak-date` key prevents duplicate increments same day.
**Achievements:** `perfect_day` badge unlocks at >= 12 completions.

### 6. 9-Pillar Protocol Cards
**Purpose:** Quick access to each pillar from the pioneer's protocol
**Interaction:** Click pillar → extracts and displays that pillar's content from protocol
**Regex extraction:** `PILLAR[^\n]*{key}[\s\S]*?(?=## PILLAR|## SOVEREIGN|## 7-DAY...)`
**Shows:** Bullet points from protocol text, max 10 bullets

### 7. Weekly Protocol Plans Card (FULL WIDTH)
> ⚠️ **DEPRECATED (Apr 2026):** This card has been replaced by dedicated cards in the Protocols Tab (cards 22-25). The full meal plan and training programme are no longer generated inside the protocol text. The protocol has only a NUTRITION & TRAINING SNAPSHOT (4 sentences) pointing pioneers to the Protocols tab. Do not use this card.

### 8. Today's Mudra Card
**Purpose:** Daily ancestral hand position with SVG illustration
**Rotation:** Day of year mod 7 (different mudra each day)
**Shows:** SVG hand illustration, name, tradition, hold duration, what it activates
**Note:** "Hold during your morning breath session"

### 9. Breath Session + Mudra Card (combined)
**Purpose:** Guided breath sessions with eyes-closed female voice guidance and today's mudra
**4 modes with fixed rounds:**
- Box Breathing 4-4-4-4 — 5 rounds
- 4-7-8 Nervous System Reset — 5 rounds
- Physiological Sigh — 5 rounds
- 🎵 Vagus Hum — 3 rounds (purple button)
**Visual:** Circle border changes colour per phase. Countdown inside. Round counter shows "Round X of N".
**Stops automatically:** Session ends after N rounds. Circle turns green. Shows "✓ Complete — N rounds".
**Female voice (Web Speech API):**
- On start: mode-specific spoken intro + round count. "Close your eyes."
- Each phase: phase name spoken aloud (Inhale, Hold, Exhale, etc.)
- On complete: "Session complete. Well done, Pioneer."
- Voice selection: targets Samantha/Karen/Victoria/Moira/Tessa/Fiona/Zira (female English)
**Mudra strip (built in):** Today's mudra SVG, name, tradition, and hold time shown inside the card below the mode buttons. "Hold this mudra during your session." Mudra is day-of-year rotating from mudras array.
**Note:** Standalone mudra card removed — content now lives in this combined card.

### 10. Daily Goal Setting Card
**Purpose:** Set today's mission/goal with conviction level
**Levels:** Warrior | Sovereign | Superhuman | Recovery
**Input:** Textarea for goal text
**Storage:** `pioneer-goal-[date]` — `{text, level}`
**Displays:** Today's day of week

### 11. Biometric Self-Tracking Card
**Purpose:** Daily energy/sleep/mood/hunger check-in
**Sliders:** Energy 1-10, Sleep 1-10, Mood 1-10, Hunger 1-10
**Auto-saves:** On change (debounced)
**Storage:** `bio-[date]`
**Feeds:** Pioneer Score calculation

### 12. Hormetic Challenge Card
**Purpose:** Daily ancestral challenge to push comfort zone
**10 challenges:** Cold shower, Push AM meal, 20min barefoot, Full body sun, Fasted sprint, Cold plunge, Extended breathwork, Screen-free evening, Nature walk no phone, OMAD today
**Random start.** "New Challenge" button randomises. "Complete" button marks done.

### 13. Warriors Creed Card
**Purpose:** Pioneer's personal creed spoken aloud daily
**Extraction:** Searches protocol for `WARRIORS CREED` section, extracts lines
**Speak aloud:** Web Speech API — reads creed with deliberate pace
**Storage:** `warriors-creed` (cached after first extraction)

### 14. Streak & Milestones Card
**Purpose:** Track consecutive days of protocol adherence
**Visual:** 30-day dot grid (filled = completed days)
**Milestones:** 3 days (Pioneer), 7 days (Warrior), 14 days (Ancestor), 30 days (Sovereign)
**Storage:** `pioneer-streak` — integer

### 15. Daily Motivation Mantra Card
**Purpose:** Personalised daily mantra, spoken 3 times with increasing conviction
**Generation:** API call, max_tokens: 120, cached daily
**3-round system:**
- Display: Show mantra, prompt to read it. Button: "Begin — say it out loud"
- Round 1: Each line displayed. "Round 1 — Say each line out loud with intention"
- Round 2: Lines larger/bolder. "Round 2 — Louder. Feel it in your body."
- Round 3: Lines gold/teal. "Round 3 — Maximum conviction. Speak it like you already are it."
- Done: Green confirmation. Saved to storage.
**Storage:** `mantra-[date]` (lines array), `mantra-done-[date]` (boolean)
**CRITICAL:** `generateDailyMantra()` must be called in `buildDashboard()`

### 16. Manifestation Architecture Card
**Purpose:** Daily manifestation journaling — building the vision over time
**Daily prompts:** 7 rotating prompts (one per day of week)
**Input:** Textarea with speak aloud button
**History:** Shows last 7 days of entries
**Storage:** `manif-arch-[date]`

### 17. Body Metrics Card
**Purpose:** Track weight, waist, and subjective feel over time
**Inputs:** Weight (kg), Waist (cm), How do you feel dropdown
**Trend display:** Shows 7-day weight change with colour (loss=green for loss goals, red for muscle goals)
**Storage:** `metrics-[date]`

### 18. Workout Logger Card
**Purpose:** Log AM and PM training sessions
**Inputs:** AM session description, PM session description, intensity (1-10), feel dropdown
**History:** Last 5 sessions displayed
**Storage:** `workout-[date]`

### 19. Weekly Check-in Card
**Purpose:** Weekly reflection reviewed by ANCESTRA
**Inputs:** Biggest win, biggest challenge, adherence level
**ANCESTRA response:** Generated and displayed inline
**Shown:** "Due Sunday" indicator

### 20. Pioneer Tribe Card
**Purpose:** Community feed — pioneers sharing wins and insights
**Posts:** Saved with shared=true (visible to all users)
**Shows:** Pioneer name + alias, post text, timestamp
**Input:** Text area + post button
**Storage:** `tribe-[timestamp]` with `shared: true`

### 21. Gratitude Card
**Purpose:** Daily gratitude practice
**Input:** Textarea

### 22. Resonance Frequency Activator Card
**ID:** `#freq-card`
**Purpose:** Play pioneer's personal solfeggio frequency as binaural or mono tone
**Frequency:** Extracted from protocol text (regex for Hz value), or derived from pioneer colour hue via `solfeggioMap` (396–963 Hz)
**Modes:** Binaural (left/right channel split, +10Hz right) or mono
**Durations:** 1 min / 5 min / 11 min
**Visual:** Pulsing `.freq-ring` with Hz display, solfeggio name, intention text
**XP:** Awarded on completion
**Dashboard Customise toggle:** ✅

### 23. Biorhythm Intelligence Card
**ID:** `#biorhythm-card`
**Purpose:** Daily biorhythm reading based on days since birth
**Cycles:** Physical (23-day), Emotional (28-day), Intellectual (33-day)
**Shows:** % value + trend arrow + colour for each cycle; insight line based on combination; 30-day canvas chart with 3 bezier lines + today marker
**Function:** `buildBiorhythmCard()`, `drawBiorhythm(daysSinceBirth)`
**Dashboard Customise toggle:** ✅

### 24. Biological Age Gap Card
**ID:** `#bio-age-card`
**Purpose:** Protocol-adjusted biological age estimate
**Adjustments:** streak (−0.5/week, max −4), eating style (−1.5 ancestral/−1 keto), XP level (up to −1.5), 14-day biometric average
**Shows:** Chronological age vs biological age, gap delta, factor breakdown
**Function:** `buildBioAgeCard()`
**Dashboard Customise toggle:** ✅

### 25. Ancestral Voice Rite Card (Added Apr 22 2026)
**ID:** `#voice-rite-card`
**Purpose:** Daily 5-step guided voice activation — vagus nerve stimulation through humming, toning, spoken decree, frequency chant, and power declaration
**Design:** Dark campfire aesthetic (`linear-gradient #1a0e05 → #0f1a1a → #0a1520`), animated CSS flames (3 layers + core + log + glow, flicker keyframes at 1.4s/1.1s/0.9s)
**5 steps:**
1. The Sacred Hum (60s timed) — mouth-closed hum; 12 XP
2. Ancient Toning A–E–I–O–OM (60s timed) — vowel sequence; 12 XP
3. Your Daily Decree (manual) — pioneer's actual decree from protocol; 12 XP
4. Frequency Chant (60s timed) — resonance Hz plays as reference drone; 12 XP
5. The Power Declaration (manual) — first line of Manifestation Architecture from protocol; 12 XP
**Mic waveform:** `getUserMedia` → `AudioContext` → `AnalyserNode` (fftSize 256) → canvas. Orange when active, faint white when silent.
**Voice detection:** Amplitude > 4 = active. Campfire flames speed up. "⟡ Voice Active — Vagus Nerve Engaged ⟡" shown.
**Atmosphere audio:** Steps 1–3, 5: 40Hz sub-drone (gain 0.02). Step 4: resonance frequency (gain 0.05).
**Protocol extraction:** Step 3 → `getVrDecreeText()` (regex `DAILY DECREE...I am...`). Step 5 → `getVrDeclarationText()` (regex `MANIFESTATION ARCHITECTURE...I am...`). Both fall back to default sovereignty text if no protocol.
**Daily persistence:** `voice-rite-[date]`; "✓ Done today" badge. "RITE AGAIN" button restarts via `startVoiceRite(true)` (force=true bypasses done check).
**XP:** 12 per step, 60 total
**Dashboard Customise toggle:** ✅

---

## PROTOCOLS TAB CARDS

### P1. Sovereign Daily Schedule
**Purpose:** Fully bio-individualised daily operating system
**Function:** `buildSovereignSchedule()` — reads actual sunrise from `#card-sunrise` DOM element
**Wake time:** Early bird = sunrise −35 min; Standard = −15 min; Night owl = at sunrise

### P2. 7-Day Meal Plan
**Purpose:** Full ancestral meal plan extracted from stored meal plan cache or generated
**Function:** `buildMealPlanDashboard()`

### P3. 7-Day Training Programme
**Purpose:** Weekly training schedule
**Function:** `buildTrainingDashboard()`

### P4. Cellular Purification & Hormesis Protocol
**Function:** `buildPurificationDashboard()`

### P5. Hormone Optimisation Protocol
**Function:** `buildHormoneProtocol()`

### P6. Mindset & Consciousness Protocol
**Function:** `buildMindsetProtocol()`

### P7. Sleep Optimisation Protocol
**Function:** `buildSleepProtocol()`

### P8. Movement Catalogue
**Purpose:** 6 colour-coded movement categories
**Categories:** Sacred Dance (gold), Martial Arts (red), Nature Movement (green), Ancestral Sport (cyan), Flow Arts (purple), Ancestral Strength (gold)
**IHT Biphasic Law callout block at bottom**

### P9. Immune Modulating Protocol Card (Added Apr 22 2026)
**ID:** `#immune-card`
**Purpose:** Ancestral immune activation protocol for when pioneer feels under the weather
**Always visible:** No protocol dependency — available from day one
**Design:** Red-accented card (`rgba(220,38,38,.05)` bg, red border)
**Phase 1 (0–24h, red badge):**
- Bone broth fast / OMAD only
- Vitamin C 3–5g whole food or liposomal (noted as the one food-first exception — body can't synthesise it)
- Raw honey + ginger + turmeric + lemongrass paste
- Elderberry 15ml 3× daily
- Olive leaf extract 500mg 2×
- Pelargonium (Umckaloabo) — as directed
- Oregano oil 3 drops under tongue 3×
- Hydrate: sea salt + lemon + fresh ginger water
- Cold shower (innate immunity signal), sunlight 20–30 min, nasal breathing only, sleep by 20:30, zero training, EMF off (phone aeroplane mode)
- ELIMINATE: sugar, alcohol, seed oils, processed food, dairy (except A2 butter/ghee), cold drinks
**Phase 2 (days 2–5, gold badge):**
- Liver 150g daily, bone broth 2–3 cups, colostrum 2 tsp, soft-boiled eggs 4–6, garlic raw crushed 2–3 cloves
- Wim Hof breathwork 3 rounds AM (not if fever), steam inhalation eucalyptus/oregano, gentle sunlight walk, sauna 20 min (no cold plunge yet), 9–10h sleep, silence and stillness
**Phase 3 (return, green badge):**
- Day 1 back: walk only. Day 2: light 30 min. Day 3: 50% intensity. Full protocol Day 5+
- Probiotics AM fasted, continue bone broth 5 days, reintroduce ancestral foods
- Reflection journal: what was the body signalling?
**ANCESTRA quote:** "You are not getting sick — you are getting stronger."

### P10. Monthly Evolution Protocol
**ID:** `#evolution-card`
**Purpose:** Monthly protocol evolution based on 7-question reflection + 30-day biometric averages
**Shown when:** Protocol exists (same as `protocols-content`)
**7 questions:** Energy, sleep, body composition, training, mind, struggle, goals
**API:** Streams evolved protocol with original protocol (6000 chars) + answers + biometric summary
**Sections output:** Evolution Assessment, What You've Proven, Protocol Upgrades, The Remaining Edge, This Month's Prime Directive, Message from ANCESTRA
**XP:** 100 on completion
**Cache:** `evo-result-[month]`
**Storage:** `pioneer-grat-[date]`

### 22. Manifestation Card
**Purpose:** Daily manifestation statement
**Input:** Textarea
**Storage:** `pioneer-manif-[date]`

---

## PROTOCOLS TAB — CARDS (Apr 2026 Architecture)

> All cards in the Protocols Tab generate via **separate API calls** with their own cache keys. They do NOT extract from `fullProtocol`. Each has a ↻ Regenerate button. Caches are cleared when protocol is regenerated.

### P1. Sovereign Daily Schedule
**Purpose:** Pioneer's time-based daily operating system from wake to sleep
**ID:** `#sovereign-schedule-card` / `#sovereign-schedule-body`
**Function:** `buildSovereignSchedule()` — async API call, max_tokens: 900
**Cache key:** `pioneer-schedule`
**Render:** `renderScheduleLines()` — time-stamp grid: cyan JetBrains Mono time | black action text
**Empty state:** "Generate your protocol first to unlock your Sovereign Daily Schedule"
**Regenerate:** `regenerateSchedule()` — clears cache, re-calls buildSovereignSchedule()
**Note:** Completely removed from main protocol (saves ~400 output tokens in protocol generation)

### P2. 7-Day Sovereign Meal Plan Card (FULL WIDTH)
**Purpose:** Pioneer's complete 7-day personalised meal plan
**ID:** `#meal-plan-card` / `#meal-plan-body`
**Function:** `buildMealPlanDashboard()` — async API call, generates separately (not extracted from protocol)
**Cache key:** `pioneer-meal-plan`
**Regenerate:** `regenerateMealPlan()` — clears cache, re-calls builder
**Empty state:** "Generate your protocol to see your 7-day meal plan"

### P3. 7-Day Training Programme Card (FULL WIDTH)
**Purpose:** Pioneer's complete 7-day training schedule
**ID:** `#training-plan-card` / `#training-plan-body`
**Function:** `buildTrainingDashboard()` — async API call, generates separately
**Cache key:** `pioneer-training-plan`
**Regenerate:** `regenerateTrainingPlan()`

### P4. Cellular Purification & Hormesis Protocol Card (FULL WIDTH)
**Purpose:** Complete 12-modality cellular purification protocol
**ID:** `#purification-card` / `#purification-body`
**Function:** `buildPurificationDashboard()` — async API call, max_tokens: 1800
**Cache key:** `pioneer-purification`
**Render:** `renderPurificationLines()` — 2-col grid: CINZEL gold modality name | science + frequency + local facility
**Modalities:** Sauna · Cold plunge · Contrast therapy · Lymphatic activation · Spa day · Float tank · Red light therapy · Castor oil packs · Acupuncture · Shinrin-yoku · Sound therapy · Holotropic breathwork
**Regenerate:** `regeneratePurification()` — clears cache, re-calls builder
**Note:** Main protocol now has 2-sentence reference only → full content lives here

### P5. Hormone Optimization Protocol
**Purpose:** Male or female hormonal optimisation protocol — triggered when appropriate
**ID:** `#hormone-card` / `#hormone-body`
**Function:** `buildHormoneProtocol()` — async API call
**Trigger logic:** `(isMale || isFemale) && (age >= 30 || libido <= 7 || sexKeywords.test(healthText))`
**Cache keys:** `pioneer-hormone-male` / `pioneer-hormone-female`
**Format:** Action-directive protocol (bold action first, 1 brief sentence why, specific frequencies/dosages)
**Badge:** ACTIVATED badge shown when triggered
**Sections (male):** Testosterone Crisis | Endocrine Disruptor Elimination | Ancestral Nutrition | Solar Protocol | Strength Training | Cold Therapy | Circadian Rhythm | Lifestyle Eliminations | Herbs | Testosterone Mandate
**Sections (female):** Female Hormone Crisis | Endocrine Disruptor Elimination | Ancestral Nutrition | Oestrogen Balance | Progesterone Support | Solar Protocol | Strength Training | Thyroid Support | Female Herbs | Feminine Sovereignty

### P6. Movement Catalogue Card (Added Apr 20 2026)
**Purpose:** Ancestral movement library — 6 colour-coded categories of ancestral movement practices
**Location:** Protocols tab, after Sleep Optimisation Protocol card
**Categories (with `.mov-tag` CSS colour pills):**
- 🌀 Sacred Dance & Rhythm (gold) — African dance, Capoeira, tribal movement, ecstatic dance, salsa/tango
- ⚔️ Martial Arts & Combat (red) — BJJ, Muay Thai, wrestling, boxing, Krav Maga, sword training
- 🌿 Nature Movement (green) — trail running, barefoot hiking, ocean swimming, tree climbing, parkour
- 🏹 Ancestral Sport (cyan) — spear throwing, stone carry, rucking, sled push, tire flip
- 🌊 Flow Arts (purple) — yoga, tai chi, qi gong, vinyasa, animal flow
- 🏔️ Ancestral Strength (gold) — cave dips, rock lifting, log carries, sandbag work, heavy carry
**Footer:** IHT Biphasic Law callout — "Every pioneer is built for both explosive power AND fluid grace. Never specialise into one. Your ancestors were hunters, warriors, healers, and dancers."
**No API call needed** — static content card

### P8. 30-Day Integration Path Card (FULL WIDTH) — NOW IN DASHBOARD
> **Architecture change (Apr 19 2026):** This card has been moved from the Protocols Tab to the bottom of the Pioneer Dashboard, after Pioneer Tribe. It is no longer in the Protocols tab.
**Purpose:** Progressive daily habit integration — one new practice per day for 30 days
**ID:** `#integration-path-card`
**Function:** `loadIntegrationPath()` — reads all 30 day completion states from storage
**Hero banner:** Current day number, phase name, today's focus title + description, progress bar (X/30)
**Complete button:** `completeIntegrationDay()` — saves to storage, awards 15 XP, re-renders
**Phase accordion:** 5 phases, current phase auto-expanded, chevron toggle
**Phases:**
- 🌿 Week 1 — Ancestral Foundations (meals, sun, grounding, breathwork, seed oils)
- 🏔️ Week 2 — Environment Detox (phone curfew, Wi-Fi, lighting, bedroom, nature, screens)
- ⚡ Week 3 — Movement & Cold (walks, Wim Hof, cold showers, fasting, training)
- 🌙 Week 4 — Mind & Spirit (silence, screen-free, sunrise/sunset, gratitude, sauna, cold plunge)
- ✦ Days 29-30 — Integration Complete (pillar audit + DMT/ancestral life welcome message)
**Day 30 message:** Contains the DMT/pineal truth — every practice activates the molecule of consciousness. Welcome to your ancestral life.
**Interactive tasks (updated Apr 21 2026):** Each day has a `tasks` array with 3 specific actionable tasks. Rendered as individual checkboxes. Day auto-completes 400ms after all 3 tasks are checked — awards 15 XP, marks day done. Per-task persistence key: `iht_int_day_X_t_Y`.
**Phase colour map (Apr 21 2026):**
- Ancestral Foundations: teal `#00c8b4`
- Environment Detox: purple `#7c3aed`
- Movement & Cold: green `#16a34a`
- Mind & Spirit: gold `#b8860b`
- Integration Complete: silver `#c8dae8`
**Storage keys:** `iht_int_day_1` through `iht_int_day_30` — value '1' = complete. Per-task: `iht_int_day_X_t_Y` — value '1' = task checked.
**Reset:** Confirmation prompt → deletes all day + task keys → re-renders from Day 1
**XP reward:** 15 XP per day completed (auto-triggered when all 3 tasks checked)

---

---

## JOURNEY LOG — PIONEER POWER PROFILE

A persistent banner at the top of the Journey Log view (above the date selector). Visible every time the log is opened. Loads from storage on each open.

**ID:** `#power-profile-card`
**Function:** `loadPowerProfile()` — called when switching to log view
**Shows:**
- 🔥 Streak count (large Cinzel number) + fire emoji (🔥 = 7+ days, 🔥🔥 = 14+, 🔥🔥🔥 = 30+)
- Total XP (large Cinzel number in teal)
- XP Level tier name (displayed in teal below XP)
- Days Active (equal to streak count)
- Next streak milestone label
- Level progress bar (gradient teal→gold, fills proportionally to next tier)
- 30-slot streak dots grid (gold = completed days, grey = remaining)

**XP Level Tiers:**
| Level | XP Range |
|-------|----------|
| Initiate | 0–99 |
| Pioneer | 100–299 |
| Warrior | 300–599 |
| Sovereign | 600–999 |
| Ancestor | 1,000–1,499 |
| Legend | 1,500+ |

**Storage read:** `pioneer-streak`, `pioneer-xp`

---

## PIONEER SCORE CALCULATION

```
Pioneer Score = Activation Score (40%) + Biometric Score (40%) + Streak Bonus (20%)

Activation Score = (completedItems / totalItems) × 40
Biometric Score = ((energy + sleep + mood) / 30) × 40
Streak Bonus = min(streakCount × 2, 20)

Total = round(activation + biometric + streak) — max 100
```

---

## JOURNEY LOG AUTO-UPDATE

When any of these are saved, the Journey Log should refresh if currently visible:
- Biometrics saved → log updates
- Workout logged → log updates
- Metrics logged → log updates
- Goal set → log updates
- Gratitude saved → log updates
- Manifestation saved → log updates
- Mantra spoken 3 times → log updates
- Tracker item completed → log updates

Implementation: after each save, check `if(document.getElementById('view-log').classList.contains('on')) loadLogForDate(document.getElementById('log-date-select').value);`
