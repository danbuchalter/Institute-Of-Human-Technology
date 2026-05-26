# IHT PLATFORM — PHASE PLAN TO PRODUCTION
## Institute of Human Technology | Complete Roadmap
### Version 1.0 | April 2026

---

## OVERVIEW

**3 phases from current state to world-class production platform.**

- Phase 1 — Bug Fixes, Backend Polish & Content Completion (2-3 weeks)
- Phase 2 — Frontend Redesign & UX Excellence (2-3 weeks)
- Phase 3 — Production Infrastructure, Security & Launch (2-3 weeks)

Total estimated: 6-9 weeks to full production launch.

---

# PHASE 1 — BUG FIXES, BACKEND POLISH & CONTENT COMPLETION

> Goal: Every feature works perfectly. Zero bugs. Zero broken flows. Every pioneer gets a complete, accurate protocol. ANCESTRA is fully calibrated.

---

## 1.0 COMPLETED — CORE PROTOCOL ENGINE (Apr 14–18 2026)

- [x] Fix "Can't find variable: age" error — age now declared in generateProtocol() after calcProtein()
- [x] Fix protocol hanging indefinitely — outer try-catch wraps entire generateProtocol() body
- [x] Fix model name — updated to `claude-sonnet-4-6` (was invalid claude-sonnet-4-20250514)
- [x] Fix font/formatting — fmt() now wraps text blocks in `<p>` tags so Cinzel/Lora CSS applies
- [x] Fix h2 heading size — bumped to 13px Cinzel bold (was 11px)
- [x] Move 7-day meal plan and training programme to Dashboard cards — protocol now has 4-sentence NUTRITION & TRAINING SNAPSHOT only
- [x] Add Cellular Purification & Hormesis Protocol as dashboard card and protocol section
- [x] Add Nature threading throughout all 9 pillars
- [x] Trim Pillar 4-9 prompt instructions for conciseness (reduce token count)
- [x] Trim ANCESTRAL GENETICS section (5 bullets → 3-4 sentence paragraph)
- [x] Remove MEAL ADAPTABILITY GUIDE from prompt (no longer relevant with dashboard cards)
- [x] Add DMT/pineal gland truth to Pillar 9 prompt
- [x] Add AbortController with 120s timeout on protocol fetch
- [x] Add 30-Day Integration Path dashboard card (5 phases, 30 days, XP rewards)
- [x] Add Day 30 DMT/ancestral life integration message
- [x] Fix sunrise/sunset — add Open-Meteo geocoding fallback from pioneer city name

---

## 1.05 COMPLETED — ARCHITECTURE SPLIT & TOKEN OVERHAUL (Apr 18 2026)

- [x] Protocols Tab created — separate from Dashboard, holds all actionable plans
- [x] Navigation restructured: Generator | Dashboard | Protocols | ANCESTRA | Log
- [x] Hormone Optimization Protocol card added to Protocols tab (male + female versions)
- [x] Libido slider added to form → feeds hormone trigger + protocol prompt
- [x] Resonance Colour Decode added to Pillar 9 / Soul Signature prompt
- [x] buildMealPlanDashboard() — rewritten as async API call with caching (no longer extracts from protocol)
- [x] buildTrainingDashboard() — same
- [x] buildSovereignSchedule() — rewritten as async API call (removed from main protocol entirely)
- [x] buildPurificationDashboard() — rewritten as async API call, 12-modality structured grid render
- [x] Regenerate buttons added to Schedule + Purification cards
- [x] All new caches cleared when protocol regenerated (pioneer-schedule, pioneer-purification)
- [x] ◆ VIEW IN PROTOCOLS TAB callout — detected in fmt(), rendered as teal Cinzel styled block
- [x] Pillars 1, 2, 3 — expanded with structured opening truth + 4 bullet-point protocol items
- [x] Pillar 7 — 3 named sections with actual decree language, manifestation declarations
- [x] Pillar 8 — TRIBAL PROTOCOL as 4 bullet points with local specifics
- [x] Pillar 9 — DMT TRUTH 4-5 full sentences + 4 fully developed named sections
- [x] Sovereign Daily Schedule removed from main protocol (→ Protocols tab only, saves ~400 tokens)
- [x] Cellular Purification reduced to 2 sentences in main protocol (→ Protocols tab, saves ~800 tokens)
- [x] Exclusion/Toxin Protocol — 1 powerful paragraph + ◆ callout (saves ~300 tokens)
- [x] Local Food Sourcing — ultra-tight 5-line format (saves ~200 tokens)
- [x] max_tokens: 14,000 → 16,000
- [x] Hormone protocol instruction — changed to action-directive format (not essay)

---

## 1.06 COMPLETED — DEMO POLISH & BUG FIXES (Apr 20 2026)

- [x] Sovereign Daily Schedule — full bio-individualisation (actual sunrise/sunset, food specifics per eating style, training style mapped, ancestry reference injected)
- [x] Human Design — replaced 3 self-select dropdowns with 4 diagnostic questions (pioneer answers, Claude derives type/authority silently)
- [x] Dashboard reordered to morning→evening flow (Goal → Breathwork → Tracker → Pillars → Hormetic → Biometrics → Creed → Streak → Metrics → Workout → Check-in)
- [x] Movement Catalogue card added to Protocols tab (6 colour-coded categories: Dance, Martial Arts, Nature, Sport, Flow, Ancestral Strength)
- [x] Journey Log auto-update — submitCheckin() now calls refreshLogIfVisible() (last missing save function)
- [x] Today's Meals card fix — async fallback reads pioneer-meal-plan HTML cache, parses DOM table, extracts today's AM/PM meals
- [x] Profile load DOB fix — fillForm() now syncs hidden #fd field after populating 3 visible DOB fields
- [x] Achievements — perfect_day threshold updated to >= 12; mantraDays counter added to storage; Mantra round 3 awards 15 XP + increments counter
- [x] Streak auto-increment — fires when all 12 tracker items completed; streak-date prevents duplicate same-day increments

---

## 1.07 COMPLETED — LIVE TESTING POLISH & INTEGRATION PATH REDESIGN (Apr 21 2026)

- [x] Ancestry form expanded — 4 new optional fields (Mother's, Father's, Region, Languages) → combined `heritageStr` in protocol prompt
- [x] Silver Surfer avatar — full rewrite: 130×192 portrait canvas, bezier full-body humanoid figure, energy lines, heart core glow, 12 power ring dots, pioneer resonance colour as aura tint
- [x] Protein calculation bug fixed — Devine ideal weight substitution removed; `var calcWeight = weight;` always uses actual body weight
- [x] Autocorrect set correctly on all form fields — off for name/alias/location/occupation/ancestry, default for notes/goals
- [x] Wake time from actual sunrise — `buildSovereignSchedule()` reads `#card-sunrise` DOM, applies chronotype offset (early −35m, standard −15m, night owl 0m)
- [x] White basmati rice added as final carb option — priority: butternut → pumpkin → carrots → white basmati rice (well-rinsed). Updated in 4 protocol prompt locations.
- [x] ANCESTRA full life coach scope — SCOPE block added to system prompt: relationships, marriage, family, love, emotions, career, purpose all within ANCESTRA's domain
- [x] Human Design type selector added — `<select id="fhd-type">` with 5 types. Explicit type selection feeds directly into Pillar 9. Diagnostic questions used as fallback when type unknown.
- [x] 30-Day Integration Path — phase-based colour scheme (teal/purple/green/gold/silver for 5 phases)
- [x] 30-Day Integration Path — 3 interactive tasks per day, checkboxes, auto-complete when all 3 ticked (400ms delay), per-task persistence (`iht_int_day_X_t_Y`), 15 XP on completion

---

## 1.09 COMPLETED — LIVE TEST WITH HENKUS, GALACTIC SIGNATURE & DASHBOARD HARDENING (Apr 23 2026)

- [x] Galactic Signature — full Tzolkin/Dreamspell 260-day calculator (`calcGalacticSignature()`). Auto-calculates from DOB field. Stored in profile. Blueprint card stat row. Injected into Protocol Pillar 9 (SOUL MISSION + STARSEED ACTIVATION).
- [x] HD chart display fix — extraction length limit raised 250 → 800 chars. Type-only display (splits on ` — `). Henkus's HD now visible on dashboard.
- [x] HD guessing prevention — form copy updated: dropdown only if confirmed by official reading. Default option changed. Warning note added.
- [x] Meditation voice — Web Speech API wired into `startMedPhase()`. Female voice preference (Samantha/Karen/Moira). Calm delivery settings. Cancel on exit.
- [x] Mantra fallback — personalised 3-line fallback rendered from pioneer name when API fails (4xx/429).
- [x] Quiz + Quests isolation — both wrapped in `setTimeout(0)` + try-catch, immune to upstream `buildDashboard()` errors.
- [x] Sunrise/sunset immediate load — `geocodeAndApply()` fires immediately on load; geolocation override runs in parallel.
- [x] 30-Day Integration Path card redesign — dark gradient background, teal border, new visible header, red Reset button, all inactive state contrast bumped to readable levels.

---

## 1.25 COMPLETED — S31 PROTEIN ENGINE v2 + ANCESTRA REBUILD + INSCRIBED TRANSMISSIONS + FORM/BLUEPRINT POLISH (May 16 2026 — Session 31)

- [x] **Protein Engine v2** — bio-individual math (10 stacking modifiers including libido + age-60+ + eating-style absorption coefficient), 1.5-2.0 g/kg male / 1.2-1.7 g/kg female hard ceilings on final daily grams, 45/55 split aligned with per-meal leeway by design, OMAD 1.1× body weight, hand method (1 palm ≈ 28g protein). Fixed the legacy cap bug where modifiers were decorative.
- [x] **Pillar 4 "Ancestors did not count calories" manifesto** — 3-paragraph opening in protocol output, Hand Method legend (Palm/Cup/Thumb/4-Tips/Fist), per-meal grammar paragraph with ballparks-not-laws framing, personalised palm targets
- [x] **NEW Protein Intuition dashboard card** — visual palm icons (integer-half math), AM/PM tap-to-mark, +12 XP per meal, daily streak when both eaten, calibration day counter (Day X of 14), grams fade after Day 14 leaving palms only, phase-aware mantra, hand legend
- [x] **ANCESTRA full visual rebuild** — dropped iMessage bubble, Cormorant Garamond italic 18px transmission text, gold drop-cap, dark transmission canvas, tone-aware eyebrow (SPEAKS/WHISPERS/REMEMBERS/CHALLENGES/AWAKENS/ASKS) with mood halo colour shifts, flame avatar replaces hex, 14 ambient gold + cyan flecks, lineage-aware welcome, lineage-aware quick-picks
- [x] **ANCESTRA full context visibility** — removed 10K-char Blueprint truncation, all 25+ pioneer fields injected, protein engine snapshot, cached meal plan + training plan + purification + hormone protocols, live XP/tier/streak state, last 4 inscribed transmissions
- [x] **ANCESTRA web_search tool enabled** — `web_search_20250305` with max 3 uses per conversation, system prompt teaches her to use it sparingly only for time-sensitive info
- [x] **✦ Inscribe Transmission action** per ANCESTRA message — saves to storage, awards +8 XP, records to Chronicle
- [x] **NEW Inscribed Transmissions card** in Pioneer Log — dark gold gradient, tone-aware eyebrow + flame per item, smart relative timestamps (JUST NOW / 2 DAYS AGO / "12 MAY 2026"), Cormorant italic text, ↺ Release action, auto-refreshes on inscribe
- [x] **ANCESTRA voice wave indicator** — 8 animated gold bars + "SHE SPEAKS" Cinzel label appear under her message when voice mode is on and she's speaking; tied to TTS utterance lifecycle (onstart/onend/onerror)
- [x] **ANCESTRA mid-flight mood detection** — eyebrow + mood class re-evaluated every ~24 frames during streaming; flips from "ANCESTRA LISTENS" to actual tone after 40 chars, locked after 200 chars to prevent late flicker
- [x] **Questionnaire deep polish** — new poetic step captions, Cinzel-aware focus labels, ◈ glyph + Cinzel section labels, sacred-CTA Next button (animated gold border on hover), Cinzel Back button, replaced last Orbitron with Cinzel, mobile collapse under 480px
- [x] **Blueprint typography polish** — body line-height 2.05 → 1.92, warmer body colour, stronger drop-cap glow, full mobile typography scaling for h2/h3/body/decree/stanza/table
- [x] **Foundational protein rules saved to memory** — `feedback_protein_rules.md` locks Jeffrey's spec
- [x] **Jeffrey profile updated** — 60kg/44/B+/heavy lifting/build muscle, with calculated targets (120g daily / 54g AM / 66g PM / 66g OMAD)

## 1.24 COMPLETED — S30 BILLION-DOLLAR WOW PASS: THRESHOLD + DECODE + TIER LADDER + EPIC LEVEL-UP + AMBIENT (May 15 2026 — Session 30)

- [x] Threshold doorway page wow-layer — 9-Pillar preview constellation that ignites gold one-by-one (220ms stagger, hover tips), 6 cycling ancestor lineage whispers (4.8s rotation), 26 ambient gold/cyan particles rising through the canvas, "SCROLL FOR MORE" hint, em-dash → middle dot in CTA
- [x] Decode countdown ritual — 9 Judge sigils (Light · Air · Water · Nutrition · Earth · Movement · Mind · Tribe · Soul) ignite with single audio dings (ascending pentatonic C4→C6) at every 1-second mark across the 10s ritual; final triumphant chord at BLUEPRINT DECODED moment; 22 ambient flecks; heartbeat halo behind countdown numbers; persistent AudioContext
- [x] TIER LADDER expanded 7 → 9 tiers (zero breaking changes — added above existing) — Alpha Beast (8000 XP, ⟁) and Eternal Mythos (16000 XP, ∞); each xpLevels entry now carries a glyph field
- [x] NEW Path of Ascension dashboard card — full visible 9-tier ladder, current/unlocked/locked states, "YOU ARE HERE" rotated marker, gold progress rail to next tier, Eternal Mythos cosmic shimmer, mobile responsive, registered in dashCardDefs as default-on, browser-verified at multiple XP states
- [x] Warrior Pill + Sovereign Tier banner + Journey Logbook auto-sync — all existing tier renderers auto-pick up the 9-tier expansion via xpLevels.length; updateWarriorPill rewritten to prefer in-memory totalXP
- [x] EPIC LEVEL-UP celebration — luLevels shadow system DELETED, checkLevelUp now reads canonical xpLevels (single source of truth); cinematic overlay with shimmering animated border (hue-rotate), breathing tier glyph, 32 gold + cyan particles, NEWLY UNLOCKED block, big Cinzel SPEAK ALOUD decree per tier, Next Ascension hint, button retitled "I AM [TIER] →", multi-layer audio (chord + 4-note arpeggio), confetti
- [x] Dashboard ambient breathing layer — streak number ember pulse, streak items hover lift, active streak fire breath, ritual cells glow pulse, zone divider halo breathe, d-card hover elevation, mantra gold ripple
- [x] Form cinematic polish — input focus glow + smooth transitions, form title cyan pulsing dot, wizard active step circle 3px gold ring + 20px halo + breathing animation
- [x] Blueprint stream reveal cascade — each h2 section enters with bpSectionRise keyframe (fade + translateY), staircase delay 0/0.18/0.30/0.42/0.54/0.66s, h2 hover expands trailing line
- [x] Protocol motion layer — hover lift -3px + 18px elevation shadow, accent rule grows to 5px on hover, soft glow blooms on accent rule (8px blur), Roman numeral letter-spacing 4px → 5px on hover

## 1.23 COMPLETED — S29 EXTENSIONS: PROTOCOL CATEGORY-FEEL + DASHBOARD LEGACY LIFTS + WISDOM/CHECK-IN (May 14 2026 — Session 29 ext 1-3)

- [x] Protocol category-feel CSS layer — 5 categories (rhythm/fuel/cellular/spirit/special) with distinct animations + atmospheres while preserving uniform shell
- [x] CSS collision fix — scoped all 18 fmtProtocol selectors under `.proto-unified` so legacy static proto-section/proto-tile styling no longer overridden
- [x] All 11 protocol cards tagged with appropriate category modifier classes
- [x] Duplicate Daily Ancestral Quiz card removed (orphan stubs kept for back-compat)
- [x] Hormetic Challenge lifted — `hormetic-card-pro` with cream-amber gradient, pulsing badge, ⚡ Cross the Edge button, +10 XP via cardRitual('hormetic'), Edge-crossed completion banner
- [x] Daily Biometrics lifted — `bio-card-pro` with red→amber→green slider gradients, gold-bordered thumbs, Cinzel 16px values, 4 live insight chips (Low/Steady/Strong/Apex via bioTier helper), streak chip
- [x] Daily Activation Tracker lifted — `tracker-card-pro` with gold streak chip + hover-lift items + done-state gradient
- [x] Closing Wisdom lifted — `wisdom-card-pro` parchment scroll with cream-amber gradient, top/bottom hairline borders, Cinzel ornament, Playfair 20px italic centred quote
- [x] Weekly Check-in lifted — `checkin-card-pro` violet Sunday-rite gradient + 200px radial halo + 5 adherence chips replacing dropdown + violet Cinzel submit button + new `pickCheckinAdh(val, btn)` helper

## 1.22 COMPLETED — DASHBOARD WORLD-CLASS PASS + UNIFIED PROTOCOL GRAMMAR + BLUEPRINT NAV (May 14 2026 — Session 29)

- [x] Resonance Frequency parent card — consolidates freq + biorhythm + bio-age + gene-key into 4-tab interface with live signature line
- [x] Streak Spine consolidation — Achievements folded inside (Card Rituals + Milestones + Achievements sections)
- [x] Today's Cosmic Activation — 3-layer tap-through (energy → affirmation → embody), replaces Tzolkin + Hermetic, ✦ Seal awards XP + streak + chronicle event
- [x] Today's Mission upgrade — 5 curated one-tap missions + custom textarea, intensity tag (⚔️/👑/🔱/🌿) syncs with goal-level
- [x] Warriors Creed restructure — line-by-line spoken ritual via Begin the Rite, each stanza pulses + speakable, completion seals the day
- [x] Logger / Training upgrade — intensity slider with live tier (Recovery/Steady/Warrior/Maximum), feel chips, 7-day intensity heatmap, streak tag
- [x] Today's Quests upgrade — 3 pillar rings light up by completion, Sovereign Day banner when all 3 done with +30 bonus
- [x] Pioneer's Journal polish — streak chip in header, wordcount, autosave flash indicator
- [x] Pioneer Tribe upgrade — 4 post-type chips (Win/Question/Encouragement/Lesson), charcount, active-pioneers tag
- [x] Chronicle event infrastructure — taxonomy (11 entries) + recordChronicleEvent + renderChronicleFeed, wired into all S28 seal points
- [x] Mobile responsive sweep — all S29 cards collapse cleanly at 375px (verified)
- [x] Bug + optimization pass — 28 new S29 fns defined, zero console errors, dashCardDefs collapsed 22→18
- [x] Unified protocol renderer — fmtProtocol(text, opts) parses ## SECTION + WHEN/HOW/WHY/STACK grammar into proto-section/proto-tile blocks
- [x] 4 worst protocol prompts rewritten to emit unified grammar — Cellular Purification, Male Hormone, Female Hormone, Mindset/Soul, Sleep
- [x] Blueprint section navigator + reading progress — floating right-rail with section anchors, scroll-synced current-section highlight, mobile collapse
- [x] Cinematic XP burst celebrations — gold particles + "+N XP" Cinzel + background flash for awards ≥10, 15+ particles for awards ≥15
- [x] Direction-aware questionnaire transitions — forward slides right, back slides left, auto-focus first empty input, haptic vibration

## 1.21 COMPLETED — TWO-TAB REBUILD + FORM PANEL + AKASHIC + WARRIOR PILL (May 8 2026 — Session 26)

> Five-item structural session bringing the remaining surfaces up to S25's standard. Strategic audit + implementation across Ancestra, form-result waiting panel, Daily Log → Journey Logbook, Akashic Records prompt + dashboard, warrior tier indicator on dashboard NOW-bar.

### Ancestra polish
- [x] Header rebuilt with crescent-cradled-flame hex glyph (62px SVG, radial gold inner glow, 4s breathing animation)
- [x] Title 20px Playfair → 30px Cinzel with 6px tracking
- [x] New eyebrow "She Who Remembers" + Cormorant italic tagline "She remembers what you forgot."
- [x] Status reformatted (em-dash stripped, Λ rendered cyan inline)
- [x] Stream loop rewritten — `requestAnimationFrame` paced render queue at ~120 chars/sec, 600ms typing-dot hold before first reveal
- [x] `sanitizeAncestra()` strips em-dashes, en-dashes, double-hyphens at intake (third safety net beyond prompt + sanitised history/TTS)
- [x] Cyan blinking caret class during stream
- [x] max_tokens 400 → 500
- [x] Prompt rules: 2-3 short paragraphs separated by blank line, 60-110 word target, em-dash ban hardened
- [x] System prompt + 5 welcome/chip strings cleaned of em-dashes

### Form waiting panel
- [x] Beehive `hex-cluster` (6 petals + 1 core) deleted from CSS, static HTML, and dynamic clearForm reset
- [x] Replaced with `.rb-hex` SVG: single 172px hexagon with 6 separately-cycling edge colours (cyan → gold → purple → pink → green → orange) via -1s phase-offset rbCycle keyframes
- [x] White Λ glyph centered with drop-shadow glow
- [x] `.iht-trio` row of 3 hex-framed glyphs: 🧬 DNA helix (cyan) · human silhouette (gold) · radiating sun (orange) with BLOODLINE · BODY · SOURCE labels
- [x] 4.5s phased breathing animation per cell

### Daily Log → Journey Logbook
- [x] Tab `📓 Daily Log` → `📜 Journey Logbook`
- [x] Header rebranded; em-dash stripped from tagline
- [x] Three chronological act dividers (THE PIONEER · THE EVIDENCE · THE CHRONICLE) with Cinzel gold eyebrow + Cormorant subtitle
- [x] `.warrior-hero` card 2-column grid with 240×264 layered Warrior Evolution SVG + tier ladder + rainbow XP bar + tier blessing
- [x] **Both `xpLevels` arrays consolidated** into one 7-tier definition: Initiate (0) · Pioneer (100) · Warrior (250) · Sentinel (500) · Sovereign (1000) · Ancestral Master (2000) · Living Mythos (4000). Each tier carries `eco` + `blessing` fields. Eliminated conflicting 6/8-tier shadow declarations.
- [x] Single layered SVG architecture — `data-min-tier` (cumulative additions: aura, armor, helmet, weapon, cape, crown, sacred geometry, cosmic stars) + `data-only-tier` (ecosystem swap: sapling → garden → forest → forest+river → jungle+lake → mountains+sea → Earth+galaxy spiral). One render function toggles visibility.
- [x] Tier ladder renders all 7 with current/unlocked/locked states, pulsing gold dot on current
- [x] Rainbow XP gradient (cyan/gold/pink) mirrors form-panel rainbow hex for visual continuity
- [x] Chronicle card + graceful empty state shipped (wiring deferred to post-test triage)
- [x] Em-dashes stripped from streak history, biometric trends, log empty state, XP toasts, pp-streak-fire fallback

### Akashic Records Prayer
- [x] New Pillar 9 subsection `### THE AKASHIC PRAYER` directive — 5 first-person present-tense lines following `I am / I inscribe / I release / I receive / I become` pattern
- [x] fmt() regex catches `AKASHIC PRAYER:` block, renders as `bp-akashic-prayer` card with `✧ THE AKASHIC PRAYER ✧` eyebrow, INSCRIPTION title, italic Cormorant prayer lines, "SPEAK ALOUD · INSCRIBED IN THE ETERNAL FIELD" footer
- [x] `.bp-akashic-prayer` CSS — deep purple/midnight gradient, gold border, dual radial corner glows
- [x] Dashboard Zone V `Akashic Inscription` card placed between Mantra and End-of-Day Gratitude (ritual flow: speak truth → inscribe identity → reflect)
- [x] `extractAkashicPrayer()` parses protocol, `renderAkashicInscription()` populates card + gates button, `markAkashicInscribed()` awards 15 XP and locks until next calendar day
- [x] Wired into `buildDashboard()`

### Warrior pill on Dashboard NOW-bar
- [x] `.warrior-pill` CSS matching NOW-pill grammar — gold border, glowing Λ glyph, Cinzel tier name, JetBrains Mono "XP · Roman of VII"
- [x] `dash-now-bar` restructured with left-flex group wrapping both pills, Customise on right
- [x] `goToJourneyLogbook()` clicks Logbook tab on pill click
- [x] `updateWarriorPill()` reads `pioneer-xp`, finds tier in xpLevels, renders pill text
- [x] Wired into `buildDashboard()` AND `awardXP()` for live cross-surface sync (XP grants instantly update both pill and avatar if mounted)

### Sandbox / preview architecture
- [x] Investigated launch.json swap to live-serve from working dir → blocked by macOS sandbox at syscall level
- [x] Recreated `/tmp/iht_serve.py` (sandbox-compatible) with `Cache-Control: no-store` headers + silent logging
- [x] Background `cp -p` mtime watcher running — auto-syncs working file → /tmp on save
- [x] New memory note `project_preview_serve.md` documents constraint + watcher pattern

### Open carryovers (test next session)
- [ ] **Live API generation test on Daniel's profile** — now with full S25 + S26 surface coverage including AKASHIC PRAYER 5-line cadence validation, warrior tier vocabulary, and Dashboard Akashic Inscription extraction
- [ ] Spring tide ACTIVE-NOW visual state (need full/new moon date) — S25 carryover
- [ ] Mobile responsive (still only desktop verified across S25 + S26)
- [ ] Dashboard Gene Keys card carryover (post-stream parse) — S24 carryover
- [ ] Warrior Wisdom library expansion to 60+ entries — S23/S24/S25 carryover
- [ ] Chronicle feed milestone wiring — S26 carryover, ~1-2h job
- [ ] Em-dash sweep across non-Logbook/non-Ancestra surfaces — S26 carryover (filed as spawn-task chip)

---

## 1.32 COMPLETED — WORLD-CLASS BLUEPRINT AUDIT + VEDIC + NUMEROLOGY + PERSONALITY ARCHITECTURE (May 17–18 2026 — Session 32)

> The convergence session — every wisdom tradition humanity has produced is now reading the pioneer simultaneously. Full Blueprint renderer audit. Two new astrology/personality systems shipped. Real-tab testing surfaced 3 bugs + 1 SW caching root cause — all fixed.

### Live bugs caught & fixed
- [x] Λ glyph invisible on empty state (white-on-cream → gold #b8860b)
- [x] Blueprint nav rail leaking onto empty state — added cleanup in form-reset path + `.result-empty` guard in `buildBlueprintNav`
- [x] Pillar nav labels mashed ("PILLAR 1LIGHT") — read `pillar-num` + `pillar-title` separately, join with " · "
- [x] Service Worker cache-first on HTML shell → switched to network-first; cache bumped to `iht-shell-v2-s32`. No more "shipped but invisible" loop.
- [x] EXECUTIVE STANZA + AKASHIC PRAYER regex terminator bug — lookahead failed at end-of-input. Padded `t` with `\n\n` before block-level regex.
- [x] h2 entrance animation bouncing on every streaming token — added `.streaming` class suppression + 90ms throttled re-renders.

### Threshold + Empty State — interactivity
- [x] Killed dead "Scroll for more" prompt (pointed nowhere)
- [x] 6 clickable progress dots under cycling whispers (4.4s auto-rotate, click-to-jump resets timer)
- [x] Slide-up + fade transition (was pure crossfade)
- [x] Empty state trio sigils made interactive `<button>` elements with hover lift + focus-visible
- [x] Click sigil → reveals 1-line transmission below; auto-cycles every 5.4s when idle
- [x] Form-driven sigil ignition: name+DOB → Bloodline lights cyan; height+weight → Body lights gold; goals → Source lights amber
- [x] 3 progress dots beside CTA mirror state; dynamic CTA copy ("Two Sigils Awakened · One Remains" etc.)

### Blueprint renderer — world-class audit pass
- [x] Canon-anchor chip ("300,000 YEARS", "OMAD") — FIRST OCCURRENCE ONLY (was every instance)
- [x] Ancestral Law cards — bulleted laws with `**ALLCAPS HEADING:**` auto-elevate to ⚔ cards with gold Cinzel header
- [x] Pull quote — 25px Cormorant italic + ✦ ornaments breaking top/bottom hairlines + 38px curly quotes
- [x] h3 — 11px Cinzel cyan with ◈ glyph prefix + gradient trail
- [x] h4 — 10px gold Cinzel with ◇ glyph prefix
- [x] Tables — modernized: rounded container, no internal grid, gold uppercase header band, striped rows, hover, strong=gold, Cormorant body
- [x] List bullets — soft gold halo dot (replaces em-dash that was colliding with body em-dashes)
- [x] Integration Vow — ⚔ glyph eyebrow ("⚔ Integration Vow")
- [x] Executive Stanza — radial gold blush background, ✦ ⬡ ✦ ornaments above + below, 23px italic
- [x] Daily Decree paragraph — 24px italic gold centerpiece with ✦ ornaments breaking hairlines
- [x] Warriors Creed paragraph — 20px Cormorant italic, centered, drop-cap reset
- [x] One-Line Protocol — dual radial halos (gold + cyan), gold rails flanking eyebrow, 26px white italic, gold border
- [x] Akashic Prayer — brighter violet/gold radials, 21px italic, ✶ glyphs, 4 lines render after regex fix
- [x] Protocol redirect callouts — protocol NAME is the headline (17px Cinzel), "◆ VIEW IN PROTOCOLS TAB →" small CTA below; whole card clickable, hover lift + arrow slide

### NEW Wisdom Traditions Convergence opening
- [x] Mythic stanza at top of Blueprint naming every lens (Greek myth · Spartan · Lithuanian Romuva · Western astrology · Vedic Jyotish · Mayan Tzolkin · Chinese BaZi · Numerology · Hippocratic Temperament · Enneagram · HD · Gene Keys · Galactic Dreamspell)

### NEW Vedic Jyotish engine + Blueprint section
- [x] JYOTISH engine — sidereal Sun sign (12 Rashis) + Surya Nakshatra (27 lunar mansions) + Pada (1-4)
- [x] Lahiri Ayanamsa formula corrected to J2000 reference
- [x] Compact 4-5 sentence Blueprint section weaving Rashi + Nakshatra interpretation

### NEW Numerology engine + Blueprint section
- [x] NUMERO engine — Life Path (DOB), Destiny/Expression (full name), Soul Urge (vowels), Pythagorean values
- [x] Master numbers 11, 22, 33 preserved
- [x] Compact 3-4 sentence Blueprint section with mythic specificity per number

### NEW Personality Architecture form section + Blueprint section
- [x] 4 Hippocratic Temperament cards (Fire/Choleric · Air/Sanguine · Earth/Melancholic · Water/Phlegmatic) with descriptions
- [x] 9 Enneagram archetype cards in 3×3 grid with core fear + core drive per card
- [x] Read-and-resonate UX — no prior knowledge required, anyone can answer
- [x] Single-pick toggles + getFormData wiring + fillForm restore
- [x] Compact Blueprint section with TRIPLE ELEMENTAL CONVERGENCE detection (Temperament + BaZi day-master + Vedic Rashi)

### Chinese Astrology dashboard upgrade
- [x] Card renamed "Animal Resonance" → "☯ Chinese Astrology · BaZi"
- [x] NEW Current Year banner: 🐎 YEAR OF THE YANG FIRE HORSE · 2026 · Bing-Horse Year · Fire element (Lichun-adjusted)
- [x] `BAZI.currentYearPillar()` helper added
- [x] EASTERN DESTINY prompt rewritten — opens with "Chinese astrology (BaZi · Four Pillars of Destiny)" + current year context + ally/harmony/clash relationship with pioneer's Year-pillar

### COSMIC-ZOOM ORDER updated
- [x] `NAME → NUMEROLOGY → RESONANCE COLOUR → ANCESTRAL TERRAIN → WARRIOR LINEAGE → NATIONAL FLAME → EASTERN DESTINY (BAZI) → VEDIC JYOTISH → PERSONALITY ARCHITECTURE → HUMAN DESIGN → SOUL SIGNATURE → STARSEED ORIGIN`

---

## 1.20 COMPLETED — THREE-TAB WORLD-CLASS REBUILD (May 6–7 2026 — Session 25)

> Five-item structural session across all three primary tabs. Pre-test validation pass before live API generation run with Daniel.

### Environment Card (replaces Moon & Sun)
- [x] 4-quadrant card: Sun · Moon · Weather · Tide
- [x] Sun quadrant — sunrise/sunset/daylight/location (existing NOAA calc, fixed lazy-resolution bug)
- [x] Moon quadrant — phase + name + illumination % + days to full + spring tide window with ACTIVE-NOW state
- [x] Weather quadrant — Open-Meteo Forecast API (today + tomorrow temps + WMO emoji + best 3hr training window)
- [x] Tide quadrant — Open-Meteo Marine API (next high + next low + dynamic ▲/▼ third event + range/ocean label + inland detection)
- [x] sessionStorage cache (lat|lon|YYYY-MM-DDTHH)
- [x] 27-city ENV_CITY_COORDS table including Constantia → Atlantic Hout Bay
- [x] Refresh button (↻) clears caches and rebuilds
- [x] Optimization sweep — eliminated geolocation prompt regression, deleted 109-line `loadSunTimesCard()`, removed 8 hidden DOM stubs + 6 dead CSS rules (~150 lines dead code removed)

### Pioneer Dashboard Zone Re-architecture
- [x] Six chronological zone dividers with elegant SVG line-art glyphs (Threshold · Sky Check · Warrior's Word · The Day Begins · Evening Reflection · Tribe & Momentum)
- [x] Time-aware NOW pill at top — live clock + zone label + glyph (refreshes every 60s)
- [x] Active-zone glow — current zone divider gets cyan border, halo, 1.06× scale + glyph stroke recolour
- [x] Ambient time-of-day tint via `--ambient-tint` CSS var per zone
- [x] Pulled Environment + closing Wisdom out of hero-right column
- [x] Environment promoted to standalone full-width Zone II
- [x] Closing Wisdom relocated to Zone VI bottom (closing reflection)
- [x] Warrior Wisdom repositioned from top → upper-middle Zone III (per Jeffrey: daily warrior inspiration BEFORE action, not closing card)
- [x] Phase Reminder banner deleted (zone structure replaces it)
- [x] Customise button moved to top strip, paired with NOW pill

### Protocols Tab Unified Visual Grammar
- [x] New `.proto-card` framework with shared hero strip + accent left-rule
- [x] 11 accent palettes via CSS vars (cyan/gold/red/deepgold/blue/purple/violet/midnight/green/scarlet/silver) — one per protocol, no mixing
- [x] One typography stack across all 11: Cinzel headers + Inter body + JetBrains Mono timestamps
- [x] All 11 protocol cards converted to unified hero strip + Roman numeral eyebrow + glyph circle (Sovereign Schedule I, Meal Plan II, Training III, Fasting IV, Purification V, Hormone VI, Mindset VII, Sleep VIII, Movement IX, Immune X, Evolution XI)
- [x] **Fasting card body completely rebuilt** with unified components — 1 callout, 3 sections, 2 grids, 5 tiles, 4 numbered steps. Killed ~600 lines of antiquated bespoke inline-styled markup.
- [x] Component vocabulary: `.proto-callout`, `.proto-section`, `.proto-grid-2/3`, `.proto-tile`, `.proto-step`, `.proto-note`, `.proto-badge`, `.proto-regen`

### Decoded Blueprint Elevation Pass
- [x] **EXECUTIVE STANZA** — 4-line mythic verse opener with ✦ ornaments (Cormorant Garamond italic 22px, centered, max-width 620px)
- [x] **PULL QUOTE per pillar** — gold Cinzel italic 15px with hairline gold rules and double-quote ornaments
- [x] **INTEGRATION VOW per pillar** — first-person "I vow…" commitment with gold border-left and "INTEGRATION VOW" Cinzel eyebrow
- [x] **ONE-LINE PROTOCOL** — entire Blueprint distilled to one sentence in dark-gradient hero card (680px max-width) with "◈ THE ONE-LINE PROTOCOL" eyebrow + "SPEAK IT · SCREENSHOT IT · LIVE IT" sub
- [x] **Cosmic-zoom identity reordering** — closest-to-self → furthest cosmic origin: Name → Pioneer Alias → Resonance Colour → Ancestral Terrain → Warrior Lineage → National Flame → Human Design → Soul Signature → **Starseed Origin** (moved to end — the furthest reach)
- [x] **PILLAR CLOSING RULE** — Claude must output PULL QUOTE: + INTEGRATION VOW: at close of every one of the 9 pillars
- [x] 4 new fmt() regexes for Executive Stanza / Pull Quote / Integration Vow / One-Line Protocol
- [x] Drop-cap exceptions on new elements (no first-letter override)

### Open carryovers (test next session)
- [ ] **Live API generation test on Daniel's profile** — validate Executive Stanza + Pillar Closing Rule × 9 + One-Line Protocol + cosmic-zoom order all fire on real streaming response
- [ ] Spring tide ACTIVE-NOW visual state (need full/new moon date)
- [ ] Mobile responsive (only desktop verified this session)
- [ ] Dashboard Gene Keys card carryover S24 (post-stream parse)
- [ ] Warrior Wisdom library expansion to 60+ entries (carryover S23/24)

---

## 1.18 COMPLETED — INVESTOR-GRADE FORM REBUILD + WARRIOR WISDOM CARD (May 3 2026 — Session 23)

- [x] **SmartTypeahead component** — new 230-line ES5 module, replaces native `<datalist>` entirely. Single + multi modes, chip rendering with × remove, keyboard nav (↓↑ Enter Esc Backspace), free-text optional, alphabetical with sortKey override, full-width control, gold focus ring, red `st-invalid` border for validator. API: `SmartTypeahead.create({mountId,hiddenId,options,multi,allowFreeText,alphabetical,placeholder})` · `setValue` · `clear` · `flagInvalid`.
- [x] **5 fields converted to typeahead** — Nationality (single, 136 countries, alphabetical, flag preserved), Ethnicity ×4 (single, 246 lineages, free-text, **fixes Native American truncation bug**), Food Intolerances (multi chip, 32 options + free-text), Fitness & Body Goals (multi chip, 30 options + free-text), Spiritual Practice (multi chip, 30 options + free-text).
- [x] **Mandatory-field validator** — `validateMandatoryFields(data)` walks 38 required fields with conditional rules (Menstrual if Female, Children count if "yes", Hermetic exactly 3, HD all four). Hard-blocks `generateProtocol`, toast names field, jumps to step, scrolls + flags red, auto-clears.
- [x] **Toast warning style** — `showToast(msg, kind?)` auto-detects warn-style messages → red ⚠ instead of green ✓.
- [x] **10-second branded Decoding ritual** — phases 0-7s, countdown 7→3, 8→2, 9→1, 10→DECODED → fade → mount streamBody with buffered content. `tryReveal()` checks 10s elapsed AND content available. Browser-verified end-to-end with stubbed stream.
- [x] **Foundations chips** — removed "Born vaginally" + "Breastfed 12+ months" (implied by inverse).
- [x] **Pioneer Frequency hint** — bracket text 11px → 9px (kept colour swatch).
- [x] **HD copy fixes** — removed "regardless" word + deleted "Never guess your type" sentence.
- [x] **Predictive text** — explicit `autocorrect="on" spellcheck="true" autocapitalize="sentences"` on Health, Body Notes, Story textareas.
- [x] **fillForm/clearForm** — both drive SmartTypeahead instances via `setValue`/`clear` for the 8 wrapped hidden inputs.
- [x] **Ancestral Warrior Wisdom dashboard card** (Jeffrey's mid-session directive) — 15 wisdoms across cultures (Samurai, Tibetan Monk, Lakota, Spartan, Viking, Zulu, Maasai, Cherokee, Stoic ×2, Maori, Yupik, Druid, Iroquois, Sufi). Day-of-year deterministic rotation. Browse arrows + ⚡ Share button. Wired into `buildDashboard()`.

---

## 1.16 COMPLETED — QUESTIONNAIRE OPTIMISATION: HUMAN DECODER PASSES A→D (May 1 2026 — Session 21)

- [x] **Pass A — Threshold + IHT branding** — Step 0 initiation page before wizard (4 woven closing lines: "This is the doorway. Step through.", "Speak as if your ancestors are listening. They are.", "The blueprint is already encoded within you. We are simply reading it back.", "Cross the threshold. The remembering begins."). Orbitron-font institutional IHT marks placed across nav, decoder, blueprint cover.
- [x] **Pass B — Structural reframe** — Tab 4 renamed "Your Blueprint" → "Your Design". Spiritual Practice unstacked into full-width row. Anything-Else split into "Your Story" (Step 1) + "Body Notes" (Step 2). HD lead question reframed (gold callout for verified readings). HD Q2 option 3 differentiated for Splenic body-knowing. Galactic Signature redesigned: editable input → two read-only Solar Seal + Galactic Tone cards (lawoftime.org URL removed, hidden `fgalactic` retained for prompt). Hermetic Resonance: single-select → 3-cap multi-select chip pattern. Pioneer Frequency hint added.
- [x] **Pass C — Typeahead + auto-advance** — 7 shared HTML5 datalists (`dl-ancestry` 146 options including Spartan/Lithuanian/Sicilian, `dl-occupations` 50, `dl-intolerances` 26, `dl-suburbs` 32, `dl-routine` 9, `dl-life` 12, `dl-spirit` 15) wired to 10 inputs. Height/weight `bioAdvance()` auto-progresses focus when minimum length reached. Time inputs auto-advance on completion.
- [x] **Pass D — 5 tight new questions** — Foundations 15-chip multi-select (caesarean/vaginal birth, breastfed, antibiotics, vaccines, mercury fillings, metal implants, root canals, childhood gut/skin/allergies, raised outdoors / on animal foods, significant childhood trauma). Phone-at-night 6-option select (airplane mode + room → under pillow). Menstrual cycle conditional on Female. Body's loudest signal 10-chip selector. Sacred element 5-chip glyph row (Earth ⛰ / Water ≋ / Fire △ / Air ⌇ / Ether ✺).
- [x] **Protocol prompt integration** — All 6 new fields (`extraHealth`, `foundations`, `phoneNight`, `menstrual`, `signal`, `element`) wired into `getFormData()` and protocol generation prompt with weave instructions for Claude.
- [x] **Multi-select infrastructure** — `toggleHermetic()` (cap-at-3 with locked state), `toggleFound()` (multi), `toggleSignal()` (single), `toggleElement()` (single), `bioAdvance()` (numeric auto-advance), `onGenderChangeMenstrual()` (conditional visibility), `updateGalacticDisplay()` (rewritten for read-only card display). `fillForm()` and `clearForm()` updated to handle all new chip states.
- [x] **buildHermeticCard refactored** — handles comma-separated 3-principle list (`pioneerSet.split(',')`); blueprint card displays multiple principles.
- [x] **Verified end-to-end in browser** — preview_eval confirmed DOM state for all new fields. Galactic auto-display tested with DOB 1985-07-14 → "Kin 150 | White Resonant Dog". Hermetic 3-cap interaction tested. Foundations chip stack + Sacred Element row screenshots captured.

---

## 1.15 COMPLETED — DANYA LIVE TEST + FORM/BRAND BUG SWEEP (Apr 30 2026 — Session 20)

- [x] **Live Blueprint test with Danya** — full end-to-end run on rebranded RealΛI platform. Blueprint, protocols, knowledge all coherent and accurate. Glitches/structural issues flagged for tomorrow's polish pass before design phase.
- [x] **`renderMudra()` null-guard fix** — was throwing 4× `TypeError: Cannot set properties of null` per `buildDashboard()` due to missing `mudra-tradition-label` element. Wrapped 5 setters in `setText(id,val)` existence-check helper.
- [x] **Gene Keys shadow question moved to Step 4** — `fgk-shadow` was on Step 3 before HD/Hermetic context existed. Now nested at top of Gene Keys section in Step 4 where Shadow→Gift→Siddhi vocabulary belongs. Label clarified inline.
- [x] **Smoking/vaping data-drop fix** — `getFormData()` was missing `smoking` field; merged Smoking & Vaping dropdown answers were silently lost between form and protocol prompt. Added.
- [x] **`clearForm()` empty-state HTML rebuilt** — Clear button was overwriting result panel with pre-Session-19 ⬡ + "REAL AI" branding. Replaced with full RealΛI hex-cluster lockup so Clear → reset shows current branding.
- [x] **Colourful 7-hex rosette empty-state hero** — 6 outer hexes (violet/gold/blue/magenta/amber/emerald) around cyan core hex with white Λ. 160×160 SVG, exact pointy-top honeycomb geometry, staggered pulse animations. Functional but design-polish flagged ("colourful beehive" — needs slick/modern reinterpretation).

---

## 1.14 COMPLETED — RealΛI BRAND SYSTEM + MODERN TECH FEEL (Apr 30 2026 — Session 19)

- [x] **Bare Λ icon mark** — inline SVG, square caps, miter joins, ~65° apex (`viewBox="0 0 26 28"`, path `M2 26 L13 2 L24 26`). Reusable across nav, favicon, hero, decoder, ANCESTRA, Pioneer Card, dashboard cards.
- [x] **RealΛI wordmark** — `Real` + inline `.lam-glyph` SVG + `I` (Cinzel + cyan accent). Renders in nav, hero panel, result-panel header, empty-state, Blueprint cover (download + print), ANCESTRA status.
- [x] **Two-tier mark deployment** — Sovereign Glyph (gold hex + heart core) reserved for content seal (Blueprint cover, Pioneer Card center). Λ + RealΛI = platform/chrome mark.
- [x] **Page chrome rebrand** — `<title>` "RealΛI — You are the technology", apple-mobile-web-app-title "RealΛI", favicon swapped to bare-Λ data URI on black, meta description with viral hook copy.
- [x] **Modern tech-feel layer** — `@keyframes lamGlitch` (RGB channel split → cyan resolution, .55s on form-load), `@keyframes decodeLamPulse` (glitch-pulse on Λ during AI decode), `@keyframes scanLines` (1.6s linear cyan scan stripes overlay during decoder).
- [x] **Decoder engine rebrand** — eyebrow "REALΛI · DECODER ENGINE", spinner replaced with breathing Λ + scan-overlay, cyan radial ambient glow.
- [x] **Pioneer Card branding** — `drawLambdaMark` canvas helper, white Λ at top-left + "REALΛI · ANCESTRAL INTELLIGENCE" cyan label, retains gold Sovereign Glyph as content seal.
- [x] **Dashboard Good Morning card** — inline Λ icon + "powered by RealΛI" sub.
- [x] **Cyan/gold dual-accent system** — cyan (#00c8b4) = AI/decoder/processing signal · gold (#b8860b) = ancestral/pioneer/content signal. Locked in CSS tokens and applied consistently.
- [x] **Sub-streak strip restructure** — `.streak-hero` rebuilt as 2-column grid (master streak left, 5 sub-streak chips inline right), mobile breakpoint stacks vertically, dots row moved below.
- [x] **AIP-PRODUCTION.zip** refreshed with working IHT_test.html (822KB) + all spec docs.

---

## 1.13 COMPLETED — WORLD-CLASS POLISH + BRAND IDENTITY (Apr 28 2026 — Session 18)

- [x] Decode Ritual — replaced spinner with 7-phase narrated decode (~63s), pulsing glyph, gold gradient phase title, italic subtitle, animated progress bar, ancestry/code/elapsed meta chips
- [x] Empty States — Day-1 pioneer placeholders for Workout History, Tribe Feed, Body Metrics, ANCESTRA Daily Challenge, Journey Log (`.iht-empty` pattern: gold glyph + Cinzel uppercase title + Cormorant italic subtitle)
- [x] Pioneer Avatar — full Silver Surfer / chrome-luminescent rewrite. Iridescent 8-stop body gradient, sacred-geometry halo, incandescent heart core, energy-burst lightning bolts, particle field, 12-position power orbital. Baseline incandescence so even Day-1 0% pioneers see a glowing figure; progression at high power adds bursts and density
- [x] Mobile audit at 375px — env-tabs scroll horizontally below 720px, ritual stacks 1-col below 480px, env-badge hidden, API-key icon-only, font/padding tuned
- [x] Phase Reminders — dawn/midday/evening dashboard banners with phase-specific tinting (orange/gold/purple), close-to-dismiss persistence per-phase per-day, wired into `buildDashboard()`
- [x] PWA scaffolding — `manifest.webmanifest`, `sw.js` (cache-first shell, never caches API), apple-touch-icon meta, silent service-worker registration on https origins
- [x] **Brand Identity — Real A.I.** — strategic reframe: A.I. = Ancestral Intelligence. Master brand "Real A.I.", tagline "The Real A.I. is You.", architecture Real A.I. → The Blueprint → ANCESTRA → Pioneer Tribe
- [x] Sovereign Glyph logo — inline SVG (gold hexagonal ring + cross axes + cyan-white heart core radial). Wired to nav (replaces `IHT ◈ TEST`), favicon (data URL), `<title>`, apple-mobile-web-app-title

---

## 1.12 COMPLETED — TIER 1 BUG FIXES + TIER 2 RETENTION ENGINE (Apr 28 2026)

**Tier 1 — Critical bug fixes (8 of 10 confirmed; 1.4 + 1.5 false positives)**
- [x] Wizard form polish — focus rings, gold underline transitions, slide-in step animation, numbered circle progress with caption
- [x] Blueprint typography — Cinzel drop-cap (gold gradient) on opening paragraph after each h2; canonical anchor highlight on "300,000 years" and "OMAD"; ornament dividers (✦ ⬡ ✦) replacing `---`
- [x] Protocol table rendering — `.proto-tbl` class with sticky header row + sticky day column, hover, zebra, mobile reflow

**Tier 2A — World-class polish**
- [x] Wizard step circles + caption + slide animation (`goToStep` rewrite at line ~4188)
- [x] Drop-cap + canonical anchors + ornaments in markdown→HTML pipeline (line ~4337)
- [x] `renderProtocolTable` refactor with sticky day column (line ~5765)

**Tier 2B — Daily retention engine (monthly subscription readiness)**
- [x] Day-of-Protocol Hero — phase banner (Foundations / Activation / Deepening / Sovereign Threshold / Pioneer Path / Warrior Forging / Sovereign Living) with time-aware greetings + milestone callouts on days 1, 7, 14, 21, 30, 60, 90, 100
- [x] Today's Ritual — `today-glance` rebound to dynamic data: 4 phase blocks (dawn / am / mid / eve) drawn from `trackerItems`, SVG progress ring, active-phase highlighting from `new Date().getHours()`
- [x] Multi-streak engine — `SUB_STREAK_KEYS = ['sun','train','voice','nourish','earth']`, yesterday-aware `bumpSubStreak()`, dispatch via `bumpSubStreaks(trackerIdx)` in `toggleItem()`, milestone celebrations at 7/21/30/60/90
- [x] Activation Heatmap — 84-day Sun-Sat grid in journey log, daily completion snapshots written to `tracker-day-{dateString}` from `toggleItem()`, click-to-jump-to-day
- [x] Celebrations — `celebrate()` modal with `_confettiBurst()` (90 pieces, 5-color palette) and `_playCelebrationChime()` (C5/E5/G5/C6 major triad via Web Audio), localStorage `_lastCelebration:` dedupe key, fires on perfect days and streak milestones

---

## 1.11 COMPLETED — DASHBOARD BUG FIXES, PROTOCOL TRUNCATION & GENE KEYS (Apr 26 2026)

- [x] ANCESTRA double message — streaming element kept in DOM, duplicate addMsg() call removed
- [x] Meditation voice (Safari) — replaced inline getVoices() with sharedFemaleVoice system
- [x] Voice Rite AudioContext (Safari) — moved AudioContext creation to top of startVoiceRite() before any awaits + added .resume()
- [x] ANCESTRA voice Safari pre-warm — silent warm-up utterance fired synchronously on voice toggle to unlock Safari speech gate
- [x] Protocol truncation fixed — 6 secondary API calls had max_tokens too low: meal plan 1800→3500, training 1000→2000, mindset 2000→4000, sleep 1400→3000, schedule 900→1800, hormone 3500→6000
- [x] Gene Keys — form fields: birth time (optional), shadow pattern question (8 options), Gene Keys section (Life's Work key + Venus key)
- [x] Gene Keys — data collection wired (birthTime, gkShadow, gkLifeWork, gkVenus) + fillForm restore
- [x] Gene Keys — Pillar 9 integration: Claude names Life's Work key, Shadow, Gift, writes contemplation practice
- [x] Gene Keys — ANCESTRA integration: shadow + keys in system prompt, ANCESTRA gently names shadow and points to Gift when pioneer describes struggle

---

## 1.10 COMPLETED — VOICE RITE EXTENDED, WEBSITE CONTENT, BUG FIX (Apr 25 2026)

- [x] fmt() orphaned `**` fix — `t=t.replace(/\*\*/g,'')` after bold/italic conversion. Testosterone herbs glitch resolved.
- [x] Ancestral Voice Rite extended — 5 → 7 steps. New Step 3: Ancestral Singing (90s), Step 6: Lineage Invocation (manual, personalised with ethnicity + warrior lineage). `getVrAncestryInvocationText()` function added. All indices updated in `showVrStep()`.
- [x] Nose to Tail — full website section added to index.html (`isp-nose-to-tail`). Like Supports Like, organ profiles, IHT protocol.
- [x] Plant Defence Chemicals — full website section added to index.html (`isp-plant-defence`). Plant biology, 8 toxin classes, seed insight, animal foods case.

---

## 1.08 COMPLETED — VOICE ACTIVATION, IMMUNE PROTOCOL & VISUAL POLISH (Apr 22 2026)

- [x] Protocol sovereignty/hero truth — Pillar 7 INDESTRUCTIBLE MINDSET: no authority figure is coming to save you; hero/saviour complex is the deepest trap; you are the hero of your own story
- [x] Metabolic flexibility — NUTRITION & TRAINING SNAPSHOT 5th sentence: fat adaptation first → no calorie counting → once insulin-sensitive, reintroduce quality carbs post-training → metabolic flexibility as ancestral metabolic state
- [x] Immune Modulating Protocol card — `#immune-card` in Protocols tab. 3 phases: Immediate (0–24h: Vit C liposomal, olive leaf, pelargonium, oregano oil, ginger+lemongrass paste, elderberry, cold shower, EMF off), Active Support (days 2–5: liver, colostrum, Wim Hof, sauna), Return (graduated training, gut restore). Always visible. ANCESTRA closing quote.
- [x] Ancestral Voice Rite card — `#voice-rite-card` on Dashboard. Dark campfire aesthetic with animated CSS flames. 5-step guided voice activation: Sacred Hum → Ancient Toning → Daily Decree → Frequency Chant → Power Declaration. Live mic waveform via AnalyserNode. Voice detection pulses flames. 60 XP. Daily persistence. 3 bugs fixed pre-testing.
- [x] Visual polish — h2: 15px + right-fading gradient. h3: 13px + teal dot prefix. h4: Cinzel. Callout redesign (both sides rounded, readable text). Special headers: MESSAGE FROM ANCESTRA (teal ✦), WARRIORS CREED (dark ⚔), DAILY DECREE (gold ◈ 16px). Dashboard cards: Cinzel titles, box-shadow, better sub colour, more padding.

---

## 1.1 PROTOCOL GENERATOR — BUGS & ACCURACY

- [ ] Verify full protocol generates every time (all sections through MESSAGE FROM ANCESTRA)
- [ ] Verify carnivore style = zero vegetables in all 7-day meal plans
- [ ] Verify physique goal rules apply correctly to meal frequency and carb cycling
  - lose_fat: 2 meals max, 2-3 OMAD/week, zero carbs
  - lean_out: 1-2 OMAD/week, zero carbs
  - maintain: 1 OMAD/week, zero carbs
  - lean_muscle: 2-3 meals, 2-3 carb days
  - max_muscle: 3 meals, 3-4 carb days (skip if carnivore/keto)
- [ ] Verify protein calculator applies correct weight (actual vs ideal) per goal
- [ ] Verify 300,000 years used consistently (never 10,000)
- [ ] Verify training always before meals in all schedules
- [ ] Verify OMAD explained in brackets on first use
- [ ] Verify carb order: butternut → pumpkin → squash → carrots → sweet potato → white potato → rice
- [ ] Verify beetroot noted as occasional exception only
- [ ] Verify Pillar 1: wake time 30-45 min before sunrise (not pioneer's stated time)
- [ ] Verify Pillar 2: three breath sessions (AM + midday + evening)
- [ ] Verify Pillar 3: water as energy/coding, Newlands Spring for Cape Town
- [ ] Verify Pillar 7: 300,000 years throughout
- [ ] Verify Pillar 8: family connection monthly
- [ ] Verify exclusion list includes: no smartwatches, no antibiotics, no cold/flu meds
- [ ] Verify colour significance decoded in soul section
- [ ] Verify Cape Town local sourcing: Aranya Zicht, LA Farms, Ryan Boone, Spa Seapoint, Eggcelent Eggs, All About Sheep, Wellness Warehouse, Faithful to Nature, Wild Sprout, Newlands Spring
- [ ] Verify low-fructose fruit with A2 dairy included for applicable profiles
- [ ] Verify IHT Movement Catalogue referenced in training section
- [ ] Test all eating styles generate correct protocols:
  - Carnivore (zero plant foods)
  - Ketogenic (low-carb)
  - Pescatarian
  - Vegetarian
  - Plant-based (treated as pescatarian)
  - Omnivore / Ancestral
  - Standard High Carb (transition protocol)
  - Bodybuilder
- [ ] Test protocol for underweight + muscle goal (uses actual weight)
- [ ] Test protocol for overweight + fat loss (uses ideal weight)
- [ ] Test full protocol on multiple pioneer profiles (Jeff, Ty, Daniel, Sanela)
- [ ] Download Protocol → verify PDF renders correctly in browser print

---

## 1.2 DASHBOARD — BUGS & FUNCTIONALITY

- [ ] Age calculation — verify birthday check correct (month + day comparison)
- [ ] Weekly Protocol Plans card — verify meal plan extracts correctly from protocol
- [ ] Weekly Protocol Plans card — verify training plan extracts correctly
- [ ] Weekly Protocol Plans card — verify fasting schedule extracts correctly
- [ ] Daily Motivation Mantra — verify generates and displays on dashboard load
- [ ] Daily Motivation Mantra — verify 3-round conviction system (Round 1 → 2 → 3 → Done)
- [ ] Daily Motivation Mantra — verify cached daily (same mantra all day, fresh next day)
- [ ] Warriors Creed — verify extracted from protocol and displayed
- [ ] Warriors Creed — verify speak aloud works (Web Speech API)
- [ ] Pioneer Blueprint card — verify starseed extracted from protocol
- [ ] Pioneer Blueprint card — verify warrior lineage extracted
- [ ] Pioneer Blueprint card — verify ancestry terrain extracted
- [ ] Pioneer Blueprint card — verify BMI displayed correctly
- [ ] Pioneer Blueprint card — verify physical stats chips (eye colour, height, weight, blood type, age)
- [ ] Avatar — verify draws correctly for both genders
- [ ] Avatar — verify power level updates as tracker items completed
- [ ] 9-Pillar cards — verify clicking shows content from protocol
- [ ] Moon phase — verify correct phase displays
- [ ] Today's Mudra — verify SVG renders and rotates daily
- [ ] Breath timer — verify all 4 modes work (Box, 4-7-8, Physiological Sigh, Vagus Hum)
- [ ] Vagus Hum — verify guidance text shows correct instruction per phase
- [ ] Daily Activation Tracker — verify toggle works and saves to storage
- [ ] Daily Activation Tracker — verify power bar updates on completion
- [ ] Pioneer Score — verify calculates correctly
- [ ] Streak counter — verify increments correctly
- [ ] Biometric sliders — verify save and restore on dashboard load
- [ ] Workout logger — verify saves and shows history
- [ ] Body metrics — verify saves and shows trend
- [ ] Goal setting — verify saves with level (warrior/sovereign/superhuman/recovery)
- [ ] Gratitude — verify saves and restores
- [ ] Manifestation — verify saves and restores
- [ ] Manifestation Architecture — verify history loads correctly
- [ ] Hormetic Challenge — verify displays and completes
- [ ] ANCESTRA daily message — verify generates once per day and caches
- [ ] Weekly check-in — verify ANCESTRA responds
- [ ] Pioneer Tribe — verify posts save and display (shared storage)
- [ ] Save profile — verify saves all fields correctly
- [ ] Load profile — verify restores all fields including DOB 3-field input
- [ ] Clear form — verify resets all fields, sliders, colour, DOB, location

---

## 1.3 JOURNEY LOGBOOK — BUGS & FUNCTIONALITY

- [ ] Verify date selector shows last 30 days
- [ ] Verify today's entries display immediately when logged from dashboard
- [ ] Verify Day 1 empty state shows correct messaging ("Your journey begins today")
- [ ] Verify each entry type displays correctly (biometrics, training, metrics, goal, gratitude, mantra, manifestation)
- [ ] Verify auto-refresh when dashboard items are saved (real-time update)
- [ ] Verify historical dates display correctly
- [ ] Verify pioneer name and code shown in log header

---

## 1.4 ANCESTRA — BUGS & CALIBRATION

- [ ] Verify first response always matches protocol (meal frequency, eating style, fasting)
- [ ] Verify no double-hyphens in any response
- [ ] Verify no ellipsis dots between paragraphs
- [ ] Verify short responses for personal/emotional questions (2-4 sentences)
- [ ] Verify longer responses for protocol questions but still leads with direct answer
- [ ] Verify serious conditions → refers to Jeffrey Tsoutsos
- [ ] Verify she has 6,000 chars of protocol context including eating and training plans
- [ ] Verify she adapts after pioneer requests changes (not anchored to protocol forever)
- [ ] Verify response streaming (word by word appearance)
- [ ] Test with multiple question types:
  - "How is my eating plan structured?" → must match protocol exactly
  - "I feel like having 3 meals today" → acknowledge but gently redirect to protocol first
  - "I have cancer" → ancestral wisdom + refer to Jeffrey
  - "How are you?" → short, warm, human
  - "Tell me about my warrior lineage" → reference their specific protocol data

---

## 1.5 MAIN WEBSITE — CONTENT & BUGS

- [ ] Verify all 13 pages load and display correctly
- [ ] Verify all 16 IHT Research sub-tabs are clean (no floating content)
- [ ] Verify Starseed chip only appears inside Decagon tab
- [ ] Verify War Machine only appears inside The Matrix tab
- [ ] Verify Human Body Tech content visible with new "YOU are the technology" section
- [ ] Verify Health Myths tab has all 7 myths
- [ ] Verify Decagon tab content complete
- [ ] Verify all nav tabs link to correct sections
- [ ] Complete any IHT Research sub-tabs that are still missing content:
  - DNA Source Code
  - 9 Pillars Science
  - Food List (complete oxalate lists)
  - Pioneer Cohorts
  - Ice Age Science
  - Toxin Research
  - Nutrition Science
  - Plant Medicine
  - Gut-Brain Axis
- [ ] Guide Chat link → connect to test environment

---

## 1.6 SECURITY (PHASE 1 BASICS)

- [ ] API key protection — ensure API key never exposed in client-side code
- [ ] Set up Netlify function as API proxy (already started — verify working)
- [ ] Rate limiting on API calls — prevent abuse
- [ ] Input sanitisation on all form fields
- [ ] XSS protection — sanitise any user content before rendering as HTML
- [ ] Storage data validation — validate before parsing JSON from storage
- [ ] No sensitive data stored in window.storage

---

## 1.7 PERFORMANCE (PHASE 1 BASICS)

- [ ] Netlify Personal plan upgrade ($9/mo) — solves function timeout for protocol generation
- [ ] Test protocol generation time on Personal plan (target: under 45 seconds)
- [ ] Minify CSS for main site
- [ ] Lazy load images on main site
- [ ] Verify no console errors on any page

---

# PHASE 2 — FRONTEND REDESIGN & UX EXCELLENCE

> Goal: The platform looks and feels world-class. Every pixel intentional. Mobile-first. Smooth animations. Premium feel that matches the premium content.

---

## 2.1 MAIN SITE — LANDING PAGE REDESIGN

- [ ] Hero section — world-class visual impact
  - Full-screen cinematic hero
  - "YOU are the technology" as the central statement
  - Pioneer avatar or human silhouette with energy/light aesthetic
  - Clear CTA: Get My Protocol
- [ ] About IHT section — manifesto copy formatted beautifully
- [ ] How It Works — clean 3-step visual explanation
- [ ] The 9 Pillars — visual pillar showcase
- [ ] Testimonials / Pioneer Stories section
- [ ] ANCESTRA introduction section
- [ ] Footer — clean, minimal, links
- [ ] Smooth scroll throughout
- [ ] Section entrance animations (fade up on scroll)
- [ ] Consistent dark/light mode decision

## 2.2 MAIN SITE — ALL 13 PAGES

- [ ] The Protocol page — redesigned
- [ ] 9 Pillars page — visual pillar deep-dives
- [ ] Origins page — starseed + ancestral terrain visuals
- [ ] Manifestation page — sacred geometry aesthetic
- [ ] Knowledge page — clean article layout
- [ ] IHT Research page — all sub-tabs populated and designed
- [ ] The Technology page — "YOU are the technology" expanded
- [ ] Ancestry page — warrior lineage visuals
- [ ] Daily Hub page — link to test environment
- [ ] The Founder page — Jeff's story, vision, credentials
- [ ] Guide Chat page — ANCESTRA preview

## 2.3 TEST ENVIRONMENT — GENERATOR UI

- [ ] Sidebar form — refined spacing and typography
- [ ] Form section headers — cleaner visual hierarchy
- [ ] Input fields — refined styling, better focus states
- [ ] Result panel — improved protocol display (better typography for long-form content)
- [ ] Protocol section headers — visually distinct
- [x] Tables — meal plan rebuilt as custom `.meal-plan-grid` primitive (day cards, gold gram pills, mode badges, chip system, Organ Companions section) — S35
- [ ] Download Protocol button — premium styling
- [ ] Loading state — better animation during generation (not just spinner text)
- [ ] Mobile layout — stack correctly, fully usable on phone

## 2.4 TEST ENVIRONMENT — DASHBOARD UI

- [ ] Dashboard header — pioneer identity bar refined
- [ ] Card grid — improved spacing and visual hierarchy
- [ ] Pioneer Blueprint card — premium avatar display
- [ ] All cards — consistent premium styling
- [ ] Breath timer — more visual, immersive design
- [ ] Mudra card — larger SVG, more beautiful illustrations
- [ ] Mantra card — premium typography, conviction system visual
- [ ] Tracker items — cleaner checkbox design
- [ ] Warriors Creed — bold, powerful presentation
- [ ] Mobile dashboard — fully functional and beautiful on phone

## 2.5 TEST ENVIRONMENT — ANCESTRA UI

- [ ] Chat interface — premium, clean messaging design
- [ ] ANCESTRA avatar — distinctive, ancestral visual identity
- [ ] Message bubbles — refined typography and spacing
- [ ] Streaming text — smooth, natural appearance
- [ ] Input bar — clean, prominent
- [ ] Mobile — full screen chat experience

## 2.6 TEST ENVIRONMENT — JOURNEY LOG UI

- [ ] Header — "Ancestral Journey Logbook" with premium presentation
- [ ] Date selector — cleaner design
- [ ] Entry cards — beautiful display of logged data
- [ ] Day 1 empty state — inspiring, on-brand
- [ ] Timeline feel — visual journey progression

## 2.7 AI APPROVED SCANNER

- [ ] Camera access via getUserMedia API
- [ ] Capture image of product/food
- [ ] Send base64 image to Claude Vision API
- [ ] Analyse against IHT ancestral framework
- [ ] Return: ✅ AI Approved / ❌ Not Approved + one-line reason
- [ ] Clean scanner UI — full screen camera + result overlay
- [ ] Add to dashboard as a card or standalone tab
- [ ] Offline fallback if no camera

## 2.8 MOBILE OPTIMISATION

- [ ] All pages fully responsive (320px to 1440px)
- [ ] Touch targets minimum 44px
- [ ] No horizontal scroll on any page
- [ ] Font sizes appropriate for mobile
- [ ] Navigation — hamburger menu on mobile main site
- [ ] Test on iOS Safari and Android Chrome
- [ ] PWA capability — add to home screen

---

# PHASE 3 — PRODUCTION INFRASTRUCTURE, SECURITY & LAUNCH

> Goal: Secure, scalable, production-ready platform that can handle real pioneer traffic.

---

## 3.1 BACKEND INFRASTRUCTURE

- [ ] Move from Netlify Functions to Railway backend (Node.js/Express)
- [ ] Set up proper API routes:
  - POST /api/generate — protocol generation
  - POST /api/ancestra — ANCESTRA chat
  - POST /api/mantra — daily mantra
  - POST /api/scanner — AI Approved image scan
- [ ] Environment variables for all API keys (never in client code)
- [ ] Request validation and sanitisation on all endpoints
- [ ] Error handling and logging
- [ ] Response caching where appropriate (daily mantra, moon phase)

## 3.2 DATABASE & PERSISTENCE

- [ ] Replace window.storage with proper database (Supabase recommended)
- [ ] Pioneer profiles table
- [ ] Protocols table (store generated protocols linked to pioneer)
- [ ] Daily logs table (all journal entries)
- [ ] Tribe posts table (community feed)
- [ ] Streak and metrics tables
- [ ] Data migration from window.storage → database
- [ ] Backup strategy

## 3.3 AUTHENTICATION & ACCESS CONTROL

- [ ] User authentication system (Supabase Auth)
- [ ] Email + password registration
- [ ] Magic link option (passwordless)
- [ ] Password-protected access during beta (invite only)
- [ ] Pioneer profile linked to account
- [ ] Session management
- [ ] Password reset flow
- [ ] Account settings page

## 3.4 SECURITY AUDIT

- [ ] API key rotation and secure storage
- [ ] Rate limiting on all API endpoints (per user, per IP)
- [ ] HTTPS enforced everywhere
- [ ] CORS configured correctly
- [ ] Input sanitisation audit — all user inputs
- [ ] XSS prevention audit
- [ ] SQL injection prevention (if using Supabase)
- [ ] Penetration testing basics
- [ ] Privacy policy — what data is stored and why
- [ ] GDPR compliance (EU users)
- [ ] POPIA compliance (South Africa)
- [ ] Data retention policy
- [ ] Secure deletion of pioneer data on request

## 3.5 CUSTOM DOMAIN & DEPLOYMENT

- [ ] Register domain: instituteof humantech.com (or iht.com or ancestral.ai)
- [ ] DNS configuration
- [ ] SSL certificate (automatic via Vercel/Netlify)
- [ ] Main site deployed to production
- [ ] Test environment deployed to app.domain.com or platform.domain.com
- [ ] API backend deployed to Railway
- [ ] Environment variables set in production
- [ ] CI/CD pipeline (GitHub Actions → auto-deploy on push)
- [ ] Staging environment for testing before production

## 3.6 ANALYTICS & MONITORING

- [ ] Error monitoring (Sentry)
- [ ] Uptime monitoring
- [ ] API response time monitoring
- [ ] User analytics (privacy-respecting — Plausible or Fathom, not Google)
- [ ] Protocol generation success/failure rate tracking
- [ ] ANCESTRA conversation quality metrics
- [ ] Pioneer activation completion rates

## 3.7 PIONEER ONBOARDING FLOW

- [x] 30-Day Integration Path dashboard card (progressive daily habit stacking — replaces manual onboarding checklist for MVP)
- [ ] Welcome email on signup
- [ ] Guided first-time flow in the generator
- [ ] Day 1 notification/email: "Your protocol is ready"
- [ ] Day 7 check-in prompt
- [ ] Day 30 milestone celebration (currently done via Integration Path Day 30 message)
- [ ] Protocol re-generation prompt after 90 days

## 3.8 PAYMENT & SUBSCRIPTIONS

- [ ] Pricing model decision (monthly/annual/one-time)
- [ ] Stripe integration
- [ ] Free tier vs Pioneer tier vs Pioneer Pro
- [ ] Payment page design
- [ ] Subscription management (cancel, upgrade, billing)
- [ ] Receipt emails

## 3.9 PIONEER TRIBE — COMMUNITY FEATURES

- [ ] Replace window.storage shared feed with proper database
- [ ] Pioneer profiles visible to tribe (optional)
- [ ] Like/react to tribe posts
- [ ] Pioneer leaderboard (streak, pioneer score)
- [ ] Community challenges
- [ ] Moderation tools

## 3.10 LAUNCH PREPARATION

- [ ] Beta testing with 10-20 real pioneers
- [ ] Collect and implement feedback
- [ ] Load testing (how many concurrent users can it handle?)
- [ ] Marketing site finalised with all copy
- [ ] Social media presence set up (Instagram, TikTok, YouTube)
- [ ] Launch announcement strategy
- [ ] Press/media outreach
- [ ] Influencer/pioneer ambassador programme

---

# ONGOING POST-LAUNCH

- [ ] Weekly protocol improvements based on pioneer feedback
- [ ] ANCESTRA learning and improvement
- [ ] New pillar content additions
- [ ] Seasonal protocol updates
- [ ] IHT Research section ongoing expansion
- [ ] Pioneer success stories / case studies
- [ ] Video content integration (movement library)
- [ ] IHT Podcast integration
- [ ] Group protocol experiences (tribe challenges)
- [ ] Practitioner version (for health coaches to use with clients)
- [ ] IHT Certification programme

---

# CLAUDE CODE QUICK START

When starting a Claude Code session on IHT:

```bash
# 1. Navigate to project
cd "/Users/jefftsoutsos/Downloads/IHT-Skills 2"

# 2. Start local server
python3 -m http.server 8001

# 3. Open browser
open http://localhost:8001/IHT_test.html
```

**First message every session (all you need to say):**
> "Continue from next priority."

Claude Code will automatically read CLAUDE.md → SESSION-LOG.md → SPECS-AND-BUGS.md and confirm it is up to date before any work begins.

**End of every session — Claude Code must:**
1. Update SESSION-LOG.md with new top entry
2. Mark fixed bugs in SPECS-AND-BUGS.md
3. Tick completed items in PHASE-PLAN.md

---

*This plan is a living document. Update it as items are completed and new requirements emerge.*
