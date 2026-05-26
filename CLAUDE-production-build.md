# RealΛI · REΛL TECH — Ancestral Intelligence Platform
## CLAUDE.md for Production Build
### Institute of Human Technology | Updated May 20 2026 (Session 35)

---

## SESSION 35 (May 20 2026) — SOVEREIGN MEAL PLAN REBUILD · BLUEPRINT ZONE RESTRUCTURE · COSMIC SIGNATURE CARD

Three flagship builds end-to-end this session, each driven by an explicit Jeffrey directive.

### Build 1 — Sovereign Meal Plan rebuild (Pillar 4)

Jeffrey's directive: *"This is what will separate us from everyone else."* The eating plan is the secret sauce of the protocol; it needed to be world-class.

**Bug killed:** The previous render leaked literal `**MONDAY**`, `**Fat:**` markdown asterisks into table cells because the existing `renderProtocolTable()` parser passed cell content into `<td>` without processing markdown bold. The new dashboard primitive `.meal-plan-grid` replaces the markdown table entirely with day cards built from structured cell markers.

**Prompt directive overhaul** (Pillar 4 weekly meal plan at [IHT_test.html:14809-14869](IHT_test.html:14809)):
1. **Portions in GRAMS by default.** Palms are shown in brackets only as a teaching layer ("300g grass-fed ribeye (≈3 palms)"). The unauthorised "~2.4 palms" output is reverted.
2. **Egg-yolk floor — ≥4 yolks every morning.** Egg yolks are the testosterone primer (cholesterol, choline, retinol, DHA).
3. **Per-meal protein ±10%.** A 2-3 egg omelette ≈ 18g protein misses target by half — model must add meat, organ, kefir, or extra eggs to hit the per-meal anchor.
4. **7-morning architecture**: 2× EGG ANCHOR (6-8 eggs + 30g butter + 15ml EVOO) · 2× OMELETTE + MEAT · 1× ORGAN MORNING (eggs + 80-100g liver) · 1× KEFIR + EGGS · 1× FAST→OMAD Sunday.
5. **Sunday OMAD** with `[C:BATCH]` slow-roasted lamb shoulder / oxtail.
6. **Organ rhythm**: 3-4 organ-containing meals/week, never both AM and PM same day, vary across liver/heart/kidney/marrow.
7. **Cook-time reality**: `[C:15min]` weeknight, `[C:BATCH]` weekend only. Slow-braised oxtail is brilliant Sunday, unrealistic Thursday.
8. **Cape Town geo-sourcing**: Karoo lamb · springbok · Bonsmara/Highland beef · Cape kingklip · yellowtail · snoek · Atlantic mackerel · sheep/goat kefir from Karoo dairies.
9. **Fat quantified**: "30g grass-fed butter" not "drizzle".
10. **Steak meal cornerstone**: at least once across the week, PM Anchor must be a proper steak meal in grams (e.g. "300g grass-fed ribeye seared in tallow + 80g bone marrow + grilled asparagus, fresh herbs").
11. **Carb cycling** via `[CARB]` marker, post-training only, strict priority: butternut → sweet potato → pumpkin → carrots → well-rinsed white basmati.
12. **NO `**` asterisks in cells** — renderer applies typography.
13. **Aversion respect** — never lead with averted foods.

**Structured inline markers** (renderer extracts and removes from displayed text):
- `[P:48g]` → gold protein chip
- `[C:12min]` or `[C:BATCH]` → cook-time chip
- `[ORGAN]` → organ chip + row organ-day flag
- `[CARB]` → carb chip + row carb-day flag
- `[EGG_ANCHOR] | [OMELETTE] | [ORGAN_MORNING] | [KEFIR] | [FAST] | [OMAD]` → slot mode badge

**New CSS primitive `.meal-plan-grid`** ([IHT_test.html:799-941](IHT_test.html:799)) — day cards instead of `<table>`. Cinzel day eyebrow with Roman numerals (I-VII). Cormorant 15px meal body. Gold gram pills auto-highlighted from `30g`, `15ml`, `300g`, `200ml`. Mode badges in JetBrains Mono. Chip system for protein/cook/organ/carb. Sunday OMAD asymmetric grid variant. Mobile responsive at 720px.

**New `buildOrganCompanionsSection()`** — 8-organ rotation primer below the weekly grid: **Liver · Heart · Kidney · Sweetbreads · Brain · Tongue · Bone Marrow · Tripe**. Each card carries nutrient signature + prep method + serving grams (e.g. "Liver — vitamin A retinol · B12 · copper · choline. Pan-fry slices in butter 90s per side, still pink. 80-100g per serving"). Skipped for vegetarian pioneers.

### Build 2 — Blueprint zone restructure (the cosmic zoom done right)

Jeffrey's directive: *"Pull all four world astrologies into one area. The Mayan/Tzolkin and Numerology need to be visible. The flow needs to be beautiful and connected — from earthly till the stars, then into the pillars of health."*

**Audit findings:**
- **Western Astrology was MISSING ENTIRELY** — no standalone tropical zodiac section anywhere in the prompt. "Soul Signature" vaguely mentioned "astrological archetype" but never named Sun sign / element / modality / ruler.
- **Mayan/Tzolkin was BURIED in Pillar 9** — the `data.galactic` field was referenced once at [IHT_test.html:11084](IHT_test.html:11084) as a directive to *weave* Solar Seal + Galactic Tone into Soul Mission. No astrology section for it. Invisible as a tradition.
- **Numerology was visually flat** — present at [IHT_test.html:10810](IHT_test.html:10810) as a `**NUMEROLOGY**` bold-line header, not a markdown `###` subhead. Easy to skim past.
- **4 astrologies scattered** — Chinese + Vedic inside Pioneer Identity; Mayan in Pillar 9; Western nowhere.

**New 6-zone Blueprint narrative arc** (the camera pulls back from skin → cosmos → stars, then returns to earth):

```
ZONE 1 — ## PIONEER IDENTITY                              (earthly identity)
   Opening 12-tradition stanza · ### Name Frequency Analysis · ### Numerology ·
   ### Pioneer Alias · ### Resonance Colour · ### Ancestral Terrain ·
   ### Warrior Lineage & Heritage · ### National Flame

ZONE 2 — ## THE FOUR PRIMARY ASTROLOGIES OF THE WORLD     (NEW · cosmic decoding)
   Verbatim intro paragraph naming all 4 lenses, then:
   ### Western Astrology · The Tropical Zodiac           (NEW · computed from DOB)
   ### Chinese Astrology · BaZi · Four Pillars of Destiny (moved from identity)
   ### Mayan Astrology · Tzolkin · Solar Seal + Galactic Tone (refactored — was buried)
   ### Vedic Jyotish · Sidereal Sun & Nakshatra          (moved from identity)

ZONE 3 — ## PERSONALITY & DESIGN ARCHITECTURE             (NEW · design code)
   Verbatim intro paragraph, then:
   ### Personality Architecture · Temperament & Enneagram (cross-tradition convergence
        now spans all 4 systems: Hippocratic + BaZi + Vedic + Western)
   ### Human Design · Software Architecture
   ### Soul Signature · Eye Colour + Blood Type

ZONE 4 — ## STARSEED ORIGIN                                (NEW H2 · cosmic root)
   Weighty intro: "The camera now pulls back to its furthest reach…"
   Primary + secondary starseed lineage with full decode.

ZONE 5 — ## THE 9 PILLARS OF HEALTH                        (action — embodied practice)
   Pillar 9 now CLEAN — Tzolkin weave removed (has its own zone now),
   Starseed Activation reframed as the daily *practice* (not a duplicate decode).

ZONE 6 — Closing transmission                              (Snapshot · Sourcing · Genetics ·
   Priority · 7-Day Goals · One-Line Protocol · Warriors Creed · Message from ANCESTRA)
```

**Mayan Tzolkin block now includes the full reference lists** so the model has no excuse to fluff:
- 20 Solar Seals: Red Dragon, White Wind, Blue Night, Yellow Seed, Red Serpent, White Worldbridger, Blue Hand, Yellow Star, Red Moon, White Dog, Blue Monkey, Yellow Human, Red Skywalker, White Wizard, Blue Eagle, Yellow Warrior, Red Earth, White Mirror, Blue Storm, Yellow Sun.
- 13 Galactic Tones: 1 Magnetic / 2 Lunar / 3 Electric / 4 Self-Existing / 5 Overtone / 6 Rhythmic / 7 Resonant / 8 Galactic / 9 Solar / 10 Planetary / 11 Spectral / 12 Crystal / 13 Cosmic.

**New `WESTERN` tropical zodiac engine** ([IHT_test.html:12378-12424](IHT_test.html:12378)) — Sun sign · element · modality · ruling planet from DOB. Meeus apparent-longitude math (mean longitude + equation-of-center correction). Accurate to ±0.5° at noon UTC including sign cusps. Verified across 12 birth dates.

**Renderer fix** at [IHT_test.html:10187](IHT_test.html:10187) — National Flame regex updated to match both legacy "YOUR NATIONAL FLAME" and new title-case "National Flame —".

**Pillar 9 cleaned** ([:11119](IHT_test.html:11119) + [:11130](IHT_test.html:11130)) — Tzolkin weave directive replaced with explicit guard ("do NOT re-decode the Tzolkin here — it already has its own astrology section in Zone 2"). Starseed Activation reframed as the daily activation practice for the cosmic origin decoded in Zone 4.

### Build 3 — Cosmic Signature dashboard card (the four-astrology convergence)

Jeffrey's directive: *"Pull these all through into a unified, potentially interactive dashboard card."* Approved Option 1 (natal-only) for Path B (full interactive).

**Architecture**: Dark canvas (matching Personality Signature aesthetic) with radial gold/purple/cyan ambient washes. 2×2 quadrant grid with center medallion absolutely positioned. Cross-tradition lattice (diagonal lines through center) that lights up gold when 2+ astrologies converge on the same element.

**The 4 quadrants**:
- **♈ WESTERN · TROPICAL** — large Sun sign symbol · "Sun in Leo" · "Fixed · ruled by Sun" · element chip
- **☯ CHINESE · BAZI** — Chinese zodiac animal emoji · "Yang Earth Pig" (day-master, not Year-animal) · "Year of the Ox · Wood" · element chip
- **◉ MAYAN · TZOLKIN** — color-glowing seal mark in seal-family color (Red/White/Blue/Yellow) · "Yellow Magnetic Star" · "Kin 8 · Tone 1 Unify" · element chip from seal-color → direction mapping
- **☼ VEDIC · JYOTISH** — Rashi Sanskrit name · "Mesha · Aries" · "Ashwini Pada 1" · element chip

**Center medallion** (the convergence ratio):
- `2/4 WATER` — 2 of 4 astrologies agree on Water (most common convergence pattern, with `cs-active` styling)
- `3/4 EARTH` — triple convergence (lattice lights up, medallion pulses via `csMedPulse` 2.6s breath)
- `4/4 FIRE` — quadruple convergence (the deepest validation across all 4 traditions)
- `4/4 DIVERSE` — every system names a different element (rare integrator signature)
- `—/4 AWAIT` — no profile yet (empty state)

**Convergence banner** below the board: "2 of 4 Astrologies Agree · 2 traditions name **WATER** — descends · dissolves · flows"

**Element scorecard** chip row: small mono chips showing each element's count across the 4 systems, dominant element gets a box-shadow ring.

**One-line cosmic signature** footer (italic Cormorant, centered, gold): *"Water Sovereign — 2 of 4 traditions agree. The soul who anchors what others cannot."*

**Interactive — tap any quadrant**:
1. **Matching-element pulse highlight** — if you tap a Water quadrant, every other Water quadrant pulses gold for 900ms via the `cs-quad-pulse` keyframe. Instant visual proof of the cross-tradition mapping.
2. **Expand decode panel** opens below with the full astrology decode in Cormorant prose + 4 detail chips (e.g. for Western: dates · degree in sign · modality · ruling planet).
3. **Tap same quadrant again** → collapses.

**Element mapping for convergence** (Mayan seal-family → 4-element):
- Red (Dragon/Serpent/Moon/Skywalker/Earth) → East / Fire
- White (Wind/Worldbridger/Dog/Wizard/Mirror) → North / Air
- Blue (Night/Hand/Monkey/Eagle/Storm) → West / Water
- Yellow (Seed/Star/Human/Warrior/Sun) → South / Earth

Chinese day-master uses native 5-element system (Wood/Fire/Earth/Metal/Water) — Wood and Metal are Chinese-only and don't converge with Western (4-element) by design.

**Registered in dashboard customisation** as `cosmic-signature-card` with `default:true`. Wired into both `loadDashboard()` and `renderDashboard()` lifecycle hooks.

**Natal core + NEW daily-return retention layer.** The 4-quadrant board itself is natal-fixed. Under it sits the new `.cs-today-strip`:

- 4 chips · one per tradition · refreshes every dashboard load
- **♈ Western** = today's Sun sign (via `WESTERN.compute(todayStr)`) — chip glows gold when today = natal sign (solar return season)
- **☯ Chinese** = today's BaZi day-pillar (via `BAZI.todayDayPillar()` — changes EVERY day) — 5-relationship classification vs natal day-master (same / feeds / drains / controls / controlled)
- **◉ Mayan** = today's Tzolkin Kin (via `calcGalacticSignature(todayStr)` — changes EVERY day) — 4-alignment classification (kin → "Galactic Return" once every 260 days · seal · tone · none)
- **☼ Vedic** = today's Vara/weekday-ruler (7-day cycle: Ravi/Soma/Mangala/Budha/Guru/Shukra/Shani) — aligned when ruler matches natal Nakshatra-lord or Rashi-lord
- Eyebrow: `◆ Today · DD MMM YYYY · X of 4 lenses align with your natal ◆`
- Tap any chip → personalised daily reading expands inline; tap same → collapses; tap different → switches content

### Personality Signature card — DAILY FACET ROTATION (also S35 retention layer)

Existing convergence banner now carries a `.ps-conv-daily` line under the static element teaching. 42 unique facets in `PS_DAILY_FACET` (7 weekdays × 6 elements). `psGetTodayFacet(dominantElement)` returns today's prescription. Different content every day of the week. Examples for Fire-dominant pioneer:
- Sun: "Today the Fire asks you to be SEEN. Light the room. Speak before you over-think."
- Wed: "Today the Fire asks you to TRANSFORM what is no longer working. Burn it down clean."
- Sat: "Today the Fire asks you to REST without going out. Banked coals through the night."

### Retention frame — every card should pass the daily-return test

Per Jeffrey's strategic directive: *"For every new day they come back, everything is updated and there's new messages and meaning."* The platform is a daily-return ritual, not a snapshot. Every card we ship must answer "what changes tomorrow?" — the natal layer is the anchor, the daily layer is the pull. Audit pass queued for S36: ANCESTRA quick-picks, Pillar Quiz, Sun Window, Cold Plunge, Today's Vow — all candidates for daily-rotation hooks.

---

## SESSION 34 (May 19 2026) — REΛL TECH BRAND THREADING · BLUEPRINT FRONTISPIECE · ANCESTRA UPGRADES · ENVIRONMENT CARD · FORM FLOW · NAV FIX

The major session of the brand-supplemental layer. REΛL TECH is now threaded across the platform as Jeffrey's directive specified — **supplemental to RealΛI, never a replacement**. Every place that previously carried "RealΛI" still carries it; REΛL TECH stamps sit alongside or under as the platform-level brand mark.

### REΛL TECH wordmark system — the reusable primitive

Built once at [IHT_test.html:71-110](IHT_test.html:71), used everywhere. `.realtech-mark` container with three child spans:
- `.rt-real` — REΛL in Cinzel gold-gradient capitals
- `.rt-tech` — TECH in JetBrains Mono (newly added to Google Fonts import) near-graphite or rgba light on dark canvas
- `.rt-cursor` — gold underscore that blinks via `@keyframes rtCursor` 1.1s steps(1,end) infinite

Size variants: `.rt-tiny / .rt-sm / .rt-md / .rt-lg / .rt-xl`. Canvas variants: `.rt-on-dark / .rt-on-light`. Inline variant `.rt-inline` for use inside text lines. Hover-interactive variant `.rt-interactive`.

### The 6 threading placements

1. **Threshold doorway** — top-left corner stack: `● INSTITUTE OF HUMAN TECHNOLOGY` (existing IHT mark) + tiny REΛL TECH ghost stamp underneath. RealΛI stays alone on the top-right. Edges pulled in from 22 → 60px so the marks read as paired chrome.
2. **Blueprint frontispiece** (the centrepiece) — at top of every decoded Blueprint, structure: gold rule ◆ → italic counter line ("Modern technology was built. The original was born.") → small "you are the" prefix + REΛL TECH inline wordmark (REΛL gold-gradient + TECH ink-black + black cursor) → HERO: "YOU ARE THE TECHNOLOGY." 38px Cinzel in turquoise-electric gradient (`#00f5d4 → #00d4ff → #00a8ff → #0078d4`), clean edges, one line → gold rule ◆.
3. **ANCESTRA header** — top-right corner of the chat header carries a tiny REΛL TECH ghost stamp. The existing "● Online · powered by RealΛI (Real Ancestral Intelligence)" line is preserved verbatim — ANCESTRA is specifically Real *Ancestral* Intelligence, RealΛI stays as her semantic brand. REΛL TECH is the platform-level brand stamp.
4. **Form panel wizard chrome** — small REΛL TECH stamp directly under the existing "Institute of Human Technology" eyebrow at the top of the form-body. Light-canvas variant.
5. **Pioneer Card dashboard** — tiny REΛL TECH brand stamp above the IHT-XXXX-XXX pioneer code on the dark dashboard card.
6. **Canvas Pioneer Card (downloadable PNG)** — original "REALΛI · ANCESTRAL INTELLIGENCE" top-left brand line is preserved verbatim. New supplemental REΛL TECH stamp drawn at bottom-left above the website URL footer (Georgia 8px gold REAL + JetBrains Mono 7.5px graphite TECH + static gold underscore cursor).

### Page title threaded
`<title>RealΛI · REΛL TECH · You are the technology</title>` — both brand names + thesis in one.

### Blueprint Frontispiece — the hero moment

Pioneers landing on their decoded Blueprint now see, at the very top, in order:
1. Gold rule with ◆ ornament
2. *Modern technology was built. The original was born.* (italic Cormorant, cool slate `rgb(74,90,122)` — tonally previews the blue hero below)
3. *you are the* (small 13px Cinzel uppercase, warm slate — tonally previews the gold REΛL beside it)
4. **REΛL TECH_** (Cinzel gold + JetBrains Mono ink-black + black cursor, 22px inline alongside "you are the")
5. **YOU ARE THE TECHNOLOGY.** (38px Cinzel ALL CAPS in turquoise-electric gradient — the dominant moment, clean edges, no haloed text-shadow, single line via `white-space:nowrap`)
6. Gold rule with ◆ ornament

The pioneer's name welcome (`## PIONEER IDENTITY` h2 with the body text "Jeffrey Tangred Tsoutsos — son of Spartan earth and Baltic forest…") begins immediately below. The frontispiece is injected via `BP_FRONTISPIECE + '\n\n' + t` in `fmt()` at [IHT_test.html:9923+](IHT_test.html:9923) (the `\n\n` is load-bearing — without it the first `##` regex fails to match because it's no longer at start of line).

### API prompt update — remembrance language woven into BLUEPRINT KODEX framing

The protocol's opening framing paragraph at [IHT_test.html:10637](IHT_test.html:10637) now reads:

> "This is not merely a health protocol. **It is not a treatment. It is not a cure. It is a remembrance.** This is your BLUEPRINT — the decoded architecture of who you are: your ancestry, your name, your bloodline, your warrior heritage, your soul mission. Most people have forgotten who they are. You are remembering. This Kodex is the map of your sovereign self."

The "Not a treatment / Not a cure / A remembrance" stanza that previously sat in the frontispiece header is now woven into the streamed protocol prose where it breathes in italic Cormorant. The frontispiece header is freed to focus purely on the brand-+-hero moment.

### ANCESTRA system-prompt upgrades — coaching voice refined

Triggered by Jeffrey's review of a real ANCESTRA conversation (production-manager / clothing-business crisis, 4 exchanges). Four structural upgrades inserted at [IHT_test.html:18914+](IHT_test.html:18914) after SCOPE, before PROTOCOL SCIENCE — they shape every response:

1. **ANCESTRAL WEAVING — metaphor density cap.** Aim for 2-3 references per response, not 4-6. One lineage callback + one Blueprint pull + at most one somatic anchor. "Stack heavier only when integrating, not when bleeding." Preserves her layered Blueprint integration but tunes the rhythm to feel more human.
2. **WHOLE-BODY PRESCRIPTION — pillars in every emotional/business answer.** Woven somatic instructions per moment: 10 min barefoot grounding before the hard convo (Pillar 5), morning sun before the decision (Pillar 1), structured water + breath before the reply (Pillars 2 & 3), animal-protein meal before cold-morning review (Pillar 4), 20 min walk under sky before signing (Pillar 6). One concrete prescription, never a list. The upgrade that separates ANCESTRA from any mental-only executive coach.
3. **THE OTHER PERSON — dual truth.** When a conflict involves another human, ANCESTRA holds BOTH the standard AND the humanity of the other party. "Her commitment is real. So is the gap. Both can be true." Produces Sovereigns rather than tyrants.
4. **HOW TO SPEAK — paragraph tightness + 5-10% trim.** Strengthened from the existing "aim 60-110 words" rule which was being ignored (screenshots showed 200-250 word single blocks). Now: explicit MUST-break for any response over 80 words at a natural breath point. New bands: 80-160 for real coaching, under 100 for acknowledgement, 200+ only when depth is asked. "After drafting in your head, trim 5 to 10 percent. Tightness reads as wisdom. Sprawl reads as effort."

### Today's Environment dashboard card — optimized

- **Moon row** now shows actual date + countdown: "31 May · 12d" instead of "in 12 days"
- **Spring tide row** shows date + type: "31 May · 12d (full)"
- **Tide rows** use `time · height` mid-dot separator matching the Cape Town tide-app reference: "5:00pm · 1.50m" / "11:00am · 0.10m"
- **Chart-datum tide-height fix** — Open-Meteo returns `sea_level_height_msl` (relative to Mean Sea Level — values swing negative at low tide). Standard tide tables (and the user mental model) show heights above chart datum = always positive. Shifted by `-minL + 0.1` so the day's lowest tide reads ~0.10m and the highest reads as expected. Range preserved.

### Form panel — dropdown auto-pop bug fix

SmartTypeahead's `focus` event was auto-opening the dropdown on every tab-into, causing chaos when filling ethnicity / mother-ancestry / father-ancestry / region in sequence. Changed event from `focus` → `click` at [IHT_test.html:9101+](IHT_test.html:9101); added arrow-key opening. Tabbing now flows seamlessly. Plus added `:has()` selector at [IHT_test.html:1003+](IHT_test.html:1003) so the Blueprint nav rail auto-reserves right-padding only when `.bp-section-nav.on` exists.

### Blueprint nav rail — relayout for the hero

Width 158 → 130px (narrower), right 14 → 8px (further right against edge), top 380 → 200px (much higher, taller vertical range). Blueprint result-scroll padding-right reduced 200 → 152px, restoring the result-body to its full 800px max-width as the hero. The nav supports; the Blueprint dominates.

---

## SESSION 33 EXTENSIONS (May 18 2026 evening) — VISUAL POLISH · NAV FIX · PILLAR CHAPTER UPGRADE · REΛL TECH BRAND EXPLORATION

After the Personality Signature card shipped, Jeffrey ran the platform live and surfaced four more rounds of feedback that drove these additions:

### Path of Ascension — CSS specificity bug fixed + per-tier colour journey
Root cause: single-class `.ascension-card` was beaten by the generic `.d-card{background:white}` defined later in the stylesheet — the entire card rendered white-on-white invisible. Fixed by bumping to `.d-card.ascension-card` (2-class specificity always wins). Added explicit `.d-card-head{background:transparent}` override. Each of the 9 tiers gets its own ecosystem colour signature (Sapling sage → Pioneer gold → Forest green → River teal → Jungle emerald → Mountain violet → Cosmos violet → Primordial amber → Eternal cyan-violet shimmer). Eco-chip per tier. Locked tiers fully visible with `⌖` lock target icon. Every tier reads as aspirational.

### Protein Intuition — "Why This Card" intro + head visibility fix
Same CSS bug pattern on `.d-card-head` — title was white-on-white. Fixed with `background:transparent`. Title sharpened to *"⊕ Protein Intuition · Your Daily Protein Anchor"*. New `.pi-intro` block above the calibration banner with eyebrow "WHY THIS CARD" + italic centerpiece *"Our ancestors did not count calories — and neither should you."* + body paragraph: *"But protein is the one anchor that still matters daily — it builds the body, holds your muscle, steadies your hunger. We name a daily target so you stay aware, then we hand you the palm method so you never have to weigh anything again. Aware, not draconian. Rhythm, not arithmetic."*

### Body Awareness Scan — full redesign as coherence instrument
Was 4 rows of identical dot-buttons (Jeffrey: *"just tapping dots, nothing aspiring or inspiring"*). Now an instrument with a centerpiece. NEW Coherence Crystal at top — 96×96 wrap, 3 concentric halos + glowing core, 5 visual states by total/20 (idle/dormant/warming/bright/SOVEREIGN COHERENCE with white→gold→violet core gradient + 34px gold + 52px violet glow + breathing animation). 4 element-themed glowing meter bars (Energy=gold/Clarity=violet/Mood=rose/Body=emerald) with Roman numeral ticks that light up. Poetic feel labels replacing bare numbers: Whisper · Ember · Steady · Surge · Sovereign. Sovereign aurora ring on the whole card when all 4 = 5.

### Blueprint nav rail — overlap fixed + minimized
Root cause: `.bp-section-nav` was `position:absolute` but `.result-panel` was `position:static` — nav anchored to `<body>` and ignored the right column. Added `position:relative` to `.result-panel`. Pushed `top:80px → 380px` to clear the entire `.pillars-cover` header block. Minimized per Jeffrey's directive (width 180 → 158, padding 14/12 → 11/9, right 18 → 14). Verified: cover bottom y=435, nav top y=436 — no overlap, ~220px nav real estate remains.

### Blueprint pillar headers — chapter treatment
Every pillar now reads like the opening of a book chapter. Four new layers:
1. **Giant Roman numeral hero** (I → IX) in Playfair Display italic 64px gold-gradient — distinct font from Cinzel, gives pillars their own typographic register
2. **Bigger title** (13 → 16px Cinzel, deeper colour `#3a2a14`, embossed white shadow on parchment)
3. **Per-pillar essence tagline** auto-injected from `PILLAR_TAGLINES` map. All 9:
   - I — *The sun is your first medicine.*
   - II — *The breath is the bridge between body and spirit.*
   - III — *Living water for a living body.*
   - IV — *Eat as your bloodline ate · the body remembers.*
   - V — *The body remembers everything that touches it.*
   - VI — *The body was built to be used · daily, ancestrally.*
   - VII — *The mind shapes the cells before any food does.*
   - VIII — *Without the soul, there is no protocol.*
   - IX — *No one ascends alone · the tribe carries the fire.*
4. **`◆ ⬡ ◆` hairline ornament rule** below each pillar header as a chapter break
Plus: pillar number badge font swapped Orbitron mono → Cinzel serif (copper `#a0612c`) for brand cohesion. Glyph circle 44 → 50px with embossed inner highlight. Full mobile responsive scaling.

### REΛL TECH brand exploration — standalone deliverable
Jeffrey's strategic frame: *"The Institute of Human Technology is the next billion-dollar tech company but REAL TECH — the technology that exists within us."* Counter-positions IHT against Silicon Valley.

Deliverable: `realtech-brand-preview.html` (38KB standalone, at http://localhost:8080/realtech-brand-preview.html). Contains hero diamond manifesto · **THE REΛL TRINITY** (REΛL ΛI · REΛL TECH · REΛL DNΛ siblings sharing lambda-for-A stamp + distinct typography per sibling) · 6 wordmark candidates for REΛL TECH (Industrial Stencil · Chiseled Monument · Engine Plate · Diamond Linework · Carved Earth · Brutalist Block) · 3 palettes (Celestial / Earth / Blood) · sub-brand application examples (REΛL · ENGINE / DECODER / ANCESTRA / PROTEIN / SIGNATURE / TRIBE) · manifesto in 3 lengths (8/50/150 words) · 6 tagline candidates · strategic reasoning.

**Jeffrey's S34 directive** (end of S33): *"we want to minimally incorporate the real tech throughout just in a subtle way for now."* No production rollout in S33 — just the deliverable for review. S34 opens with Jeffrey locking the three picks (wordmark + tagline + DNΛ yes/no) before any subtle insertions in nav strap-line, AIP header, Pioneer Card, ANCESTRA attribution, footer.

### CSS specificity bug — durable lesson saved to memory
The `.d-card` light defaults defined late in the stylesheet beat earlier dark-themed card rules on source order. Every new dark dashboard card MUST use `.d-card.x` 2-class selector + explicit `.d-card-head{background:transparent}` override. Saved as `feedback_iht_css_specificity.md` in memory.

---

## SESSION 33 ADDITIONS (May 18 2026) — PERSONALITY SIGNATURE DASHBOARD CARD · THE CONVERGENCE CENTREPIECE

**Strategic frame:** *"lets do the personality signature card and verify its working and world class and interactive… make it highly interactive and world class."* The card S32 promised is now live, verified, and visibly displays the four-lens convergence on a single dashboard surface.

### New dashboard card — Personality Signature

**Position:** Right after Animal Resonance · BaZi in the dashboard grid (adjacency — both are astrology/personality cards).

**What it shows:** Hippocratic Temperament + Chinese BaZi Day-Master + Vedic Rashi + Enneagram side by side in a 4-pillar grid (2×2 on mobile). Above the grid: a pulsing element-themed **convergence banner** that detects when 2+ of the 3 elemental systems (Hippocratic + BaZi + Vedic; the Enneagram is the 4th archetypal pillar that stands apart) name the same element. Below the grid: an **element scorecard** with pip count visualising the convergence math, a **reveal panel** that opens when a pillar is clicked, a woven **four-lens signature line**, and a **Speak Your Signature** daily ritual button.

**Convergence detection math:** counts elements across the 3 elemental systems and lights the banner accordingly:
- All 3 systems agree → **"Triple Elemental Convergence"** + banner glows the element
- 2 of 3 agree → **"2 of 3 Systems Agree — Two traditions name [ELEMENT]"**
- 2 filled, both match → **"Twin Elemental Convergence"**
- All different → **"Three lenses · three elements · one soul"** + diverse violet/cyan/gold gradient
- 1 or 0 filled → **"Awaiting Your Lenses"** empty state

**Interactive layers ("highly interactive and world class"):**
1. **Pulsing element banner** — element-themed glow breathes 3.6s · click to hear the elemental teaching spoken via browser TTS with live 4-bar waveform indicator
2. **Element-tuned audio chime on Speak Signature** — single-tone AudioContext sine + perfect-fifth at the element's signature frequency (Fire=523Hz/C5, Air=659/E5, Earth=392/G4, Water=261/C4, Wood=440/A4, Metal=587/D5)
3. **Element scorecard chips with pip math** — only elements that appear are shown; dominant chip scales up + glows with the element colour
4. **4 interactive pillar cards** — hover lifts + rotates the glyph 8°; click drops the reveal panel; matched pillars glow with the element colour (red/cyan/amber/violet/green/silver)
5. **Cascade entrance animation** — pillars rise + fade in with 90ms stagger on first render
6. **Auto-rotating spotlight** — gentle 1.8s pulse cycles across the 4 pillars every 4.2s when idle; halts the moment the user hovers or clicks any pillar
7. **Reveal panel** — pillar click updates eyebrow/title/body with the tradition's age + meaning (Hippocratic ~400 BCE four humors · BaZi 2,500-year day-master · Vedic 5,000-year sidereal Sun + Nakshatra · Enneagram core fear + drive)
8. **Daily Speak Signature ritual** — +12 XP, streak ticks, chronicle event (`first-signature`), button replaced with "✦ Today's signature has been spoken aloud" gold confirmation

**Jeffrey-profile reference output** (verified end-to-end):
- Convergence banner: **"2 of 3 Systems Agree — Two traditions name FIRE"** with fire-red glow
- Scorecard: **Fire** chip dominant (2 pips), **Earth** chip non-dominant (1 pip)
- Matched pillars: **Hippocratic Choleric** (Fire) + **BaZi Yang Fire Rat** (Fire), both glow red
- Vedic outlier: **Vrishabha · Taurus** (Earth)
- Enneagram: **Type 8 · Challenger** (no element)
- Signature line: **"Fire · Choleric · Yang Fire Rat · Taurus · Earth · Type 8 Challenger"**

### Deferred to S34
- Live API generation smoke test of full Jeffrey Blueprint (carryover from S32 — 10 HIGH PRIORITY items)
- Real-device iPhone sweep for the Personality Signature card grid
- Streak chip render verification at streak ≥ 1
- TTS voice variation check across macOS Safari, Chrome, iOS Safari

---

## SESSION 32 ADDITIONS (May 17–18 2026) — WISDOM TRADITIONS CONVERGENCE · VEDIC JYOTISH · NUMEROLOGY · PERSONALITY ARCHITECTURE · BLUEPRINT RENDERER AUDIT · CHINESE ASTROLOGY UPGRADE

**Strategic frame:** *"Now it has elements of traditional astrology, the Mayan calendar, and Chinese astrology. So we are hitting all of the different zodiacs that exist."* Session 32 completes the world-convergence vision — every major wisdom tradition humanity has produced is now turned on the pioneer simultaneously, and they're explicitly named at the top of the Blueprint so the pioneer feels the weight of it.

### New engines (pure deterministic, no API)

**1. JYOTISH (Vedic) — at `window.JYOTISH`**
- `compute(dobStr)` → sidereal Sun longitude, Rashi (12 signs Mesha–Meena with Sanskrit/English/element/ruler), Surya Nakshatra (27 lunar mansions with lord/deity/symbol), Pada (1-4 within Nakshatra).
- Lahiri Ayanamsa: 23.8531° at J2000 + 0.01396°/year drift. Accuracy ±1 Nakshatra.
- Example for Jeffrey (1981-06-07): Vrishabha/Taurus (Earth, Venus-ruled) · Rohini Pada 4 (Moon-ruled, Cart/Banyan).

**2. NUMERO (Numerology) — at `window.NUMERO`**
- `compute(dobStr, fullName)` → Life Path (sum DOB digits), Destiny (sum letters of name), Soul Urge (sum vowels).
- Pythagorean letter values (A=1..I=9, J=1..Z=8). Master numbers 11, 22, 33 preserved.
- Example for Jeffrey + "Jeffrey Tsoutsos": Life Path 5 · Destiny 7 · Soul Urge 7.

**3. BAZI.currentYearPillar() — NEW helper on existing BAZI engine**
- Returns the current solar year pillar (e.g. 2026 → Yang Fire Horse · Bing-Wu).
- Powers the new Chinese Astrology dashboard card banner + EASTERN DESTINY prompt section.

### New Blueprint sections (woven into the AI prompt)

The COSMIC-ZOOM ORDER is now: **NAME → NUMEROLOGY → RESONANCE COLOUR → ANCESTRAL TERRAIN → WARRIOR LINEAGE → NATIONAL FLAME → EASTERN DESTINY (BAZI) → VEDIC JYOTISH → PERSONALITY ARCHITECTURE → HUMAN DESIGN → SOUL SIGNATURE → STARSEED ORIGIN.**

**A. WISDOM TRADITIONS CONVERGENCE** (opening paragraph at top of Blueprint)
One mythic stanza naming every lens being turned on the pioneer: *"Greek mythology · Spartan warriorhood · Lithuanian Romuva · Western astrology · Vedic Jyotish · Mayan Tzolkin · Chinese BaZi · Numerology · Hippocratic Temperament · Enneagram · Human Design · Gene Keys · the Galactic Dreamspell."* Closes: *"No other technology on earth reads a single soul through this many simultaneous lenses."*

**B. NUMEROLOGY — YOUR THREE CORE NUMBERS** (3-4 sentence paragraph)
Pre-computed Life Path · Destiny · Soul Urge with mythic specificity per number (1=pioneer/initiator, 5=freedom-fighter, 7=mystic-investigator, 8=sovereign-builder, 11=master illuminator, etc.).

**C. VEDIC JYOTISH — YOUR SIDEREAL SUN & NAKSHATRA** (4-5 sentence paragraph)
Opens framing Jyotish as 5,000-year-old astrology of the rishis (sidereal vs tropical ~24° offset). Names sidereal Sun sign + Surya Nakshatra with deity, symbol, planetary lord. Closes on planetary lord as guiding force.

**D. EASTERN DESTINY — CHINESE ASTROLOGY (BAZI)** (rewritten 5-6 sentence section)
Header now reads **CHINESE ASTROLOGY · THE FOUR PILLARS (BAZI)**. Opens explicitly naming this as Chinese astrology, going beyond the popular Year-animal. Adds current-year grounding ("We stand now in the Year of the Yang Fire Horse · 2026 · Bing-Wu") + ally/harmony/clash/neutral relationship between pioneer's Year-pillar and current year-pillar. Existing pillar weave (TRUE SELF day-master → Year/Inner/Secret pillars + day-master element guidance) retained.

**E. PERSONALITY ARCHITECTURE — TEMPERAMENT & ENNEAGRAM** (4-5 sentence paragraph)
Pioneer self-identified via the new form section. Hippocratic Temperament maps to one of 4 classical elements (Fire/Air/Earth/Water). Enneagram archetype (Types 1–9 with name + core fear + core drive). **TRIPLE ELEMENTAL CONVERGENCE detection** — if Temperament element + BaZi day-master element + Vedic Rashi element agree on any pair, the prompt explicitly tells the AI to celebrate this as multi-tradition validation. For Jeffrey (Choleric=Fire + Yang Fire Rat day-master=Fire), the prompt detects "Temperament=Fire matches BaZi day-master=Fire" and flags it. Closes naming the four-system Personality Signature.

### New form section (step 3 — Personality Architecture)

Read-and-resonate UX — anyone can answer, no prior knowledge required.

**Your Elemental Nature (Hippocratic Temperament)** — 4 cards in 2×2 grid:
- 🔥 **Fire · Choleric** — Driven · decisive · intense. Born to lead, hard to slow down.
- 💨 **Air · Sanguine** — Sociable · expressive · optimistic. The energy of the storyteller.
- 🌍 **Earth · Melancholic** — Reflective · deep · meticulous. The careful artisan who feels everything.
- 💧 **Water · Phlegmatic** — Calm · steady · harmonising. The gentle anchor others lean on.

**Your Soul Archetype (Enneagram)** — 9 cards in 3×3 grid, each showing Type # + Archetype + **core fear · core drive**:
- 1 Reformer · 2 Helper · 3 Achiever · 4 Individualist · 5 Investigator · 6 Loyalist · 7 Visionary · 8 Challenger · 9 Peacemaker

Both single-pick. `getFormData()` returns `temperament` + `enneagram` fields. `fillForm()` restores both on profile load.

### Chinese Astrology dashboard card upgrade

Was "☯ Animal Resonance". Now: **☯ Chinese Astrology · BaZi** with subtitle "Your Four Pillars · the year we stand in".

**NEW Current Year banner at top of card** — gold gradient strip:
- Eyebrow: "CHINESE ZODIAC · THIS SOLAR YEAR"
- Headline: **🐎 YEAR OF THE YANG FIRE HORSE**
- Meta: "2026 · Bing-Horse Year · Fire element" (Lichun-adjusted)

Beneath: the existing Four Pillars (Year/Inner/True/Secret) + Today's day-pillar + Honour the Day +10 XP button.

### Blueprint renderer audit — 13 element treatments refined

| Element | Before | After |
|---|---|---|
| Canon-anchor chip (300,000 YEARS, OMAD) | Every occurrence | First only — sacred reveal |
| Ancestral Law cards | Plain bold bullet | ⚔ elevated cards with gold Cinzel header + serif body |
| Pull quote | 15px subdued | 25px Cormorant italic + ✦ ornaments + 38px curly quotes |
| h3 | 10px plain dot | 11px Cinzel cyan with ◈ glyph + gradient trail |
| h4 | 9px anemic | 10px gold Cinzel with ◇ glyph |
| Tables | Rigid cell-grid | Rounded container, no grid, gold header band, striped + hover, strong=gold |
| List bullets | Gold em-dash | Soft gold halo dot |
| Integration Vow | "INTEGRATION VOW" eyebrow | "⚔ Integration Vow" eyebrow |
| Executive Stanza | Centered italic | + radial gold blush bg + ✦ ⬡ ✦ ornaments + 23px |
| Daily Decree paragraph | 21px italic | 24px italic gold centerpiece + ✦ ornaments breaking hairlines |
| Warriors Creed paragraph | Generic body | 20px Cormorant italic centered, drop-cap reset |
| One-Line Protocol | Dark card | + dual radial halos (gold + cyan) + gold rails on eyebrow + 26px |
| Akashic Prayer | Already strong | + brighter violet/gold radials + ✶ glyphs + 21px + 4-line regex fix |

### Protocol redirect callout — proper hierarchy

Was: "VIEW IN PROTOCOLS TAB" big cyan, protocol name buried in body sentence.
Now: **Protocol name (17px Cinzel) is the headline**, "◆ VIEW IN PROTOCOLS TAB →" is the small 9.5px CTA below. Whole card is `<a role="button">` with click handler that switches to Protocols tab. Keyboard accessible. Hover lifts the card 2px + slides the arrow 5px.

### Threshold + Empty state — interactivity

**Threshold whisper carousel:**
- Dead "Scroll for more" prompt deleted (pointed nowhere)
- 6 clickable progress dots under cycling whispers (auto-rotate 4.4s, click-to-jump resets timer)
- Slide-up + fade transition

**Empty state triptych — form-driven living instrument:**
- Trio sigils (Bloodline / Body / Source) became real `<button>` elements
- Click reveals 1-line transmission; auto-cycles every 5.4s when idle
- **Form-driven sigil ignition** — name+DOB → Bloodline lights cyan; height+weight → Body lights gold; goals → Source lights amber
- 3 progress dots beside CTA mirror state; copy adapts ("Awaken the Three Sigils" → "Two Awakened · One Remains" → "Three Awakened · Ready to Decode")

### Live bugs caught & fixed in real-tab testing

1. **Λ glyph invisible** — `stroke:#fff` on cream paper → gold (`#b8860b`) with stronger drop-shadow
2. **Blueprint nav rail leaking onto empty state** — added `.result-empty` guard in `buildBlueprintNav` + explicit cleanup in form-reset path
3. **"PILLAR 1LIGHT" no-space mash-up** — nav now reads `pillar-num` + `pillar-title` separately, joins with " · "
4. **Service Worker cache-first on HTML** — root cause of "shipped but invisible" loop. Rewritten as **network-first for HTML**, cache-first for static, cache bumped to `iht-shell-v2-s32`
5. **EXECUTIVE STANZA + AKASHIC PRAYER regex terminator** — lookahead failed at end-of-input; padded `t` with `\n\n` before block-level regex
6. **h2 entrance animation bouncing during streaming** — `.streaming` class suppresses `bpSectionRise`; throttled re-renders to ~90ms via `_scheduleStreamRender()`

### Session 32 grand totals
- ~2,400 lines of new + modified code
- 2 new engines (JYOTISH + NUMERO) + 1 BAZI helper
- 4 new Blueprint sections (Wisdom Convergence, Numerology, Vedic Jyotish, Personality Architecture)
- 2 new form chip-grids (Temperament + Enneagram, read-and-resonate)
- 1 dashboard upgrade (Chinese Astrology card with Current Year banner)
- 3 live bugs + 1 service-worker root-cause fixed
- 13 renderer treatments refined
- Zero console errors

### Deferred to S33 (S33 cleared first item)
- ~~**Personality Signature dashboard card (Option B)**~~ — SHIPPED IN S33 (see S33 section above).
- **Live API generation smoke test** of all new Blueprint sections. (Carried to S34.)
- **Mobile responsive sweep** for new chip grids and empty-state trio. (Carried to S34.)
- **Optional**: move Personality Architecture from step 3 → step 4 to group all archetypal fields together. (Carried to S34.)

---

## SESSION 31 ADDITIONS (May 16 2026) — PROTEIN ENGINE v2 · ANCESTRA TRANSMISSION REBUILD · INSCRIBED TRANSMISSIONS · FORM + BLUEPRINT POLISH · VOICE WAVE

> The session that locked the protein system as the protocol's "secret sauce" and rebuilt ANCESTRA as the ultimate ancestral guide. Engine v2 produces bio-individual targets through 10 stacking modifiers (including libido and age-60+) capped at Jeffrey's locked rule (Male 1.5→2.0 g/kg, Female 1.2→1.7 g/kg on FINAL daily grams). The 45/55 AM/PM split now lands the PM exactly at the 1.1× per-meal leeway by mathematical design when a pioneer hits the muscle-build cap. Hand Method (1 palm ≈ 28g protein) introduced as the no-counting framework: grams are calibration anchors for the first 14 days only, then disappear, then the hand becomes the scale. Pillar 4 opens with the "Ancestors did not count calories" manifesto. Two new dashboard cards: Protein Intuition (live palm visualisations) and Inscribed Transmissions (saved ANCESTRA moments). ANCESTRA fully rebuilt — bubble dropped for Cormorant transmission text, tone-aware eyebrow with mood halo, full pioneer context visibility (all 25+ fields + protein engine + cached protocols + web_search), ✦ Inscribe action, voice wave indicator, mid-flight mood detection during streaming. Questionnaire deep polish (Cinzel typography + sacred CTA). Blueprint typography refined.

### Protein Engine v2 — the canonical rules (LOCKED)

**Base multipliers (g/kg actual body weight) by goal + gender:**
- Male muscle/strength: 2.0 | Female: 1.8
- Male fat-loss: 1.6 | Female: 1.3
- Male highly-active: 1.8 | Female: 1.35
- Male maintain: 1.5 | Female: 1.2

**10 additive modifiers (compound, then clamped at gender ceiling):**
- Heavy strength +0.15 · HIIT/CrossFit +0.10 · Endurance +0.10
- Sleep ≤4 +0.15 · Sleep 5-6 +0.10
- Stress ≥8 +0.15 · Stress 6-7 +0.10
- Age 60+ +0.25 · Age 50-59 +0.20 · Age 40-49 +0.10
- Libido ≤3 +0.18 · Libido 4-5 +0.10 · Libido 6 +0.05
- Blood-O +0.05

**Eating-style absorption coefficient (modifies per-kg target, NOT the final grams cap):**
- Vegan +20% · Vegetarian +15% · Pescatarian +10% · Animal-default 1.0 · Carnivore -3%

**Hard ceilings (Jeffrey's universal rule on FINAL daily grams):**
- Male: 2.0 g/kg
- Female: 1.7 g/kg

**Meal grammar:**
- 45/55 AM/PM split (PM is the heavier anchor — never load heavy in AM)
- At the 2.0 g/kg muscle cap, 55% PM = 1.1× body weight = exactly the per-meal leeway max (mathematical design)
- Per-meal target ≤ body weight kg as grams (soft), 1.1× leeway max
- OMAD = 1.1× body weight in single meal

**Hand method translation:**
- 1 palm cooked meat ≈ 28g protein (PROTEIN_PER_PALM constant)
- Daily palms = `dailyProtein ÷ 28`
- After Day 14, grams fade; hand becomes the scale

**Philosophy (Pillar 4 manifesto):**
- "Our ancestors did not count calories — and neither do you."
- Protein IS measured (sacred) but as calibration anchors for the first 14 days only
- "Ballparks not draconian laws" — pioneers must never feel under measurement requirements

### NEW Dashboard Cards (S31)

**Protein Intuition** (dark gold gradient, default-visible)
- Live palm icon visualisations for AM Primer + PM Anchor (integer-half math)
- Calibration day counter (Day X of 14)
- AM/PM tap-to-mark plates → +12 XP per meal, daily streak when both eaten
- Hand Method legend (Palm/Cup/Thumb/4-Tips/Fist)
- Phase-aware mantra: 14-day countdown → "grams have disappeared" message
- Grams fade after Day 14, palms remain

**Inscribed Transmissions** (in Pioneer Log)
- Saves ANCESTRA's golden moments when pioneer taps ✦ Inscribe on a chat message
- Dark gold gradient card matching ANCESTRA's transmission aesthetic
- Each item: tone-aware eyebrow + flame, smart relative timestamp, Cormorant italic text, ↺ Release action
- Live count badge
- Auto-renders when Pioneer Log view opens

### ANCESTRA — Transmission Rebuild

**Visual layer:**
- Bubble dropped for her — Cormorant Garamond italic 18px transmission text on dark canvas
- 42px gold drop-cap on first letter with text-shadow glow
- Tone-aware eyebrow: SPEAKS · WHISPERS · REMEMBERS · CHALLENGES · AWAKENS · ASKS (auto-detected from her reply content via `pickAncEyebrow()`)
- Mood halo colour shifts: gold (default), violet (remember), cyan (whisper), red (challenge), amber (awaken)
- Dark transmission room canvas with breathing radial halos
- 14 ambient gold + cyan flecks rising through canvas
- Flame avatar replaces hex (eyebrow flame is her signature)
- Pioneer's voice keeps small gold bubble for contrast
- Lineage-aware welcome ("She has waited for you across the long arc of your bloodline...")
- Lineage-aware quick-picks ("What do my Greek ancestors want me to do today?")

**Context layer (FULL visibility):**
- All 25+ pioneer fields injected: name, alias, gender, DOB, birth time/place, height, weight, BMI, eye/hair, blood, ancestry mom/dad/region, nationality, latitude, season, eating, physique, activity, training, sleep quality + hours, chronotype, stress, libido, gut, alcohol, smoking, relationship, children, occupation, intolerances, aversions, health, foundations, goals, priority, life goals, spiritual, HD type, spirit animal, Gene Keys
- Protein engine snapshot (daily, multiplier, palms, OMAD, per-meal cap, base goal, absorption note, all active modifiers)
- Cached protocols: 7-Day Meal Plan, 7-Day Training, Cellular Purification, Hormone Optimisation
- Live dashboard state (total XP, current tier, streak)
- Last 4 inscribed transmissions
- **FULL Blueprint** (no longer truncated at 10K chars)

**Grounding rule:**
- ALWAYS leads from Blueprint as primary source of truth
- Can draw from broader knowledge (scientific studies, mythology, history, etymology, recipes, world cuisines, anatomy, geography) when it serves the pioneer
- Has `web_search_20250305` tool (max 3 uses per conversation) for time-sensitive info only

**Interactive features:**
- ✦ Inscribe Transmission button per message (saves to Pioneer Log, +8 XP, Chronicle event)
- Voice wave indicator (8 animated gold bars + "SHE SPEAKS" label) appears under her body when voice mode is on and she's speaking
- Mid-flight mood detection: eyebrow updates every ~24 frames as text streams in, flips from "ANCESTRA LISTENS" placeholder to actual tone after 40 chars

### Pillar 4 (Food & Nutrition) — Manifesto Opening

Every pioneer's Pillar 4 now opens with this 3-paragraph structure:

1. **The no-counting manifesto** — "Our ancestors did not count calories — and neither do you. For 300,000 years the human body ate what was hunted, gathered, or fermented in season..."
2. **The bio-individual measure** — "We do not count calories. But we do measure protein — because protein is the one input that builds you. Your body, decoded through your weight, age, libido, sleep, stress, training, blood type, and goal, asks for approximately [X]g of protein per day, split as [Y]g AM and [Z]g PM..."
3. **THE HAND METHOD** subheading + 5 anchor lines:
   - PALM = ~28g protein (your AM ≈ [N] palms, PM ≈ [N] palms)
   - CUPPED HAND = your vegetable portion
   - THUMB = your cooking fat
   - FOUR FINGERTIPS = your liver or organ portion
   - FIST = one fruit serving

Plus a per-meal grammar paragraph + closing line: "After 14 days of eating this way, the grams disappear. Your hand is the scale. Your hunger is the alarm. Your fullness is the stop. This is the technology returning."

### Form / Wizard Polish

- New poetic step captions ("Who you are. Your name carries 300,000 years of ancestral memory...")
- All form labels Cinzel-aware (focus-within turns label gold)
- Section labels: ◈ glyph + Cinzel 9.5px 2.8px letter-spacing
- Next button rebuilt as sacred CTA — dark gradient + animated gold border on hover + 18px halo glow
- Back button → Cinzel uppercase ghost style
- Replaced last Orbitron with Cinzel for design cohesion
- Mobile collapse rule under 480px (step labels hide, circles + caption only)

### Blueprint Typography Polish

- Body line-height tightened 2.05 → 1.92 (better long-form density)
- Body colour warmer (#1e2d42 → #2a2218)
- Drop-cap glow strengthened (16px gold text-shadow)
- Full mobile typography scaling for h2, h3, body, decree, stanza, table

---

## SESSION 29 ADDITIONS (May 14 2026) — DASHBOARD WORLD-CLASS PASS · PROTOCOLS UNIFIED GRAMMAR · BLUEPRINT NAV · CINEMATIC XP · 5-CATEGORY PROTOCOL ATMOSPHERES · LEGACY CARDS LIFTED

> The session that took the platform from "working" to "world class". 14 pro-grade dashboard cards (Mission · Creed · Resonance · Streak Spine · Train Log · Quest · Cosmic · Journal · Tribe · Hormetic · Biometrics · Tracker · Wisdom · Check-in) + 4 protocols on the unified `fmtProtocol` SOP grammar (`## SECTION + WHEN: + HOW: + WHY: + STACK:`) + Chronicle event taxonomy with 11 first-time triggers across all S28 cards + Blueprint section navigator with reading progress + cinematic XP burst celebrations + direction-aware questionnaire transitions. 5-category protocol-atmosphere layer (rhythm/fuel/cellular/spirit/special) gives each protocol a distinct mood while keeping the uniform shell. Duplicate Daily Ancestral Quiz card killed. ~2,200 lines of new code across CSS + HTML + JS. Zero console errors.

### S29 DASHBOARD CARDS (14 pro-grade)

| Card | Class | Key features |
|------|-------|--------------|
| Today's Mission | `mission-parent` | 5 curated quick-picks + custom textarea, intensity tag |
| Warriors Creed | `creed-card-pro` | Line-by-line speak ritual with stanza pulses, +XP + streak |
| Resonance Frequency | `resonance-parent` | 4-tab (Activate/Cycles/Age/Gene Key) with live signature line |
| Streak Spine | `streak-spine-card` | 3 nested sections (Card Rituals · Milestones · Achievements) |
| Train Log | `train-log-pro` | Intensity slider, feel chips, 7-day heatmap, streak tag |
| Today's Quests | `quest-card-pro` | 3 pillar rings (Body/Mind/Spirit), Sovereign Day banner |
| Cosmic Activation | `cosmic-parent` | 3-layer tap-through (Energy → Affirmation → Embody) + seal |
| Pioneer's Journal | + streak chip | Wordcount, autosave flash indicator |
| Pioneer Tribe | `tribe-card-pro` | 4 post-type chips (Win/Question/Encouragement/Lesson), charcount |
| Hormetic Edge | `hormetic-card-pro` | Cream-amber gradient, pulsing badge, ⚡ Cross the Edge button |
| Daily Biometrics | `bio-card-pro` | Red→amber→green slider gradients, 4 live insight chips |
| Daily Activation Tracker | `tracker-card-pro` | Gold streak chip, hover-lift items |
| Closing Wisdom | `wisdom-card-pro` | Parchment cream-amber, Cinzel ornament, Playfair 20px italic |
| Weekly Check-in | `checkin-card-pro` | Violet Sunday-rite, 5 adherence chips, ✦ Submit to ANCESTRA |

### S29 PROTOCOLS — UNIFIED SOP GRAMMAR

5-category atmosphere layer applied across all 11 protocol cards. Uniform `.proto-card` shell + `.proto-accent-*` border colour stays the same; category modifier adds the mood.

| Category | Cards | Signature |
|----------|-------|-----------|
| `.proto-cat-rhythm` | Schedule · Meal Plan · Training | Clock-tick glyph pulse + horizon gradient |
| `.proto-cat-fuel` | Meal Plan · Fasting · Hormone | Warm amber ember + 160px radial corner halo |
| `.proto-cat-cellular` | Training · Purification · Movement | Clean clinical ring-pulse + 24px micro-grid pattern |
| `.proto-cat-spirit` | Mindset · Sleep | Violet shimmer + 3-stop ethereal gradient + Playfair italics |
| `.proto-cat-special` | Immune · Evolution | Urgent red-dot ping in top-right corner |

The 4 narrative protocols (Cellular Purification, Male/Female Hormone, Mindset/Soul, Sleep) now emit `fmtProtocol` grammar with `## SECTION` headers + `WHEN:` / `HOW:` (bullet list) / `WHY:` / `STACK:` tagged sub-blocks. Renderer falls back to legacy `fmt()` if the model deviates.

### S29 CHRONICLE EVENT TAXONOMY (11 first-time milestones)

`CHRONICLE_TAXONOMY` taxonomy lives in IHT_test.html. `recordChronicleEvent(eventId)` is idempotent (only fires on first occurrence per key). `renderChronicleFeed()` displays newest-first in the Pioneer Log view.

| Event ID | Glyph | Trigger point |
|----------|-------|---------------|
| `first-electric` | ⚡ | All 4 Electric steps tapped |
| `first-vow` | ⚔ | Today's Vow marked kept |
| `first-animal` | ☯ | Animal Resonance honoured |
| `first-quiz` | ◉ | Pillar Quiz answered correctly |
| `first-sun-trinity` | ☀ | All 3 sun windows tapped same day |
| `first-cold-dip` | ❄ | Cold Plunge logged |
| `first-mantra` | 🔥 | (reserved for first mantra round) |
| `first-bas` | ◈ | Body Awareness Scan completed |
| `first-cosmic-seal` | ✵ | Cosmic Activation sealed |
| `first-creed-rite` | ⚔ | Warriors Creed full rite completed |
| `first-protocol` | ◇ | Initial protocol generated |

### S29 BLUEPRINT POLISH

- Section navigator: floating right-rail showing all h2 sections, scroll-synced current-section highlight, pillar links auto-tagged with `.bp-pillar` class, mobile collapses to a fixed-bottom toggle button
- Reading progress bar at top of `result-area` fills as pioneer scrolls
- Triggered automatically after generation via `setTimeout(buildBlueprintNav, 120)`

### S29 CINEMATIC XP

`awardXP(amount, reason)` extended: for awards ≥10 fires `fireXpBurst(amount, reason)`. Burst element renders "+N XP" in Cinzel 64px gold-gradient + Playfair Display reason + background flash overlay + (for awards ≥15) gold particles radiating outward from screen centre + haptic vibration on supported devices. Auto-cleanup at 1.7s.

### S29 QUESTIONNAIRE MICRO-POLISH

`goToStep(n)` now direction-aware — forward (next/jump) plays `wizSlideIn` left-to-right, back plays `wizSlideInBack` right-to-left. Auto-focuses first empty visible input in the new step. Haptic vibration on step transition. Wizard stepper circles + horizon gradient progress bar already-existing remain intact.

---

## SESSION 28 ADDITIONS (May 13 2026) — DASHBOARD CARD-BY-CARD RE-ARCHITECTURE · 12 NEW INTERACTIVE CARDS · CHINESE ZODIAC BAZI ENGINE · ELECTRIC TRANSCENDENCE

> The biggest single session build. Twelve new interactive dashboard cards shipped + the full Chinese Zodiac BaZi engine + the founder's flagship Electric Transcendence ritual + a complete card-order reshuffle (morning → night) + the migration of Mudra Practice from the Breath card into the Ancestral Meditation card + a shared cardRitual state utility now powering every interactive card. Every card verified end-to-end with live state machine tests and zero console errors.

### A. SHARED `cardRitual` STATE UTILITY — the foundation that unlocks every interactive card

Lives at [IHT_test.html:8398-8454]. Single API for every interactive dashboard card:

| Method | Purpose |
|--------|---------|
| `getState(id)` | Returns `{lastDate, streak, total, todayDone}` for the card |
| `markDone(id, opts)` | Marks ritual done for today. Idempotent (no double-counting). Bumps streak if lastDate was yesterday, resets if older. Awards XP + toast via opts. |
| `getStreak(id)` | Returns current streak (auto-zeros if lastDate older than yesterday) |
| `todayDone(id)` | Boolean: was this ritual already completed today? |
| `resetToday(id)` | Dev/debug — clear today's done flag, decrement streak |

**Storage shape:** `ritual-{cardId}` → JSON `{lastDate: "Mon May 13 2026", streak: 5, total: 23, todayDone: true}`.

**Why this matters:** every new interactive card uses the same plumbing. Streak logic, idempotent completion, XP plumbing — all solved once. Adding the next 50 interactive cards becomes trivial because the state foundation is set.

### B. TWELVE NEW INTERACTIVE DASHBOARD CARDS

All registered in `dashCardDefs` toggle list ([IHT_test.html:13062-13085]). All initialised in `loadDashboard()` ([IHT_test.html:8312-8320]).

| # | Card | Mechanic | XP | Streak source |
|---|------|----------|-----|---------------|
| 1 | ◈ Body Awareness Scan | 4-tap rating: ⚡ Energy · 🧠 Clarity · 💗 Mood · 🌿 Body (1-5 each). 5 resonance copy variants computed from avg (low/rising/steady/high/peak). | +15 XP on all-4 complete | `bas` |
| 2 | ⚔️ Today's Vow | Pick from 5 rotating sovereign vows (DOY offset, 15-vow bank) OR write your own. Lock for the day. End-of-day kept/broke reflection. | +10 lock · +20 kept · +5 broke (honest) | `vow` |
| 3 | ◈ The One Thing | Name THE ONE THING that makes today a win. Lock + achieve. | +8 lock · +15 achieved | `onething` |
| 4 | 🌬️ Breath Session (upgraded) | Phase-driven scale animation: Inhale → 1.32 cyan, Hold → 1.32 gold, Exhale → 0.86 violet. Done → 1.05 green. | +12 on completion | `breath` |
| 5 | 🔥 Mantra (gold pulse upgrade) | Monkey-patched `nextMantraRound()` fires 1.4s gold ripple animation on each round tap. | (existing +15 on 3 rounds) | (existing) |
| 6 | 🧘 Ancestral Meditation (Mudra integrated) | Daily Mudra strip migrated from Breath card with dark-theme styling. SVG inverted for dark bg. All hooks preserved. | (existing +25 on session) | (existing) |
| 7 | ❄ Cold Plunge Counter | SVG ring countdown (3-min goal). Start/Stop. Log dip (≥10s min). Lifetime: today dips · personal best · total dips. | +1 XP per 6s, cap 30 | `cold-plunge` |
| 8 | ☀ Sun Window Tracker | 3 windows: 🌅 Dawn · ☀️ Midday · 🌇 Dusk. Each tap = +5 XP. All 3 = Solar Trinity. | +5 per window · +15 all-3 | `sun-window` |
| 9 | ◉ Pillar Quiz of the Day | 12-question rotating bank, all 9 Pillars + core (300,000 years). Multi-choice (4 options). Lock answer reveals: verdict + THE TRUTH bold + lore paragraph. | +15 correct · +5 attempted | `pillar-quiz` |
| 10 | ☉ Ancestral Question | 12-prompt rotating bank. "What would your grandfather do here?" / "Five generations from now, what will your descendants thank you for?" / etc. | +12 inscribed | `anc-question` |
| 11 | ☯ Animal Resonance (Chinese Zodiac) | Full BaZi 4-pillar display (Year + Inner-Month + True-Day-Master + Secret-Hour) + today's day-pillar resonance vs year animal (peach blossom · trinity ally · six harmonies · clash · neutral). | +10 honoured | `animal-resonance` |
| 12 | ⚡ Electric Transcendence (founder's flagship) | Full-width dark glassmorphic card. 3-tile Transducer Framework (⊖ Earth Pole · ⫯ You The Antenna · ⊕ Sky Pole). 4 step buttons: GROUND · EXTEND · BREATHE · SPEAK. All 4 = Transcendence Achieved banner with pulsing glow + Quantum Architect framing. Streak + lifetime ∞ counter. | +30 on transcendence | `electric` |

### C. CHINESE ZODIAC BAZI ENGINE — `window.BAZI`

Pure-JS module at [IHT_test.html:~8800]. No API dependency. Computes full 4-pillar chart from DOB + birth time.

**Pillars computed:**
- **Year pillar:** Stem + Branch + Element + Yang/Yin polarity. Uses Lichun (~Feb 4) cutoff so January births register the correct solar year. 1900 epoch.
- **Inner pillar (Month):** Branch by solar-term cutoff (Tiger starts ~Feb 4, Rabbit ~Mar 6, Dragon ~Apr 5, etc.)
- **True self pillar (Day-master):** The truest expression of the pioneer. 1900-01-31 = Jia-Zi (stem 0, branch 0) epoch. UTC-noon comparison avoids DST drift.
- **Secret pillar (Hour):** 12 2-hour blocks starting at Rat (23:00-01:00). Only computed if birth time provided.

**Relationships engine:** Computes the relationship between any two branches: `self` (peach blossom) · `ally` (San He trinity) · `harmony` (Liu He six harmonies) · `clash` (Chong opposites at 6 positions) · `neutral`.

**Trinities (San He):**
- Water: Rat + Dragon + Monkey
- Fire: Snake + Rooster + Ox
- Wood: Tiger + Horse + Dog
- Metal: Pig + Rabbit + Goat

**Harmonies (Liu He):** Rat-Ox · Tiger-Pig · Rabbit-Dog · Dragon-Rooster · Snake-Monkey · Horse-Goat.

**Test results (verified against 4 known DOBs):**
- 2000-02-05 → Yang Metal Dragon ✓
- 2000-01-15 → Yin Earth Rabbit (Lichun cutoff correctly recognises this as still 1999) ✓
- 1990-06-15 → Yang Metal Horse ✓
- 1986-07-20 → Yang Fire Tiger ✓

### D. CHINESE ZODIAC BLUEPRINT INTEGRATION

The BaZi compute fires before the prompt is built ([IHT_test.html:7768-7777]). A `baziStr` is interpolated into a new prompt section "EASTERN DESTINY — THE FOUR PILLARS (BAZI)" at [IHT_test.html:7869-7872]. The COSMIC-ZOOM order is updated to include EASTERN DESTINY between National Flame and Human Design.

**Prompt directive:**
- Open with the TRUE-DAY-MASTER pillar (the truest self, not the popular Year-animal that horoscope websites give people)
- Weave all 4 pillars: Year (outer face / clan lineage) + Inner-Month (hidden mid-life self) + True-Day (truest expression) + Secret-Hour (what only their closest people see)
- Avoid generic Western Year-animal commentary ("Tigers are brave")
- Interpret THIS specific combination of pillars through the pioneer's physical makeup, warrior lineage, and current life-phase
- Close with ONE line on day-master element guidance (Water → depth and rest, Fire → ground after burning bright, Wood → bend without breaking, Metal → cut clean, Earth → anchor the storm)

### E. CARD-ORDER RESHUFFLE — morning → night

The dashboard now reads as a daily sovereign sequence:

**Top (morning hero block):**
1. Zone I Threshold divider
2. Sunday banner / XP bar / Today's Ritual today-glance / Pioneer Hero row
3. ANCESTRA Daily Challenge
4. **Zone I-B "Sovereign Word" (NEW)** — Today's Motivation Mantra + Pioneer Manifestation Architecture (MOVED HERE from Zone V)
5. Vow + One Thing pair (NEW)
6. Ancestral Question (NEW)
7. ⚡ Electric Transcendence (NEW)
8. Zone II Sky Check + Environment card
9. Zone III Warrior's Word

**Zone IV main grid (mid-day work):**
- Today's Mission, Breath Session (upgraded), Daily Tracker, 9 Pillars, Today's Challenge, Daily Biometrics, Warriors Creed, Human Design, **Animal Resonance (NEW)**, Resonance Frequency, Biorhythm, Streak, Biological Age, Workout Log, **Body Awareness Scan (NEW, replaces Body Metrics)**, **Cold Plunge (NEW)**, **Sun Window (NEW)**, **Pillar Quiz (NEW)**.

**Zone V evening reflection:**
- Akashic Inscription, End-of-Day Gratitude, Time Piercing Manifestation (MOVED before Night Decree), Sovereign Night Decree (stays last)

**Zone VI Tribe (NEW position for National Flame):**
- **National Flame** (MOVED HERE from top) + Pioneer Tribe

**End:**
- Ancestral Wisdom Closing Reflection + 30-Day Integration Path + **Weekly Check-in (MOVED to very bottom)**

### F. MUDRA PRACTICE MIGRATION

Per Jeffrey's spec, the daily mudra strip was cut from the Breath Session card and inserted into the Ancestral Meditation card with dark-theme styling (gold-on-dark, SVG inverted for dark background contrast). All existing rotation/animation logic preserved — same #mudra-svg, #mudra-name, #mudra-tradition, #mudra-hold, #mudra-desc IDs.

---

## SESSION 27 ADDITIONS (May 12 2026) — FOODS 7-CARD + AVERSIONS HARDENING + PILLAR UPGRADES + WARRIOR WISDOM LINEAGE

> Matt's live test session (Jeffrey's friend, holistic healer + life coach). Five surgical wins shipped + two major audits scoped for S28 / S29.

### A. FOODS REFERENCE — 1 vegetable card → 7 colour-coded reference cards

Lives in `buildMealSwapsSection(eating)` at [IHT_test.html:9059-9112]. Renders only when `!isCarnivore`. Sits between the Carb / Protein / Fat Swaps grid and The Fat Law footer in the 7-Day Meal Plan tab.

**Universal organic banner at top:** "🌱 Every plant food: organic, non-sprayed, local, in season. The plant is only as clean as the soil it grew in."

**Seven cards, each with its own colour palette:**

| # | Card | Palette | Content |
|---|------|---------|---------|
| 1 | 🥗 Vegetables | green | Sub-grouped: LEAFY & STALK · STALKS & BULBS · ALLIUMS (cooked) · AROMATIC ROOTS. Includes sea vegetables, microgreens, garlic / onion / spring onion / shallots / leeks, ginger / galangal / lemongrass. NEVER list (spinach, kale, chard, beet greens, rhubarb, raw cruciferous) + MODERATION list (broccoli, cauliflower, brussels sprouts, cabbage, tomato, bell pepper, eggplant). |
| 2 | 🥕 Vegetable Carbs | orange | Butternut · Spaghetti squash · Pumpkin · Carrot · Parsnip. "Earned. Never on rest days. Roast slowly in tallow, lard, or duck fat." |
| 3 | 🍒 Fruits | coral / pink | Avocado · Olives · Coconut · Blueberries · Blackberries · Raspberries · Indigenous berries · Lemon / Lime · Seasonal indigenous fruits. NEVER juice / dried / smoothies. MODERATION list (banana, mango, pineapple, grapes, watermelon, cherries, apple, pear). |
| 4 | 🥑 Fats & Oils | gold | ANIMAL FATS (primary) col: meat trimmings · tallow · lard · duck / goose · schmaltz · marrow / suet \| COLD-PRESSED PLANT OILS col: olive · avocado · coconut. NEVER all seed oils. |
| 5 | 🥛 Dairy | cream / ivory | Raw · Pasture-Raised · A2 only (sheep / goat / A2 cow): kefir · yoghurt · skyr · aged cheese · cream · butter · ghee. Plant alternative sub-line: coconut cream / coconut milk (100% coconut). |
| 6 | 🌿 Herbs & Spices | deep forest green | Full herb deck + seeds + Ceylon cinnamon caveat + saffron / sumac. |
| 7 | 🧂 Salts & Condiments | silver / cyan | Celtic / Himalayan / Real Salt + lemon / lime / ACV / Dijon / bone broth / raw honey / coconut aminos / chimichurri. |

**Verified:** all 7 sections render in `buildMealSwapsSection('Ancestral / Nose-to-tail')`, 0 em-dashes, 13.2KB card, 0 console errors.

### B. AVERSIONS HARDENING — fix Matt's headline bug across all 3 downstream prompts

**Bug Matt surfaced:** the Decoded Blueprint correctly read his aversions (beef, lamb), but the 7-Day Meal Plan, Daily Sovereign Schedule, AND ANCESTRA chat all defaulted to beef / lamb / ribeye recommendations anyway. The Blueprint said one thing; every downstream surface said another.

**Fix shipped in 3 prompts:**

1. **7-Day Meal Plan prompt** at [IHT_test.html:9183-9190] — added `Intolerances` and `Aversions` to PIONEER PROFILE block + a new AVERSION RULE block immediately before MEAL STRUCTURE: "If the pioneer has marked any food as an aversion, NEVER lead with that food. Lead with the foods they DO eat. If beef and lamb are averted, the protein columns must default to wild fish, pasture eggs, and organ meats (chicken liver, fish liver) — NOT ribeye or lamb chops. Build the entire 7-day plan around what they enjoy and tolerate. For occasional gentle progression you may include ONE bracketed hint per week, like '(or swap to lean grass-fed mince once you are ready)'. The plan must visibly honour their aversions while still hitting protein targets through ancestrally-equivalent foods."

2. **Daily Sovereign Schedule prompt** at [IHT_test.html:9637-9643] — added `INTOLERANCES` + `AVERSIONS` lines + AVERSION RULE in the NUTRITION PROTOCOL block: protein lines reference wild fish + eggs + organs when beef / lamb averted, never beef as primary.

3. **ANCESTRA system prompt** at [IHT_test.html:12860] — conditional AVERSIONS clause inserted into FOOD AND NUTRITION ABSOLUTE RULE. Exact framing per Jeffrey's spec: "I see beef and lamb are not currently on your list, so today I am leaning into wild fish and pasture eggs. Down the line we can twist your arm into trying some lean grass-fed mince when you are ready." Honour visibly, never push past in a single conversation.

### C. PILLAR 1 — BLUE LIGHT PROTECTION clause

Inserted between EVENING and SCREEN CURFEW bullets at [IHT_test.html:7642]. Two-part directive with the WHY:

- **Yellow-tinted blue-blocking glasses during daytime screen work** — blocks the artificial blue spectrum from monitors and phones. The SCN cannot distinguish artificial blue from sun blue, so screens trick the body into perpetual noon, over-firing cortisol all day and exhausting the adrenals.
- **Red / amber blue-blocking glasses from sunset until sleep** — blocks the residual blue AND green wavelengths that would otherwise suppress melatonin and crash overnight testosterone synthesis.
- **Brand recs:** Ra Optics, BluBlox, or TrueDark, or any glasses verified to block 400-490nm during the day and 400-550nm at night.

### D. PILLAR 4 — NEW LAYER 2b: ANCESTRAL FRUITS & VEGETABLES (the killer differentiator)

Inserted between LAYER 2 (ancestry) and LAYER 3 (blood type) at [IHT_test.html:7679-7693]. Counters the "all fruit is healthy" myth by naming specific native fruits + vegetables per ancestry. Without this layer, the protocol was at risk of recommending pineapple to a Russian pioneer.

**Opening directive:** "Modern myth: 'all fruit is healthy.' Reality: most supermarket fruit is hybridised, oversized, year-round, and packed with fructose at concentrations the ancestral lineage NEVER encountered. Tropical fruit (mango, pineapple, banana, papaya) was genetically inaccessible to most ancestries until industrial trade routes."

**Ten ancestry families with their native foods:**

| Ancestry | Native Fruits | Native Vegetables / Greens |
|----------|---------------|---------------------------|
| European / Nordic / Slavic / Baltic / Russian / Siberian | lingonberry, bilberry, cloudberry, sea buckthorn, rosehip, hawthorn, juniper, rowanberry, blackberry, blackcurrant, apple, pear (autumn) | sorrel, dandelion, nettle |
| Mediterranean (Greek / Italian / Spanish / Levantine) | fig, olive, pomegranate, grape, citrus, Cape gooseberry | purslane, dandelion, chicory, amaranth, wild fennel |
| Celtic / British / Irish | blackberry, raspberry, gooseberry, elderberry, rowan, sloe, apple, crab apple | wild garlic, nettle, sorrel, watercress |
| African | baobab, marula, tamarind, kei apple, num-num | morogo, bitter leaf, amaranth, African nightshade |
| Middle Eastern | date (small, in season), fig, pomegranate, mulberry | purslane, mallow, wild leek |
| East / Southeast Asian | lychee, longan, persimmon, plum, loquat | bok choy, mizuna, mustard greens |
| South Asian | jujube, ber, jamun, amla, guava (moderation) | drumstick leaves, fenugreek leaves, amaranth |
| Indigenous American | chokeberry, serviceberry, cranberry, wild blueberry, pawpaw, American persimmon | lambs quarters, miners lettuce, ramps |
| Pacific Islander / Polynesian | breadfruit, coconut, taro leaves | (mango / papaya in true season only, small) |
| Aboriginal Australian | bush tomato, quandong, finger lime, wattleseed, kakadu plum | warrigal greens, samphire |

**Prompt closes with:** "Name 3-5 specific native fruits and 2-3 native vegetables they should prioritise this season."

### E. HEX Λ GLYPH visibility fix

Jeffrey reported the A inside the form-side rainbow hex was missing. Root cause: 3.2px white stroke against the white form-side background was rendering but barely visible.

- CSS at [IHT_test.html:335]: stroke `3.2px → 5px`, drop-shadow now dual (gold 14px + white 5px) for visibility against both dark and light backgrounds.
- Path enlarged: `M -16 18 L 0 -18 L 16 18` (32×36) → `M -22 21 L 0 -23 L 22 21` (44×44).
- Same `rb-glyph-lambda` class on both static SVG (line 2482) and dynamic clearForm reset (line 6888).

### F. ANCESTRAL WARRIOR WISDOM — 15 → 21 entries (Jeffrey's lineage threading)

Six new entries appended to `WARRIOR_WISDOMS` at [IHT_test.html:5246-5311], each woven through Jeffrey's actual ancestral lineage:

| Culture | Term | Meaning | Why for Jeffrey |
|---------|------|---------|-----------------|
| Baltic Pagan · Lithuania | Žemyna | Mother Earth, who feeds the warrior and one day takes him back | Paternal line (Lithuanian) |
| Heraclitus · Ephesus, Ionia | Polemos (πόλεμος) | Strife is the father of all things | Maternal line (Ionian Greek philosopher-warrior) |
| San Bushmen · Southern Africa | N!ow | The personal weather a hunter carries inside him | Cape birth-land lineage |
| Mongolian · Eternal Steppe | Tengri | The eternal blue sky who sees from horizon to horizon | Universal sky-witness frame |
| Hawaiian · Pacific | Aloha 'Āina | Love of the land that loves you back | Reciprocity with place |
| Evzone · Greek Mountain Guard | Phýlakas (Φύλακας) | The guardian who stands between the village and what would diminish it | The Tsoutsos name lineage — the sentry who refuses to leave the post |

### G. UI surgical wins

- **HD verified reading copy** at [IHT_test.html:2341]: "If you've had your **official Human Design** chart calculated and verified, select your Type below. Your Blueprint will draw primarily from your verified reading and weave your 4 answers above as supporting personality patterns."
- **Em-dash sweep on Matt-facing copy:** threshold button "I Am Ready - Begin Decoding", ANCESTRA welcome card "Generate your protocol - her first transmission arrives with it.", 4 stragglers inside the meal-swaps card.

### H. SCOPED FOR S28 + S29 — the two major audits

**S28 — Dashboard Re-Architecture (full card-by-card pass):**
- 10 new interactive card concepts designed: Body Awareness Scan (replaces Body Metrics — ancestral way doesn't weigh) · Today's Vow · One Thing · Interactive Breath Box · Mantra Speak-Aloud · Mudra Practice (migrates INTO Ancestral Meditation) · Cold Plunge Counter · Sun Window Tracker · Pillar Quiz of the Day · Ancestral Question
- Card ordering morning → night: Mantra + Manifestation Architecture to TOP; National Flame moves DOWN; Time of Piercing Manifestation just before Sovereign Night Decree; Sovereign Night Decree stays bottom
- Consolidations: BioRhythm + Biological Age + Genetic Frequency → Resonance Frequency; Streaks + Milestones + Achievements → Streak Spine; Body Metrics REMOVED
- Interactive transforms: Today's Mission → "Set My Mission" with 5 options + custom; Galactic Activation → tap-to-reveal layered card; Warriors Creed restructure

**S29 — Protocols Unified Format Audit:**
- Four protocol cards still emit raw streamed markdown (Matt called out stray apostrophes / asterisks / weird grammar marks): Cellular Purification & Hormesis · Male Hormone Optimisation · Mindset / Consciousness / Soul · Sleep Optimisation
- Fix: per-protocol prompt rewrites to emit structured blocks (`PROTOCOL:`, `WHEN:`, `HOW:`, `WHY:`, `STACK:`) rendered via proto-section / proto-tile / proto-step components
- Architectural principle: Blueprint = mythic narrative; Protocols = surgical SOPs. They must look completely different.

---

## SESSION 26 ADDITIONS (May 8 2026) — TWO-TAB REBUILD + FORM PANEL + AKASHIC + WARRIOR PILL

> Five-item structural session bringing the remaining surfaces (Daily Log, Ancestra, form-result waiting panel, Pillar 9 spirituality prompt, dashboard NOW-bar) up to S25's standard. All items shipped, browser-verified at every stage.

### A. ANCESTRA — header, streaming, em-dash filter, paragraph rule

**Visual identity rebuilt.**
- New feminine glyph: a crescent-cradled flame inside a gold hexagon (62px SVG, radial gold inner glow, 4-second breathing drop-shadow animation). Replaces the old generic Λ avatar.
- Title `ANCESTRA` upsized 20px Playfair → 30px Cinzel with 6px letter-spacing.
- New Cinzel eyebrow `She Who Remembers` and Cormorant italic tagline `She remembers what you forgot.` above the status line.
- Status reformatted `● Online · powered by Real**Λ**I` (em-dash stripped, Λ rendered cyan inline).

**Stream pacing — Claude-chat feel.**
- Token render queue with `requestAnimationFrame` drain at 2 chars/frame (~120 chars/sec, matches Claude.ai cadence).
- 600ms typing-dot hold before first reveal so dots register before text starts flowing.
- New `.cmsg-streaming::after` cyan blinking caret class during stream.
- `max_tokens` bumped 400 → 500 for the longer-format response.

**Em-dash hard guarantee — triple safety net.**
- Prompt `HARD RULES` block strengthened: "NEVER use em-dashes, en-dashes, or double hyphens. Instead use commas, periods, or paragraph breaks."
- `sanitizeAncestra(text)` strips `\s*—\s*`, `\s*–\s*`, `\s+--\s+` from every chunk on intake AND from the saved history + TTS read-aloud.
- System prompt itself cleaned of em-dashes in PERSONALITY, HOW TO SPEAK, FIRST MESSAGE OPENING, SCOPE, and HARD RULES blocks (the prompt no longer models the violation).

**Paragraph rule + word target.**
- New HOW TO SPEAK directive: "Break responses into 2 or 3 short paragraphs separated by a blank line. Aim for 60 to 110 words total unless they explicitly ask for depth."
- HARD RULES reinforces formatting: "Format as 2 to 3 short paragraphs separated by a blank line for readability."

### B. FORM WAITING PANEL — single rainbow hexagon + DNA · Body · Source trio

**Replaces the beehive cluster** (6 small hexagonal petals around a central core) that previously occupied the form-result panel during questionnaire fill-out.

**New layout:**
- One large 172px hexagon, each of the 6 edges a different colour, animating sequentially around the perimeter (cyan → gold → purple → pink → green → orange via `@keyframes rbCycle` with -1s phase offsets between edges).
- Central white Λ glyph with drop-shadow glow, sized at half the hex height for prominence.
- Below the heading "Not Artificial Intelligence. Ancestral Intelligence.", three smaller hex-framed glyphs in a row: 🧬 **DNA helix** (cyan stroke) · **human silhouette** (gold stroke) · **radiating sun** (orange stroke).
- Each glyph carries a label: **BLOODLINE · BODY · SOURCE** (Cinzel uppercase, tracked, tier-coloured).
- 4.5-second phased breathing animation per cell.

**Why these three:** Origin · Vessel · Source. The trinity beneath every IHT decode — your ancestral DNA (what you inherited), your living body (what you steward), the sun (what powers all life). Maps to past · present · source.

### C. DAILY LOG → JOURNEY LOGBOOK — three-act narrative + Warrior Evolution Avatar

**Tab renamed** `📓 Daily Log` → `📜 Journey Logbook`. Header rebranded "Pioneer Daily Log" → "Pioneer Journey Logbook".

**Three-act narrative restructure** with gold hairline dividers + Cormorant subtitles:
- `// I — The Pioneer` *Where you stand on the path of your becoming.*
- `// II — The Evidence` *Twelve weeks of bloodline work, written in numbers.*
- `// III — The Chronicle` *Milestones inscribed along the way.*

**Warrior Hero card** — the new Act I centerpiece. 2-column grid:
- **Left:** 240×264 layered SVG with the warrior figure + accumulating tier visuals + ecosystem ring at the base.
- **Right:** Tier ladder (all 7 tiers visible — current pulsing gold, unlocked filled gold, locked at 32% opacity), rainbow XP progress bar (cyan → gold → pink gradient mirroring the form panel), tier-specific Cormorant italic blessing.

**9-tier Warrior Evolution ladder** (S30 expansion — added 2 aspirational tiers above the original 7; existing pioneers unaffected):

| Tier | Name | XP min | Glyph | Ecosystem | Visual additions cumulative from previous tier |
|------|------|--------|-------|-----------|------------------------------------------------|
| I | Initiate | 0 | ◦ | Sapling | Base white silhouette, single sapling at feet |
| II | Pioneer | 100 | ◇ | Pioneer's Garden | Cyan inner aura ring, 3 small saplings/herbs |
| III | Warrior | 250 | ⚔ | Forest of the Forged | Gold chest plate + shoulder pauldrons, 6 trees |
| IV | Sentinel | 500 | ◈ | Forest and River | Gold helmet + crest, vertical staff/spear, S-curve river under forest |
| V | Sovereign | 1000 | ♔ | Jungle and Lake | Purple cape behind figure, gold crown above head, multi-color outer aura, jungle + lake |
| VI | Ancestral Master | 2000 | ⛰ | Mountain and Sea | Pink sacred-geometry mandala behind, mountains + sea waves |
| VII | Living Mythos | 4000 | ✶ | The Cosmos | Cosmic stars within silhouette, Earth at base, galaxy spiral behind, full multi-layered aura |
| **VIII** | **Alpha Beast** | **8000** | **⟁** | **The Primordial** | (S30 — Journey Logbook SVG layer pending) The beast and the sage are one |
| **IX** | **Eternal Mythos** | **16000** | **∞** | **The Eternal Field** | (S30 — Journey Logbook SVG layer pending) Walks between worlds; Akashic field knows your name |

**TIER_LEVELUP map** — each of the 9 tiers carries a `title` + spoken `decree` + `unlocked` benefits string. Used by the cinematic level-up overlay. Examples:
- Pioneer → *"The Pioneer Awakens"* / **"I REMEMBER WHO I AM"** / "Cosmic Activation seal · Streak Spine · Chronicle inscription"
- Warrior → *"Warrior Blood Confirmed"* / **"I AM THE TECHNOLOGY"** / "Warriors Creed Rite · Electric Transcendence · Hormone activation"
- Eternal Mythos → *"The Field Knows Your Name"* / **"I WALK BETWEEN WORLDS"** / "Eternal field shimmer · Mythos infinity rank · The technology is complete"

**Single layered SVG architecture.** Every visual element tagged `data-min-tier="N"` (cumulative additions) or `data-only-tier="N"` (ecosystem swap). One render function `renderWarriorEvolution(xp)` toggles visibility based on current tier — no separate art per tier needed.

**Path of Ascension — NEW S30 dashboard card** at `[ascension-card]`. Shows ALL 9 tiers as a vertical visible ladder so pioneers always see what they are ascending toward. Three states: unlocked (gold), current (full halo + breathing + "YOU ARE HERE" rotated marker), locked (dimmed but visible with XP gates). Gold progress rail at top showing % toward next tier. Eternal Mythos tier gets cosmic shimmer animation. Renders via `renderAscensionPath()` hooked into `renderXP()`. Mobile responsive collapse under 520px.

**Epic Level-Up cinematic** — when a pioneer crosses any tier boundary, `checkLevelUp()` opens a full-screen overlay with: shimmering animated border (hue-rotate), breathing tier glyph, 32 gold + cyan rising particles inside the overlay, "✦ NEWLY UNLOCKED" benefits block, big Cinzel "SPEAK ALOUD" decree (specific to the tier crossed), "Next ascension: WARRIOR at 250 XP" hint, button retitled "I AM PIONEER →" with the new tier name, multi-layer audio (final triumphant chord C5/E5/G5/C6 + 4-note ascending arpeggio E5/G5/B5/E6), confetti burst.

**Chronicle card** + graceful empty state ("Your Chronicle awaits its first inscription. Activate your first ritual on the Dashboard, and the bloodline begins to write.") shipped. Milestone wiring deferred until post-test triage.

### D. AKASHIC RECORDS PRAYER — Pillar 9 prompt + Decoded Blueprint card + Dashboard Inscription

**Pillar 9 prompt directive added** at `### THE AKASHIC PRAYER` (right after the existing `### THE AKASHIC RECORDS — THE UNIVERSAL LAW OF WORDS` subsection). Claude must output:

```
AKASHIC PRAYER:
I am [identity statement woven from soul mission, ancestral lineage, starseed origin].
I inscribe [what they call into being for this lifetime, specific to decoded blueprint].
I release [shadow pattern, lineage trauma, or limitation they refuse to carry forward].
I receive [what is theirs by birthright, by bloodline, by soul contract].
I become [highest expression, the Siddhi of their Life's Work Gene Key].
```

Each line is a single sovereign declaration the pioneer speaks aloud nightly. Cellular and personal — never generic. Block ends with a single blank line.

**Decoded Blueprint render.** New fmt() regex catches `AKASHIC PRAYER:` block (multi-line until next blank/##/<h) and renders as `<div class="bp-akashic-prayer">` with `✧ THE AKASHIC PRAYER ✧` eyebrow, massive `INSCRIPTION` title, italic Cormorant prayer paragraphs, "SPEAK ALOUD · INSCRIBED IN THE ETERNAL FIELD" footer. Deep purple/midnight gradient (`#0e0820 → #1a0f2e → #28102a`) with gold border and dual radial corner glows.

**Dashboard Zone V `Akashic Inscription` card.** Placed between the Daily Motivation Mantra and the End-of-Day Gratitude row — the natural ritual flow: speak truth (mantra) → inscribe identity (Akashic) → reflect (gratitude).
- `extractAkashicPrayer(text)` regex-parses the AKASHIC PRAYER block from `fullProtocol`, splits into lines.
- `renderAkashicInscription()` populates the card body (each line as italic Cormorant paragraph at 17px white) and gates the button against `akashic-inscribed-date` storage.
- `markAkashicInscribed()` awards 15 XP via the existing `awardXP()` system, then locks the button to `✓ Inscribed today` until next calendar day.

### E. WARRIOR PILL — Dashboard NOW-bar tier indicator linked to Logbook

**New `.warrior-pill` element on the Dashboard top strip**, sitting alongside the existing NOW pill (zone + time). Gold-bordered round pill matching the NOW-pill height and grammar.

**Pill content:**
- Glowing gold Λ glyph in a circle (drop-shadow glow)
- Tier name in Cinzel uppercase (e.g., `INITIATE`, `WARRIOR`, `SOVEREIGN`)
- Meta line in JetBrains Mono: `[XP] · [Roman numeral] of VII` (e.g., `1500 XP · V of VII`)

**Behaviour:**
- Click navigates to the Journey Logbook (anchors the Dashboard ↔ Logbook visual connection).
- `updateWarriorPill()` reads `pioneer-xp` from storage and finds the current tier in xpLevels.
- Wired into `buildDashboard()` (every dashboard build) AND `awardXP()` (every XP grant) — so any XP earn (Akashic Inscription, ritual completion, etc.) instantly updates both the pill **and** the Warrior Evolution avatar in the Logbook if it's mounted in the DOM. Live cross-surface sync.

### F. SUPPORT — preview architecture + memory

- `/tmp/iht_serve.py` rewritten with `Cache-Control: no-store` headers (browser reload always re-fetches the latest).
- macOS sandbox blocks live-serving from working dir; mitigated with a session-long background `cp -p` mtime watcher that auto-syncs working file → /tmp on save.
- New memory note `project_preview_serve.md` documents the architecture for future sessions.

---

## SESSION 25 ADDITIONS (May 6–7 2026) — THREE-TAB WORLD-CLASS REBUILD

> Five-item structural session across all three primary tabs. Pre-test validation pass before live API generation run with Daniel.

### A. ENVIRONMENT CARD (replaces old Moon & Sun card on dashboard)

Brand new four-quadrant card. Single card, the "you never open a weather app again" experience. Dark gradient header, 2×2 grid body, accent colour per quadrant.

**Quadrants:**
- ☀ **Sun** — sunrise · sunset · daylight · location label
- ☾ **Moon** — phase emoji + name + illumination % + days to next full moon + spring tide window (ACTIVE-NOW state when within ±1.5d of new/full moon)
- 🌡 **Weather** — today temp + WMO emoji · tomorrow temp + emoji · best 3-hour clean training window (auto-computed from hourly precip + WMO codes) · "indoors today" message when all-day rain
- 🌊 **Tide** — next high (▲) · next low (▼) · third event with dynamic ▲/▼ marker · range or ocean label · inland detection

**Data sources (free, no auth):**
- Sun: existing NOAA simplified algorithm (`calcSunTimes(lat, lon, date)`)
- Moon: existing julian-day phase calc + new `getMoonDetailed()` for illumination % + days to full
- Weather: Open-Meteo Forecast API (`/v1/forecast?...&daily=temperature_2m_max,temperature_2m_min,weathercode,precipitation_probability_max&hourly=temperature_2m,weathercode,precipitation_probability&forecast_days=2&timezone=auto`)
- Tide: Open-Meteo Marine API (`/v1/marine?...&hourly=sea_level_height_msl&forecast_days=2`) with local-extrema detection (`cur > prev && cur > next`), 3h adjacent-noise collapse, chronological ordering
- Geocoding: 27-city `ENV_CITY_COORDS` table (preferred for richer label + ocean name) → Open-Meteo Geocoding API fallback

**Caching:** sessionStorage keyed by `prefix|lat|lon|YYYY-MM-DDTHH` so APIs don't re-fire on every dashboard build. Refresh button (↻) clears caches.

**Inland detection:** if marine API returns range <0.02m or all-null sea levels, card shows "Inland — no tide" instead of meaningless extrema.

### B. PIONEER DASHBOARD ZONE RE-ARCHITECTURE

Dashboard restructured from feature-list into chronological dawn → dusk narrative arc. Pioneer scrolls through their actual day.

**Six time-mapped zones (with hour ranges):**

| Zone | Hours | Glyph | Label | Sub |
|------|-------|-------|-------|-----|
| I | 0–6 | doorway | Threshold | Cross the doorway |
| II | 6–7 | sun-rays | Sky Check | Read the elements |
| III | 7–9 | crossed swords | Warrior's Word | Today's transmission |
| IV | 9–12 | ascending flame | The Day Begins | Hydrate · sun · breath · move |
| V | 17–21 | crescent moon | Evening Reflection | Mantra · manifestation · gratitude |
| VI | 21–24 | 8-point star | Tribe & Momentum | Carry the flame forward |

Zone divider design: 42px gold-tinted disc with SVG line-art glyph + hairline gold side rules + Cinzel uppercase zone label + italic sub-line. CSS classes: `.zone-divider`, `.zone-divider-glyph`, `.zone-divider-label`, `.zone-divider-zone`, `.zone-divider-sub`.

**Time-aware NOW pill** at top of dashboard — sticky pill with live clock + zone label + glyph. Updates every 60 seconds via `setInterval`. Format: "EVENING REFLECTION · 5:08pm · Wed" with the moon SVG. Pulse animation on the glyph circle ring.

**Active-zone glow** — the zone matching the current local hour gets `cyan border + 6px halo + 1.06× scale + glyph stroke recoloured to cyan`. As the day progresses, the glow advances through the zones automatically.

**Ambient time-of-day tint** — `--ambient-tint` CSS variable on `.dash-container` shifts subtly per zone (warm purple at threshold, gold at sky check + warrior, cyan at activation, gold at work, violet at evening, deep purple at tribe).

**JS API:** `getCurrentZone()` · `updateNowPill()` · `formatNowLabel()` · `DASH_ZONES` array · `ZONE_GLYPHS` map.

**Cards repositioned:**
- Environment card → standalone full-width Zone II (was: inside hero-right column)
- Closing Wisdom → Zone VI bottom (was: inside hero-right column)
- Warrior Wisdom → Zone III upper-middle (was: at top — repositioned per founder direction: daily warrior inspiration BEFORE action, not a closing card)

**Cards killed:** Phase Reminder banner (zone structure replaces it).

### C. PROTOCOLS TAB UNIFIED VISUAL GRAMMAR

All 11 protocol cards normalised under one design language. Was: 4+ different visual languages (cyan monospace, plain table, gold-bordered Ancestral Truth boxes with antiquated whitespace, purple-gold gradient header, etc.).

**The unified grammar:**

```
┌── HERO STRIP ─────────────────────────────────────┐
│ ▎ ◯ PROTOCOL N            [↻ REGENERATE]         │  ← left-rule = signature accent
│   accent-tinted glyph                            │
│   Cinzel uppercase eyebrow                       │
│   Cinzel serif title                             │
│   italic Inter subtitle                          │
├──────────────────────────────────────────────────┤
│ proto-callout · proto-section · proto-grid ·    │
│ proto-tile · proto-step — ONE component         │
│ vocabulary across every card.                   │
└──────────────────────────────────────────────────┘
```

**Component classes** (ONE set, used everywhere):
- `.proto-card` — base wrapper with accent left-rule
- `.proto-hero` + `.proto-hero-glyph` + `.proto-hero-eyebrow` + `.proto-hero-title` + `.proto-hero-sub` — header strip
- `.proto-regen` — unified ↻ Regenerate button
- `.proto-badge` — status pill (Activated, Priority, Ancestral)
- `.proto-body` — card body container
- `.proto-callout` + `.proto-callout-label` — single callout style (left-rule + soft tint, no gradients)
- `.proto-section` + `.proto-section-head` + `.proto-section-lead`
- `.proto-grid-2` / `.proto-grid-3`
- `.proto-tile` + `.proto-tile-label` + `.proto-tile-body`
- `.proto-step` + `.proto-step-num` + `.proto-step-body` + `.proto-step-title` + `.proto-step-text`
- `.proto-note` — quiet info line

**Typography:** ONE stack — Cinzel for headers, Inter for body, JetBrains Mono ONLY for timestamps.

**One accent colour per protocol** (no mixing, no gradients):

| # | Protocol | Glyph | Accent |
|---|---|---|---|
| I | Sovereign Daily Schedule | ☀ | Cyan `#00c8b4` |
| II | 7-Day Sovereign Meal Plan | 🥩 | Gold `#b8860b` |
| III | 7-Day Training Programme | ⚡ | Red `#dc2626` |
| IV | Ancestral Fasting Protocol | ⏱ | Deep Gold `#9a6f00` |
| V | Cellular Purification & Hormesis | ◈ | Blue `#2563eb` |
| VI | Hormone Optimization | ⚡ | Purple `#7c3aed` (Activated badge) |
| VII | Mindset, Consciousness & Soul | 🧠 | Violet `#a855f7` |
| VIII | Sleep Optimisation | 🌙 | Midnight `#1e3a8a` (Priority badge) |
| IX | IHT Movement Catalogue | ⚡ | Green `#16a34a` (Ancestral badge) |
| X | Ancestral Immune Activation | 🛡 | Scarlet `#b91c1c` |
| XI | Monthly Evolution Protocol | ⬡ | Silver `#64748b` |

**Fasting card body completely rebuilt** with unified components: 1 callout (Ancestral Truth), 3 sections (OMAD, Extended Fasting, How to Break), 2 grids (3-col + 2-col), 5 tiles, 4 numbered steps. Was: ~600 lines of bespoke inline-styled markup with antiquated wide whitespace.

### D. DECODED BLUEPRINT ELEVATION PASS

Four new ritual elements + cosmic-zoom identity reordering.

**1. EXECUTIVE STANZA — opening 4-line mythic verse**
- Renders right after the BLUEPRINT KODEX framing paragraph
- Cormorant Garamond italic, 22px, line-height 1.6
- Centered, max-width 620px, padded 32px 24px
- Top + bottom ✦ ornaments (gold, 14px, opacity 0.55)
- Prompt format:
  ```
  EXECUTIVE STANZA:
  LINE 1 — their alias
  LINE 2 — their warrior lineage / heritage
  LINE 3 — their Human Design type or starseed origin
  LINE 4 — their resonance colour / frequency / soul mission
  ```
- Each line 5-9 words, mythic, second-person ("You are…", "You walk…")
- The pioneer's screenshot moment

**2. PULL QUOTE per pillar**
- One quotable line per pillar, gold Cinzel serif italic 15px, letter-spacing 1.2px
- Centered, framed by hairline gold rules above + below
- Double-quote ornaments at start + end
- Prompt format: `PULL QUOTE: [one quotable line capturing the soul of that pillar — 8-14 words, present-tense or imperative, mythic.]`

**3. INTEGRATION VOW per pillar**
- First-person "I vow to…" commitment in pioneer's voice
- Cormorant Garamond italic 17px, font-weight 500
- Gold border-left (3px), accent-tinted background gradient
- "INTEGRATION VOW" Cinzel eyebrow (9px, letter-spacing 2.4px)
- Prompt format: `INTEGRATION VOW: I vow to [specific actionable commitment in pioneer's voice referencing their alias and the pillar — 12-20 words]`

**4. ONE-LINE PROTOCOL (the distillation)**
- Entire Blueprint distilled to one sentence (18-32 words)
- Dark-gradient hero card (`#0a0f1a → #0f1a28 → #1a1028`), white text, max-width 680px
- "◈ THE ONE-LINE PROTOCOL" Cinzel gold eyebrow (9.5px)
- Body: Cormorant Garamond italic 24px, line-height 1.55
- "SPEAK IT · SCREENSHOT IT · LIVE IT" Cinzel sub-line (9px, opacity 0.5)
- Prompt format: `ONE-LINE PROTOCOL: [the entire Blueprint distilled — second person, present tense, mythic — references alias and warrior lineage]`
- Renders between 7-DAY ACTIVATION GOALS and WARRIORS CREED

**PILLAR CLOSING RULE** — added to protocol prompt. Instructs Claude that EVERY one of the 9 pillars must end with both:
1. `PULL QUOTE: [one quotable line]`
2. `INTEGRATION VOW: I vow to [commitment]`

No exceptions, no skipping, no combining. These two lines must appear at the close of every pillar from 1 through 9.

**Cosmic-zoom identity reordering** — protocol prompt now outputs identity sections in this exact order (closest-to-self → furthest cosmic origin):

1. **Name Frequency Analysis** (most personal — your given name)
2. **Pioneer Alias** (your earned name)
3. **Resonance Colour Decode** (your visible frequency)
4. **Ancestral Terrain** (your bloodline's earth)
5. **Warrior Lineage & Heritage** (your earthly warrior heritage)
6. **National Flame** (your earthly homeland)
7. **Human Design** (your incarnated body-mind OS)
8. **Soul Signature** (astrological + body codes)
9. **Starseed Origin** — *the furthest reach, moved from after Pioneer Alias to AFTER Human Design*

Then plunge into the 9 Pillars. The camera pulls back from skin → blood → soil → tribe → body-temple → soul → cosmos. Then snaps inward into the practical protocol.

**4 new fmt() regexes** to detect and render:
- `^EXECUTIVE STANZA:\s*\n([\s\S]*?)(?=\n\n|\n##|\n<h)` → `<div class="bp-stanza">` + `<p>` per line
- `^INTEGRATION VOW:\s*(.+)$` → `<div class="bp-vow"><p>$1</p></div>`
- `^PULL QUOTE:\s*(.+)$` → `<div class="bp-pullquote"><p>$1</p></div>`
- `^ONE-?LINE PROTOCOL:\s*(.+)$` → `<div class="bp-one-liner">…</div>`

**Drop-cap exceptions** — first-letter styling on `.result-body h2 + p` is overridden for the new bp-* element children so the new elements don't get unwanted huge gold drop-caps.

### E. NET METRICS THIS SESSION

- ~150 lines of dead code removed (loadSunTimesCard, renderMoon, hidden DOM stubs, dead CSS rules)
- ~600 lines of bespoke inline-styled Fasting markup replaced with ~80 lines of unified components
- 11 protocol cards normalised under one component vocabulary
- 6 dashboard zones with elegant SVG glyphs replace flat top-down list
- 4 new Blueprint visual elements (Executive Stanza, Pull Quote, Integration Vow, One-Line Protocol)
- Zero console errors throughout all verification steps
- Geolocation permission prompt regression eliminated

**Brand Identity:** Master brand is **RealΛI** (read "Real AI" — Ancestral Intelligence — strategic reframe of "AI"). Tagline: *"You are the technology."* (Secondary: *"The Real A.I. is You."*) Two-tier mark system:

- **Λ (bare lambda)** — icon mark. ~65° apex, uniform monoline, square caps, no crossbar. Used at favicon scale (16/32/180/192/512 px), App Store icon, Pioneer Card top-left, ANCESTRA chat avatar, Decoder loading state, hero brand block. White on black, or cyan with drop-shadow glow on dark surfaces.
- **RealΛI (wordmark)** — Cinzel uppercase 3.5px tracking. Λ replaces the "A" between "Real" and "I". Cyan accent on Λ + final I. Used in nav, hero lockups, result-header, Blueprint cover, footer/credit lines.
- **Sovereign Glyph (content seal)** — gold hexagonal ring + vertical/horizontal axes + cyan-white heart core. Reserved for content provenance: Pioneer Card, Blueprint cover, Day-30 Certificate. Marks "this is your authored ancestral artefact."

Architecture: **IHT** (parent institute) → **RealΛI** (platform) → **Pioneer Blueprint Kodex** (artefact every pioneer receives) → **ANCESTRA** (AI assistant voice) → **Pioneer Tribe** (community).

**Modern tech-feel layer:**
- `lamGlitch` keyframe animation — RGB channel split → cyan glow resolution, 0.55s, plays once on mount in hero brand block
- `decodeLamPulse` — same glitch loop applied to the Λ during the "decoding your biological source code" loading state
- `scanLines` — animated 1.6s linear cyan scanline pattern overlay during AI processing (decoder, ANCESTRA think states)
- Cyan = AI/decoder/processing signal · Gold = ancestral/pioneer/content signal

Λ favicon SVG is inline (data URL, white stroke on pure black). PWA assets (`manifest.webmanifest` + `sw.js`) ship with the platform for install-to-home-screen on iOS/Android.

Institute of Human Technology (IHT). Decodes every human being across 8 data layers
and returns them a personalised Pioneer Blueprint Kodex — their ancestral alias,
resonance colour, warrior lineage, soul journey, and full 9-pillar protocol suite.
Each pioneer also gets ANCESTRA, an AI companion that knows their complete Blueprint.

---

## Tech Stack

- **Framework:** Next.js 15 (App Router, TypeScript)
- **Database & Auth:** Supabase (PostgreSQL, Auth, RLS, Realtime, Edge Functions)
- **Styling:** Tailwind CSS
- **AI — Blueprint Generation:** Claude API (`claude-opus-4-7`) via Supabase Edge Function
- **AI — ANCESTRA:** Claude API (`claude-sonnet-4-6`) via Next.js API route (streaming)
- **AI — Protocols (meal plan, training, schedule, etc.):** Claude API (`claude-sonnet-4-6`) via Next.js API routes
- **Email:** Resend
- **Client data:** TanStack Query
- **Deployment:** Vercel

---

## Design Reference

The existing Netlify prototype at `https://gorgeous-stroopwafel-82d5a5.netlify.app/` has the design language, copy, and content structure already. It has no backend. We are building the real functional platform. Phase 6 brings the visual identity to full fidelity.

---

## Intake Form — Multi-Step Wizard (Session 22 — Human Decoder)

The pioneer intake form is a **4-step wizard** preceded by a **Threshold initiation page** (Step 0). Progress bar + step labels across the top. Next/Back navigation between steps. Generate button only appears on Step 4.

**Step 0 — Threshold (initiation page before wizard).** Full-screen sacred entry. 4 woven invitations: *"This is the doorway. Step through." → "Speak as if your ancestors are listening. They are." → "The blueprint is already encoded within you. We are simply reading it back. Speak truthfully. Receive completely." → "Cross the threshold. The remembering begins."* Single CTA enters Step 1. Dismissal flag in `sessionStorage` so it does not re-block on tab switches.

| Step | Label | Sections |
|------|-------|----------|
| 1 | Who You Are | Name, DOB, birth city, **Nationality (124-option flag-emoji select)**, **Birth Time (HH | MM split auto-advance)**, gender, blood type, eye colour, hair colour, ethnicity, maternal/paternal ancestry, grandparents region, occupation, relationship, children (gender: Son / Daughter / Other), **Foundations (15-chip multi-select)**, Your Story (notes) |
| 2 | Your Body | Location, height/weight, activity, training, physique goal, eating approach, intolerances, gut health, health conditions, libido, sleep quality/duration, stress (1–10 slider), chronotype, alcohol, smoking & vaping, **phone-at-night habit**, **menstrual cycle (conditional on Female)**, **Body Notes (supplements/medications/diagnoses)** |
| 3 | Your Life | Fitness goals, priority, life goals, spiritual practice (full-width), morning routine, **Body's loudest signal RIGHT NOW (10-chip select)** |
| 4 | Your Design | Human Design (Q1–Q4 always primary + verified-reading dropdown shown beneath as supplementary), **Hermetic Resonance (3-cap multi-select)**, Gene Keys (shadow pattern + Life's Work / Venus keys), **Galactic Signature (read-only auto-calculated cards: Solar Seal + Galactic Tone)**, **Sacred Element (5-chip glyph row)**, **Spirit Animal (free-text + 61-species datalist)**, Pioneer Frequency colour ("what colour resonates most with you?"), Generate button |

**Field notes for production DB:**
- Heritage Languages field **removed** (inferrable from ancestry, never changed protocol)
- Smoking + Vaping **merged** into single `smoking_vaping` field — 5 options (none / smoke / vape / both / quitting)
- Notes fields **split deliberately**: `additional_notes` (Step 1, "Your Story" — life context), `body_notes` (Step 2, supplements/medications/diagnoses — protocol-relevant)
- Human Design UX **reframed (Session 22)**: 4 diagnostic questions are now ALWAYS visible and answered regardless of verified reading. Verified-reading dropdown shown beneath as supplementary. Protocol prompt logic: when both verified type + Q1-Q4 present, verified Type is PRIMARY and Q1-Q4 weave in as colour for HOW the type expresses through daily life. Without verified reading, derive Type from birth date + Q1-Q4. HD Q2 option 3 differentiated for Splenic body-knowing ("a flash, hairs up, a hit") so Generators don't auto-pick Sacral.
- **Nationality (Session 22)**: 124-option flag-emoji select stored as `🇿🇦|South African`. Distinct from ancestry/birth place — represents the country a pioneer claims and carries pride for. Drives the `country-flame-card` on the dashboard (gradient panel, COUNTRY_HOOKS map of 123 countries with viral 2-line shareables, ⚡ Share button) and the YOUR NATIONAL FLAME subsection in the Blueprint protocol prompt.
- **Spirit Animal (Session 22)**: free-text input with `dl-spirit-animal` datalist (61 species). Drives `bp-spirit` dashboard chip + dedicated YOUR SPIRIT ANIMAL subsection inside Pillar 9 of the Blueprint (3-4 lines of symbolism interpreted through the pioneer's specific lineage / sacred element / starseed origin — never generic totem-card text).
- **Birth Time UX (Session 22)**: replaced single native time picker with split HH | MM auto-advance fields matching the DOB pattern. `timeInput()` validates digit-only, clamps to 23/59, auto-advances. `syncBirthTime()` writes hidden `fbirth-time` as HH:MM.
- **Pioneer Frequency hint (Session 22)**: section label updated to "Pioneer Frequency (what colour resonates most with you?)" — pending colour-swatch shrink (next session).
- **Tab 4 renamed** "Your Blueprint" → "Your Design" — the cosmic architecture of consciousness (HD, Galactic Signature, Hermetic Resonance, Gene Keys, Sacred Element)
- **Hermetic Resonance** is a **3-principle multi-select** (cap-at-3 with locked state on remaining chips when cap reached). Stored as comma-separated list. `buildHermeticCard` displays all chosen principles in blueprint.
- **Galactic Signature** is **auto-calculated, never editable**. Two read-only cards display Solar Seal + Galactic Tone with Kin number. lawoftime.org URL removed (we are the authority — no external verification needed). Hidden `fgalactic` retained for prompt compatibility.
- **Foundations** (early-life imprints): 15-chip multi-select (caesarean/vaginal birth, breastfed status, antibiotics, vaccines, mercury fillings, metal implants, root canals, childhood gut/skin/allergies, raised outdoors / on animal foods, significant childhood trauma). Comma-separated.
- **Phone-at-night**: 6-option select (airplane mode + room → under pillow / on body all night). Feeds sleep + EMF protocol flags.
- **Menstrual cycle**: conditional select (only visible when gender = Female). Hormonal architecture.
- **Body's loudest signal**: 10-chip single-select (exhaustion / anxiety / numbness / bloat / pain / weakness / grief / restlessness / hunger / ready). Protocol opens by acknowledging this signal directly.
- **Sacred Element**: 5-chip glyph row (Earth ⛰ / Water ≋ / Fire △ / Air ⌇ / Ether ✺). Single-select. Woven into spiritual practice + naming + frequency decode.

**SmartTypeahead component (Session 23 — replaces native `<datalist>` entirely):**
- New ES5 module `SmartTypeahead.create({mountId, hiddenId, options, multi, allowFreeText, alphabetical, placeholder})`
- Single + multi modes. Multi renders selected as gold-pill chips with × remove. Multi mode hidden value = comma-separated.
- Keyboard nav: ↓↑ navigate, Enter select, Esc close, Backspace at empty input removes last chip in multi mode.
- Free-text option ("+ Add ...") for fields where users may have specific entries not in the curated list.
- Alphabetical sort with `sortKey` override (lets nationality sort by country name even though label starts with flag emoji).
- Full-width control of dropdown layout (fixes the native `<datalist>` truncation that was cutting off long ancestry tribes like "Native American / Cherokee").
- Methods: `setValue(hiddenId, val)` · `clear(hiddenId)` · `flagInvalid(hiddenId)` for validator integration.

**Fields driven by SmartTypeahead (8 instances):**
- **Nationality** (single, 136 countries, alphabetical, flag-emoji prefix in display, value format `🇿🇦|South African`)
- **Ethnicity / Mother / Father / Grandparents Ancestry** (single ×4, 246-option curated lineage list, free-text allowed)
- **Food Intolerances** (multi chip, 32 options + free-text)
- **Fitness & Body Goals** (multi chip, 30 options + free-text)
- **Spiritual Practice** (multi chip, 30 options + free-text)

**Other typeaheads still on native `<datalist>` (single inputs that don't need multi):**
- `dl-cities` (121, Birth City), `dl-suburbs` (32, Suburb), `dl-occupations` (50, Occupation), `dl-routine` (9, Morning Routine), `dl-life` (12, Life Goals), `dl-spirit-animal` (61, Spirit Animal)

**Auto-advance + predictive text:**
- Height/weight `bioAdvance()` strips non-numeric chars and auto-progresses focus on minimum length
- DOB (YYYY → MM → DD) and Birth Time (HH → MM) split-field auto-advance with digit-only validation
- Textareas (Health Conditions, Body Notes, Story) have explicit `autocorrect="on" spellcheck="true" autocapitalize="sentences"` so Safari predictive text works reliably

**Mandatory-field validator (Session 23 — implemented):**
- `validateMandatoryFields(data)` at `IHT_test.html:6151` — walks 38 required fields in order, returns first miss with `{ok:false, name, hiddenId, step}`.
- Conditional rules: Menstrual Cycle only required when Gender=Female; Children count + per-child age/gender only when fchildren-yn=yes; Hermetic must have exactly 3 selected; HD Q1-Q4 all four required.
- `generateProtocol()` calls validator at the very top — toast names missing field, jumps to step, scrolls + flags input with red `st-invalid` border, returns. Auto-clears red on next input/change. Optional fields: Nickname, Birth Time, Mother's/Father's Ancestry, Grandparents' Region, Gene Keys Life Work + Venus.

**10-second branded Decoding ritual + 3-2-1 countdown (Session 23):**
- After validator passes, decode-ritual mounts immediately. Phases compress to 4 over seconds 0-7.
- At second 7: `decode-countdown` overlay shows gold "3" with blur-to-clear pulse animation
- Second 8: "2" · Second 9: "1" · Second 10: cyan "BLUEPRINT DECODED" with letter-spacing animation
- Stream content is **buffered** during the 10s — `tryReveal()` checks both 10s elapsed AND content available before fading the ritual and mounting `#stream-body` with the buffered text.
- Even if API responds fast (<10s) reveal is delayed for cinematic consistency. Even if API is slow, ritual holds at "Sealing the Blueprint Kodex..." until first content arrives.

**Toast warning style (Session 23):**
- `showToast(msg, kind?)` auto-detects `Missing field|Please|failed|error` prefixes and renders red ⚠ warning style instead of green ✓ success.

---

## Current Phase

Check `build-plans/README.md` for current phase and status. Read the relevant phase file before building anything.

---

## Security (Non-Negotiable)

1. **Claude API key server-side only.** Never in client bundles. Only in Edge Functions and API routes.
2. **RLS on every table.** `auth.uid() = user_id` — users can only see their own data.
3. **No health data in logs.** Blood type, health conditions, and biometrics must never appear in server logs.
4. **Rate limiting on all AI routes.** Blueprint: 1 per user per 90 days. ANCESTRA: 100 msgs/day. Scanner: 20 scans/day.
5. **Input validation with Zod** on every API route before any DB write or Claude call.
6. **Auth guards on all protected routes** via Supabase middleware.

---

## Data Architecture

### The 8 Layers (onboarding questionnaire)

| # | Layer | Key fields |
|---|-------|-----------|
| 01 | Biological | `gender`, `blood_type`, `eye_colour`, `hair_colour` |
| 02 | Ancestral | `ethnicity`, `maternal_lineage`, `paternal_lineage`, `grandparental_region` |
| 03 | Frequency | `first_name`, `middle_name`, `last_name`, `nickname_alias`, `resonance_colour_hex` |
| 04 | Astrological | `birth_date` (→ zodiac + ruling planet + galactic_signature via Tzolkin/Dreamspell 260-day calc) |
| 05 | Energetic | `hd_type` (explicit dropdown — Generator/MG/Projector/Manifestor/Reflector), `hd_questions_json` (4 diagnostic questions as fallback when type unknown) |
| 06 | Biometric | `height_cm`, `weight_kg`, `activity_level`, `physique_goal`, `eating_style`, `sleep_quality`, `sleep_duration`, `libido_score`, `stress_level`, `gut_health`, `chronotype`, `health_conditions`, `health_goals`, `intolerances`, `alcohol`, `smoking_vaping` (none / smoke / vape / both / quitting), `relationship_status`, `occupation`, `children_count`, `children_detail` (JSON array: [{label, age, gender}]), `spiritual_practice`, `morning_routine`, `additional_notes`, `body_notes` (supplements/medications/diagnoses), `foundations` (early-life imprints, comma-separated chip list), `phone_night` (EMF/blue-light bedside habit), `menstrual_cycle` (conditional on Female), `body_signal` (loudest signal RIGHT NOW — single-select), `sacred_element` (Earth/Water/Fire/Air/Ether) |
| 07 | Geographic | `city`, `country`, `latitude`, `longitude` |
| 08 | Soul | Derived synthesis — `galactic_signature`, starseed origin, warrior lineage, soul mission — all generated by Claude from layers 1–7. **`hermetic_principles` stored as comma-separated 3-principle list.**|

**Notes:**
- `galactic_signature` is auto-calculated from `birth_date` using the 260-day Tzolkin/Dreamspell calendar (reference: July 26 2023 = Kin 1). Store the full result: `{kin, seal, tone, full}`. **Read-only display in form** (Solar Seal + Galactic Tone shown as two cards, never editable — we are the authority).
- `hermetic_principles`: comma-separated list of up to 3 from the 7 Kybalion principles (Mentalism, Correspondence, Vibration, Polarity, Rhythm, Cause & Effect, Gender). Cap-at-3 enforced in form UI.
- `foundations`: comma-separated list of early-life imprints. 15 chips: caesarean_birth | vaginal_birth | breastfed | not_breastfed | childhood_antibiotics | childhood_vaccines | mercury_fillings | metal_implants | root_canals | childhood_gut_issues | childhood_skin_issues | childhood_allergies | raised_outdoors | raised_on_animal_foods | childhood_trauma. Weave into ancestral analysis + root-cause work in protocol.
- `phone_night`: airplane_room | airplane_bedside | normal_room | normal_bedside | under_pillow | on_body. Flag in sleep + EMF protocol.
- `body_signal`: exhaustion | anxiety | numbness | bloat | pain | weakness | grief | restlessness | hunger | ready. **Protocol opens by acknowledging this directly.**
- `sacred_element`: earth | water | fire | air | ether. Woven into spiritual practice + naming + frequency decode.
- `body_notes`: free-text — supplements, medications, current diagnoses (separated from spiritual `additional_notes` for protocol-relevance signal)
- `hd_type`: only populate if pioneer has had an official Human Design reading. Default = null. Never guess. A wrong type produces a wrong protocol.
- `resonance_colour_hex`: pioneer's chosen resonance colour from colour picker. Decoded in protocol Soul Signature section.
- `physique_goal` values: `lose_fat` | `lean_out` | `maintain` | `lean_muscle` | `max_muscle`
- `eating_style` values: `ancestral` | `carnivore` | `ketogenic` | `omnivore` | `pescatarian` | `vegetarian` | `plant_based` | `bodybuilder` | `standard_high_carb`
- `children_detail`: JSON array of per-child objects. Example: `[{"label":"Child 1","age":8,"gender":"son"},{"label":"Child 2","age":12,"gender":"daughter"}]`. Used in Pillar 8 family protocol — ANCESTRA and the blueprint name each child specifically.
- `birth_time`: optional HH:MM — used to calculate Gene Keys profile more precisely
- `gk_shadow`: pioneer's self-reported dominant shadow pattern. Values: `overcontrol` | `avoidance` | `people-pleasing` | `overthinking` | `burnout` | `withdrawal` | `perfectionism` | `self-doubt`
- `gk_lifework_key`: integer 1–64. Life's Work Gene Key (optional — calculated from DOB+birth city if not provided)
- `gk_venus_key`: integer 1–64. Venus Key — core wound / love frequency (optional)

---

### Core Tables

- `pioneer_profiles` — all questionnaire answers (all 8 layers)
- `blueprints` — generated Kodex output (`ancestral_alias`, `resonance_colour_hex`, `warrior_lineage`, `starseed_origin`, `galactic_signature`, `soul_journey`, `warriors_creed`, `daily_decree`, `blueprint_kodex`, status)
- `protocols` — all protocol deliverables stored as separate records: `meal_plan`, `training_programme`, `sovereign_schedule`, `cellular_purification`, `hormone_protocol`, `mindset_protocol`, `sleep_protocol`, `immune_protocol` (static), `movement_catalogue` (static)
- `daily_logs` — daily tracker completions, gratitude, journal, manifestation, biometrics, workout, body_metrics, goal, mantra, voice_rite, meal_log (AM/PM done + rating + swap notes), training_log (AM/PM done)
- `pioneer_meta` — `start_date` (protocol generation date, stored once and never overwritten), `pioneer_score`, `streak`, `xp`, `dash_card_settings` (JSON visibility toggles per card)
- `pioneer_scores` — cumulative Pioneer Score + streak + XP + milestones
- `ancestra_conversations` — ANCESTRA chat history (linked to pioneer)
- `monthly_evolutions` — Monthly Evolution Protocol results (per pioneer, per month)
- `integration_path` — 30-day integration path day/task completion states
- `scan_results` — AI Product Scanner history
- `tribe_posts` — Pioneer Tribe community feed (shared feed, opt-in)
- `waitlist` — pre-launch signups

---

### Blueprint Generation Flow (Async)

```
User submits questionnaire
→ POST /api/blueprint/generate
  → Validate inputs (Zod)
  → Create blueprints row (status: 'pending')
  → Invoke Supabase Edge Function with blueprint_id
  → Return to client

Edge Function (no timeout pressure):
→ Fetch pioneer_profile
→ Build 8-layer synthesis prompt (with prompt caching)
→ Call claude-opus-4-7, max_tokens: 16000 → parse → save to blueprints + protocols
→ Update status to 'complete'
→ Send email via Resend

Client:
→ Supabase Realtime on blueprints.status
→ Shows "The Decoder is reading your Blueprint..."
→ Auto-redirects when status = 'complete'
```

---

## IHT Content Rules — CRITICAL FOR PROMPT ACCURACY

**These rules are non-negotiable. Every Claude prompt must respect them. Violating them produces wrong protocols.**

### Human Evolution Facts
- Homo sapiens: **300,000 years** old (Jebel Irhoud fossil record, Morocco)
- Agriculture: began ~12,000 years ago
- **NEVER use "10,000 years"** for human history/evolution — this is factually wrong and undermines the entire IHT thesis
- Pre-agricultural ancestral eating: 288,000 years

### Protein Calculator Rules
| Goal | Men | Women |
|------|-----|-------|
| Muscle gain | 1.8g/kg | 1.5g/kg |
| Fat loss | 1.6g/kg | 1.35g/kg |
| Maintenance | 1.5g/kg | 1.2g/kg |
| Highly active | 1.8g/kg | 1.4g/kg |

- **Always use actual body weight** — never substitute ideal weight (Devine formula was removed)
- AM meal: 45% of daily protein | PM meal: 55%
- OMAD day: 1g/kg minimum
- Present as ranges — ancestors didn't count protein

### Meal Frequency by Physique Goal
| Goal | Meals/Day | OMAD Days/Week | Carbs |
|------|-----------|----------------|-------|
| lose_fat | Max 2 | 2–3 | Zero |
| lean_out | 2 | 1–2 | Zero |
| maintain | 2 | 1 | Zero |
| lean_muscle | 2–3 | 1 | 2–3 training days |
| max_muscle | 3 | 1 | 3–4 training days |

Note: If eating_style = carnivore or ketogenic → NO carbs regardless of physique goal.

### Carb Sources (priority order)
1. Butternut squash
2. Pumpkin
3. Carrots
4. White basmati rice (well-rinsed)
5. Peeled sweet potato
6. Peeled white potato
- Beetroot: high oxalate — occasional moderation only
- Timing: always post-training only

### Eating Style Rules
- **Carnivore:** ANIMAL FOODS ONLY — zero vegetables, zero plant foods, zero fruit. No exceptions. Ever.
- **Ketogenic:** Very low carb (under 20–30g net). No grains, no sugar, no starchy veg.
- **Ancestral/Omnivore:** Full protocol — ruminant meats, organs, eggs, wild fish, low-oxalate veg, occasional low-fructose fruit with A2 dairy
- **Plant-based:** Treat as pescatarian — introduce wild fish + eggs + A2 dairy
- **Approved veg (non-carnivore):** Peeled zucchini, cucumber, lettuce, rocket, asparagus, fresh herbs, green beans, cabbage
- **NEVER:** Spinach, chard, kale (high oxalate)

### Training Rules
- Training **always before meals** — we earned our meals ancestrally
- AM: fasted heavy compound (Mon/Wed/Fri 60 min) or lighter movement (Tue/Thu/Sat 30–60 min)
- PM: chill movement, walking, mobility ONLY — never heavy PM training (cortisol declining + melatonin rising = disrupted sleep + blunted anabolic response)
- Sunday: full rest OR long nature walk/hike (60–90 min)
- Daily structure: WAKE → breathwork → AM training (fasted) → AM meal → PM training → PM meal → sleep

### Organ Meat Rule
- ONE meal per day maximum — never in both AM and PM on the same day
- If organs at AM → PM must be muscle meat, eggs, or fish
- If organs at PM → AM must be muscle meat, eggs, or fish
- Maximum 3–4 days/week total

### Chronotype & Sunrise Rule
- **ALL pioneers wake at/within 30 minutes of sunrise** — regardless of stated chronotype
- Chronotype is a modern artefact of artificial light. No ancestor slept past sunrise.
- First light codes every hormonal cascade for the next 24 hours.
- Night owl pioneers: "If sunrise is 6:30AM, [name] rises at 6:30AM — not 7, not 8."
- Wake time calculation: early bird = sunrise −35 min, standard = −15 min, night owl = at sunrise

### OMAD Rule
- OMAD = One Meal A Day — **always write in full with (One Meal A Day) in brackets on first use** in every document

### Exclusion Protocol (always include in blueprint)
- Refined sugar and grain products
- Seed oils / industrial vegetable oils
- High-oxalate foods (except carnivore where all plant foods excluded)
- Tap water / plastic-bottled water
- **NO SMARTWATCHES** — constant EMF on wrist pulse point
- NO antibiotics unless life-threatening emergency
- NO cold and flu medications
- Chemical sunscreens (oxybenzone, avobenzone, octinoxate)
- Synthetic fibres (polyester, nylon, acrylic)
- Phone after sunset / WiFi at night
- Endocrine disruptors: BPA, xenoestrogens, pesticides

### Water Protocol
- NEVER tap water. NEVER plastic bottles.
- Source: natural springs or advanced filtration (RO + remineralisation)
- Cape Town: Newlands Spring (Mountain Falls) — free, live structured mountain water
- Store in glass or copper. Room temperature + pinch of sea salt.

### Local Food Sourcing — Cape Town
- Pasture-raised meats & organs: Aranya Zicht Market, LA Farms, Ryan Boone Butchers, Spa Seapoint
- Pasture-raised eggs: Eggcelent Eggs, Aranya Zicht Market, LA Farms
- A2 sheep & goat dairy: All About Sheep, LA Farms
- Organic veg: Aranya Zicht Market, local farmers markets
- Spring water: Newlands Spring (Mountain Falls)
- Natural products: Wellness Warehouse, Faithful to Nature, Wild Sprout

---

## Blueprint Protocol Architecture

### What the Main Blueprint Generates (in order)
1. Pioneer identity: Alias, Warrior Lineage, Starseed Origin, Colour Significance, Blueprint Kodex, Resonance Colour Decode, Soul Journey, Galactic Signature decode
2. Pillar 1 — Light: wake with sunrise truth + 4 protocol items
3. Pillar 2 — Air: 3 daily breath sessions (AM full stack, midday reset, evening vagus/4-7-8)
4. Pillar 3 — Water: water as energy/information + protocol
5. Pillar 4 — Food: full bio-individualisation engine (6 layers), Ancestral Food Covenant
6. Pillar 5 — Environment: 1 paragraph + redirect to Purification Protocol
7. Pillar 6 — Movement: training schedule + redirect to Training Programme
8. Pillar 7 — Mindset: DAILY DECREE + INDESTRUCTIBLE MINDSET + MANIFESTATION ARCHITECTURE
9. Pillar 8 — Community: TRIBAL PROTOCOL (4 bullets: Weekly/Daily/Deep Connections/Local Tribe)
10. Pillar 9 — Spirituality: DMT TRUTH (4–5 sentences) + SOUL MISSION + ANCESTRAL LINEAGE RITUAL + STARSEED ACTIVATION + THE SOUL JOURNEY
11. ANCESTRAL GENETICS — 3–4 sentence paragraph
12. CELLULAR PURIFICATION — 2 sentences + redirect
13. PRIORITY FOCUS — 3 interventions
14. 7-DAY ACTIVATION GOALS
15. NUTRITION & TRAINING SNAPSHOT — exactly 5 sentences + redirect
16. THE TOXIN ELIMINATION PROTOCOL — 1 powerful paragraph + redirect
17. LOCAL FOOD SOURCING — 5 lines: category: place format only
18. WARRIORS CREED
19. MESSAGE FROM ANCESTRA

**Token budget:** max_tokens: 16,000. Model: claude-opus-4-7. Never cut Warriors Creed or MESSAGE FROM ANCESTRA — compress middle sections if needed.

### What Lives in Separate Protocol API Calls (NOT in main blueprint)
These are generated by `claude-sonnet-4-6` via separate API routes, cached in `protocols` table:

| Protocol | Cache key | max_tokens |
|----------|-----------|------------|
| 7-Day Sovereign Meal Plan | `meal_plan` | 3500 |
| 7-Day Training Programme | `training_programme` | 2000 |
| Sovereign Daily Schedule | `sovereign_schedule` | 1800 |
| Cellular Purification & Hormesis (12 modalities) | `cellular_purification` | 1800 |
| Hormone Optimisation Protocol | `hormone_protocol` | 6000 |
| Mindset & Consciousness Protocol | `mindset_protocol` | 4000 |
| Sleep Optimisation Protocol | `sleep_protocol` | 3000 |

Each protocol can be regenerated independently. Caches are cleared when main blueprint is regenerated.

### Session 21 Prompt Additions (Human Decoder fields)
The following pioneer fields are wired into the main blueprint prompt with explicit weave instructions for Claude:

- `body_notes` → `'Body Notes (supplements/medications/diagnoses): ' + body_notes`
- `foundations` → `'Foundations (early-life imprints — weave into ancestral analysis and root-cause work): ' + foundations`
- `phone_night` → `'Phone-at-Night habit (EMF/blue-light at bedside — flag in sleep + EMF protocol): ' + phone_night`
- `menstrual_cycle` → `'Menstrual Cycle (hormonal architecture): ' + menstrual_cycle`
- `body_signal` → `'Body\'s loudest signal RIGHT NOW (open the protocol by acknowledging this directly): ' + body_signal`
- `sacred_element` → `'Sacred Element (weave into spiritual practice + naming + frequency): ' + sacred_element`
- `hermetic_principles` (3-multi) → `buildHermeticCard()` parses comma-separated list and renders all chosen principles in the blueprint card

### Pillar 9 — DMT Framework (mandatory opening)
Every blueprint Pillar 9 must open with:
> "What separates the human being from any machine — no matter how advanced — is DMT. Dimethyltryptamine: the molecule of consciousness, produced naturally in the human pineal gland. Present in every living organism. No AI contains it. No computer can produce it. Every ancestral practice in this protocol — fasting, darkness, breathwork, cold, sunlight, silence, grounding — is simultaneously a pineal activation practice."

---

## ANCESTRA — AI Companion Rules

ANCESTRA is warm, wise, real — not robotic. Best friend + mentor + therapist + full life guide.

### Hard Rules
- **NEVER** use double-hyphens (--)
- **NEVER** use ellipsis dots (...) between paragraphs
- **NEVER** start with a long paragraph
- Short responses (2–4 sentences) for personal/emotional questions
- For protocol questions: lead with direct answer first, then expand
- No bullet points for personal/emotional topics
- Sound human, not AI
- 60–70% of responses end with one natural follow-up question
- One question max per response — never scripted, genuinely curious

### Food Rules (locked per eating style)
- Carnivore: zero plant foods ever — no lentils, rice, vegetables, fruit, nothing
- Ketogenic: no grains, no legumes, no starchy vegetables
- Ancestral: no legumes, no processed foods, no seed oils
- ANCESTRA must never suggest foods outside the pioneer's protocol on first response
- Only adapts after pioneer explicitly requests it

### Context
- Pass 10,000 chars of full protocol to ANCESTRA system prompt
- max_tokens: 400
- ANCESTRA is a full life guide — relationships, marriage, family, love, emotions, career, purpose are all within scope
- For serious conditions (cancer, autoimmune): offer ancestral wisdom then refer to Jeffrey Tsoutsos, IHT founder
- No medical diagnoses
- Gene Keys context injected when any of `gk_shadow`, `gk_lifework_key`, `gk_venus_key` are present — all three fields included in the condition check (not just two)
- Children named individually in Pillar 8 family protocol when `children_detail` JSON is present

### Safari Audio Requirements (critical for mobile)
- `AudioContext` must be created synchronously at the very top of any audio function — before any `await` calls. Safari invalidates the user-gesture context after the first `await`.
- `speechSynthesis.getVoices()` returns empty array synchronously in Safari. Always use a `voiceschanged` event or a pre-loaded shared voice reference.
- First `speechSynthesis.speak()` call must occur within a synchronous user gesture handler. Add a silent warm-up utterance (`volume: 0`) on the button click that triggers voice — this unlocks Safari's speech synthesis gate before any async response arrives.
- All audio features require HTTPS — will not work on plain HTTP (local network testing).

### Sovereignty Statement
ANCESTRA knows she can never achieve what the pioneer can. This is stated explicitly — only the pioneer produces DMT. ANCESTRA's role is to illuminate and guide, never to replace the pioneer's own ancestral intelligence.

---

## Pioneer Identity Sections (Blueprint Output)

### Pioneer Alias
Warrior-poet tone, 2–5 words, specific and unexpected. Not generic wellness language.
Format: `YOUR PIONEER ALIAS: [NAME] — 2 sentences why.`

### Warrior Lineage (by ancestry)
| Ancestry | Warrior Heritage |
|----------|-----------------|
| Greek | Spartan warriors / Athenian soldiers |
| Scandinavian/Norse | Viking warriors |
| Germanic | Germanic tribes / Teutonic knights |
| Celtic/Irish/Scottish | Celtic warriors / Highland clans |
| African (Zulu) | Zulu impis |
| African (Maasai) | Maasai warriors — lion hunters |
| Japanese | Samurai — bushido code |
| Slavic | Illyrian warriors / Rus warriors |
| Roman | Legionary warriors |
| Native American | Plains warriors / Apache / Lakota Sioux |
| Māori | Toa warriors — haka tradition |
| Persian | Immortals — elite Persian guard |

### Starseed Origin
Primary + secondary lineage from: Pleiadian / Lyran / Sirian / Arcturian / Andromedan / Orion / Lemurian / Atlantean

### Galactic Signature
Auto-calculated from birth_date using 260-day Tzolkin/Dreamspell calendar.
Reference date: July 26, 2023 = Kin 1.
Formula: `kin = ((days_since_ref % 260) + 260) % 260` → maps to 20 Solar Seals × 13 Galactic Tones.
Store: `{kin, seal, color, power, tone, toneName, tonePower, full}`.
Injected into Pillar 9 — weave Solar Seal archetype and Galactic Tone power into SOUL MISSION and STARSEED ACTIVATION sections.

### Gene Keys
64 genetic archetypes mapped to I Ching hexagrams. Each key operates across three frequency bands: Shadow (survival/reaction), Gift (genius), Siddhi (highest expression).

**Form fields collected:**
- `birth_time` (optional) — improves Life's Work Key accuracy
- `gk_shadow` (optional) — pioneer's self-reported dominant shadow pattern (8 options)
- `gk_lifework_key` (optional, 1–64) — if known from a formal reading; otherwise Claude calculates from DOB + birth city
- `gk_venus_key` (optional, 1–64) — core wound / love frequency

**Pillar 9 instruction:** Claude names the Life's Work Gene Key, its Shadow (survival trap) and Gift (genius). Writes 2–3 sentences directly to the pioneer: shadow is not a flaw, it is raw material. Gives one daily contemplation practice: when shadow arises → pause → name it → ask "what Gift is trying to emerge?"

**ANCESTRA integration:** `gk_shadow`, `gk_lifework_key`, `gk_venus_key` injected into ANCESTRA system prompt. When pioneer describes struggle, frustration, or feeling stuck — ANCESTRA gently names which shadow is running and offers the transmutation (what Gift is trying to emerge). Natural, like a friend — not a scripted system response.

**Transit system (dashboard card):** Today's active Gene Key calculated from sun's ecliptic position relative to vernal equinox. Gate sequence: 64 gates × 5.625° = 360°. Sequence in zodiacal order from 0° Aries: [25,17,21,51,42,3,27,24,2,23,8,20,16,35,45,12,15,52,39,53,62,56,31,33,7,4,29,59,40,64,47,6,46,18,48,57,32,50,28,44,1,43,14,34,9,5,26,11,10,58,38,54,61,60,41,19,13,49,30,55,37,63,22,36]. Each gate transits ~5.6 days.

### Warriors Creed
4–6 lines, spoken daily. Begins "I am...". References warrior ancestry and alias.

---

## Dashboard — 44 Cards

The pioneer dashboard contains 44 cards in morning→evening flow order. (Session 17 added 4 daily-retention cards. Session 22 added Country Flame card. Session 23 added the Ancestral Warrior Wisdom card — daily transmission rotating through 21 warrior cultures of the world (expanded from 15 in S27 with Jeffrey's lineage threading). **Session 28 added 12 new interactive cards** + the cardRitual shared state utility + the Chinese Zodiac BaZi engine.)

**S28 NEW INTERACTIVE CARDS (12):** Body Awareness Scan · Today's Vow · The One Thing · Interactive Breath Box (upgrade) · Mantra Gold Pulse (upgrade) · Ancestral Meditation with Mudra integrated · Cold Plunge Counter · Sun Window Tracker · Pillar Quiz of the Day · Ancestral Question · Animal Resonance (Chinese Zodiac) · ⚡ Electric Transcendence (founder's flagship 4-step ritual).

**Top-of-dashboard featured cards (above the grid):**
- **Country Flame** (Session 22) — gradient panel keyed off pioneer's nationality. Shows their flag + a viral 2-line "what makes a [nationality] special?" hook from `COUNTRY_HOOKS` map (123 countries). ⚡ Share button copies the hook + IHT marketing tag.
- **Ancestral Warrior Wisdom** (Session 23) — daily transmission card rotating deterministically through 15 warrior cultures (Samurai/Kaizen, Tibetan/Tonglen, Lakota/Mitákuye Oyásʼiŋ, Spartan/Molṑn Labé, Viking/Wyrd, Zulu/Ubuntu, Maasai/Enkai, Cherokee/Two Wolves, Stoic/Memento Mori, Stoic/Amor Fati, Maori/Mana, Yupik/Yua, Druid/Awen, Iroquois/Seventh Generation, Sufi/Fana). Day-of-year drives selection so it's consistent on reload but rotates at midnight. Browse prev/next arrows let pioneer scroll through library. ⚡ Share button copies full transmission with attribution. **Library to expand to 60+ entries** (current 15 cycles every fortnight; want minimum 2-month rotation).

**Session 21 surfacing notes:** New pioneer fields (`foundations`, `body_signal`, `sacred_element`, `hermetic_principles` 3-multi) flow through to existing cards rather than spawning new ones — Pioneer Blueprint card now displays multiple Hermetic principles, Sacred Element joins the identity stat row, and Foundations is woven into the protocol pillars rather than displayed standalone. `body_signal` is the protocol opener (no card surface — it sets the tone of the whole Blueprint).

**Grid cards (2-col):**
1. Daily Goal Setting (Warrior/Sovereign/Superhuman/Recovery levels)
2. Breath Session + Mudra (Box/4-7-8/Physiological Sigh/Vagus Hum — 4 modes, auto-stops after N rounds, female voice guidance)
3. Daily Activation Tracker (12 items, power bar, streak trigger at 12/12)
4. 9-Pillar Protocol Cards (click → extract pillar content)
5. Hormetic Challenge (10 rotating ancestral challenges)
6. Biometric Self-Tracking (energy/sleep/mood/hunger sliders 1–10)
7. Warriors Creed (speak aloud via Web Speech API)
8. Streak & Milestones (30-day dot grid, milestone badges)
9. Body Metrics (weight/waist/feel)
10. Workout Logger (AM + PM sessions, intensity, feel)
11. Weekly Check-in (ANCESTRA responds)
12. Today's Meals (reads 7-Day Meal Plan cache by day name — AM Primer + PM Feast + done checkboxes + rating + swap notes + tomorrow preview strip)
13. Today's Training (reads 7-Day Training Plan cache by day name — AM Session + PM Session + done checkboxes + tomorrow preview strip)

**Full-width cards:**
14. Pioneer Blueprint Card (avatar + starseed + warrior + galactic + HD + BMI + stats)
15. ANCESTRA Daily Message (generated once/day, cached)
16. Moon Phase + sunrise/sunset (Open-Meteo geocoding, 25-city hardcoded fallback)
17. Ancestral Wisdom Quote (15 rotating quotes)
18. Daily Ancestral Quiz
19. Sleep Optimisation Protocol
20. Daily Motivation Mantra (3-round conviction system, personalised fallback if API fails)
21. Gratitude + Manifestation (side by side)
22. Manifestation Architecture (7 rotating daily prompts, speak aloud)
23. Resonance Frequency Activator (pioneer's solfeggio Hz, binaural/mono, 1/5/11 min)
24. Biorhythm Intelligence (Physical 23-day / Emotional 28-day / Intellectual 33-day cycles)
25. Biological Age Gap (protocol-adjusted age estimate)
26. Ancestral Voice Rite (7-step guided voice activation — Sacred Hum → Ancient Toning → Ancestral Singing 90s → Daily Decree → Frequency Chant → Lineage Invocation → Power Declaration — mic waveform, campfire aesthetic, 60 XP)
27. Today's Galactic Activation (Tzolkin/Dreamspell — Kin, Solar Seal, Galactic Tone, daily decree, power-day highlight if pioneer's own Kin is active)
28. Today's Hermetic Principle (7 principles cycling Mon–Sun, pioneer's resonant principle highlighted)
29. Gene Keys Daily Frequency (today's transit Gene Key calculated from sun ecliptic position — Shadow/Gift/Siddhi display, pioneer's Life's Work Key + Venus Key highlighted, daily contemplation, power-day banner if transit matches pioneer's keys)
30. Pioneer Tribe (shared community feed)

**Bottom of dashboard (full-width):**
31. 30-Day Integration Path (5 phases, 3 tasks/day, XP rewards, phase colours)

**Session 17 — Daily Retention Engine (added):**
32. Day-of-Protocol Hero (top of dashboard) — phase banner with one of seven phases (Foundations / Activation / Deepening / Sovereign Threshold / Pioneer Path / Warrior Forging / Sovereign Living) computed from `getProtocolDay()`. Time-aware greeting (morning / midday / evening) using pioneer first name. Milestone callouts on days 1, 7, 14, 21, 30, 60, 90, 100.
33. Today's Ritual — `today-glance` rebound to dynamic data. Four phase blocks (dawn / am / mid / eve) drawn from the 12 `trackerItems`. SVG progress ring counts completion. Active phase auto-highlighted from `new Date().getHours()`.
34. Discipline Stack (inside Streak & Milestones card) — five sub-streaks tracked independently: Sun (item 1), Train (item 5), Voice (item 7), Earth (item 2), Nourish (items 6 + 9 same day). Yesterday-aware increment via `bumpSubStreak(key)` with date guard; render-time stale reset if last-activity older than yesterday. Milestones at 7 / 21 / 30 / 60 / 90.
35. Activation Heatmap (Journey Log) — 84-day Sun-Sat grid. Daily completion percentage written to `tracker-day-{dateString}` from `toggleItem()`. Cells classified into 5 colour levels (l1–l4 + empty). Click cell to jump to that day's log.
36. Celebrations (global modal) — `celebrate(title, subtitle, opts)` overlay with `_confettiBurst()` (90 pieces, 5-color palette) and `_playCelebrationChime()` (C5/E5/G5/C6 major triad via Web Audio). `localStorage` `_lastCelebration:` + `dedupeKey` prevents re-fire across reloads. Triggers: perfect 12/12 day, sovereign streak milestones, sub-streak milestones.

**Day-of-Protocol system:**
- `pioneer_start_date` stored once on first Blueprint generation, never overwritten
- Day number calculated: `floor((today - start_date) / 86400000) + 1`
- Day badge shown in Today's Meals and Today's Training card headers
- Tomorrow preview strip shown at bottom of both cards (reads next day's row from cached plan)
- Day-of-Protocol Hero (card 32) draws from same day number to render phase banner + greeting

**Wizard form & blueprint typography (Session 17):**
- 4-step wizard: numbered circle progress with active/done states, italic Cormorant Garamond caption per step, slide-in step animation (`@keyframes wizSlideIn`), gold focus rings on inputs
- Blueprint result body: Cinzel drop-cap (gold gradient via `::first-letter` on first paragraph after each h2), canonical anchor highlight on "300,000 years" and "OMAD" (subtle gold underline + tinted background), ornament dividers (✦ ⬡ ✦) replacing `---`
- Protocol tables: `.proto-tbl` class with sticky header row + sticky day column, hover row highlight, zebra striping, mobile reflow

**Protocols Tab (separate page):**
- Sovereign Daily Schedule
- 7-Day Sovereign Meal Plan
- 7-Day Training Programme
- Cellular Purification & Hormesis Protocol (12 modalities)
- Hormone Optimisation Protocol (triggered: age ≥30 OR libido ≤7 OR sex health keywords)
- Mindset & Consciousness Protocol
- Sleep Optimisation Protocol
- Movement Catalogue (6 colour-coded categories, static)
- Immune Modulating Protocol (3-phase ancestral immune activation, always visible)
- Monthly Evolution Protocol (7-question monthly re-generation)

---

## Sunrise/Sunset — City Lookup

Always resolve sunrise/sunset for pioneer's city. Three-tier fallback:
1. Stored latitude/longitude (instant)
2. Browser geolocation (5s timeout)
3. Open-Meteo Geocoding API from city name

**Hardcoded coordinates for instant resolution (no API call needed):**
Cape Town: −33.9249, 18.4241 | Athens: 37.9838, 23.7275 | London: 51.5074, −0.1278 | Dubai: 25.2048, 55.2708 | Sydney: −33.8688, 151.2093 | Tokyo: 35.6762, 139.6503 | New York: 40.7128, −74.0060 | Los Angeles: 34.0522, −118.2437 | Paris: 48.8566, 2.3522 | Amsterdam: 52.3676, 4.9041 | Johannesburg: −26.2041, 28.0473 | Durban: −29.8587, 31.0218 | Pretoria: −25.7479, 28.2293

---

## Pioneer Score Calculation

```
Pioneer Score = Activation Score (40%) + Biometric Score (40%) + Streak Bonus (20%)

Activation Score = (completedItems / 12) × 40
Biometric Score = ((energy + sleep + mood) / 30) × 40
Streak Bonus = min(streakCount × 2, 20)
Total = round(activation + biometric + streak) — max 100
```

**XP Level Tiers:**
| Level | XP Range |
|-------|----------|
| Initiate | 0–99 |
| Pioneer | 100–299 |
| Warrior | 300–599 |
| Sovereign | 600–999 |
| Ancestor | 1,000–1,499 |
| Legend | 1,500+ |

---

## Design Tokens

```css
--k: #0f172a;       /* Deep navy — primary dark */
--w: #ffffff;       /* White */
--cy: #00c8b4;      /* IHT Teal — primary accent */
--gold: #b8860b;    /* Ancestral Gold — secondary accent */
--pu: #7c3aed;      /* Purple — spiritual/breath */
--gr: #16a34a;      /* Green — success/nature */
--rd: #dc2626;      /* Red — warning/error */
--grey5: #f8fafc;   /* Page background */
--grey4: #e2e8f0;   /* Borders */
--grey2: #94a3b8;   /* Muted text */
--grey: #64748b;    /* Secondary text */
```

**Typography:**
- Headings: Cinzel (Cinzel Decorative for hero elements)
- Body: Inter
- Protocol output body: Lora
- Timestamps/code: JetBrains Mono

---

## Data Layer Rules

- **Client components never call Supabase directly.** All queries go through TanStack Query hooks in `src/features/{name}/hooks/`.
- **Server functions** (`lib/supabase/server.ts`) for page-level data and auth checks only.
- **Every mutation explicitly invalidates** the list queries it feeds.
- **Shared types** in `src/types/domain.ts`. Feature-specific types stay in `src/features/{name}/types/`.

---

## Project Skills (Load Before Writing Code)

| Skill | File | When to load |
|-------|------|-------------|
| **iht-ui** | `.claude/skills/iht-ui/SKILL.md` | Any UI work — JSX, components, pages, styling |
| **blueprint-generation** | `.claude/skills/blueprint-generation/SKILL.md` | Any Blueprint or Protocol generation work |
| **ancestra** | `.claude/skills/ancestra/SKILL.md` | Any ANCESTRA chat work |
| **supabase-patterns** | `.claude/skills/supabase-patterns/SKILL.md` | Any DB work — queries, migrations, RLS, auth |

---

## Working With Claude Code

1. **Read the phase plan first.** Before building anything, read the current phase file in `build-plans/`.
2. **One phase at a time.** Finish and verify before starting the next.
3. **Regenerate types after migrations.** Run `supabase gen types typescript --local` after schema changes.
4. **Every component needs loading + error states.** Pioneers on mobile can't stare at blank screens.
5. **Mobile-first, always.** Build mobile layout first, then adapt up.
6. **User-friendly errors only.** Never show raw DB errors or Claude API errors to users.
7. **Ask before acting.** If not 95% sure — stop and ask.
8. **Verify protocol content rules.** Before writing any Claude prompt, re-read the IHT Content Rules section above. A wrong protein multiplier or a meal plan with vegetables for a carnivore pioneer is a product failure.

---

## Architecture Rules

1. Feature isolation — each feature in `src/features/` with its own components, hooks, types.
2. No cross-feature imports. Share through `src/lib/` or `src/types/`.
3. Small focused files. One job per file.
4. No polling. Real-time via Supabase Realtime subscriptions only.

---

## File Structure

```
src/
  app/
    (auth)/login, signup, verify-email, reset-password
    (dashboard)/dashboard/, protocols/, onboarding/
    api/
      blueprint/generate/route.ts
      ancestra/chat/route.ts
      scanner/analyse/route.ts
      protocols/[type]/route.ts        ← meal-plan, training, schedule, purification, etc.
  features/
    onboarding/, blueprint/, ancestra/, protocols/, daily-engagement/, scanner/, tribe/
  lib/
    supabase/client.ts, server.ts, middleware.ts
    claude/blueprint-prompt.ts, ancestra-prompt.ts, protocol-prompts.ts
    utils/galactic-signature.ts        ← Tzolkin/Dreamspell calculator
    utils/sun-times.ts                 ← sunrise/sunset with city lookup table
    utils/protein-calculator.ts        ← protein rules per goal/gender/weight
  types/domain.ts
supabase/
  migrations/
  functions/blueprint-generator/
```

---

## Don't Do

- Don't put the Claude API key anywhere the client can reach it
- Don't skip RLS policies on any table
- Don't log health conditions, blood type, or biometrics in server logs
- Don't build features outside the current phase without discussion
- Don't skip migrations — never modify schema manually
- Don't use polling for live data — use Supabase Realtime
- Don't apply "simpler for MVP, migrate later" reasoning to auth, RLS, or the Blueprint generation schema
- **Don't write "10,000 years" anywhere in the platform** — it is factually wrong and contradicts the entire IHT thesis
- **Don't suggest vegetables to carnivore pioneers** — not in protocols, not in ANCESTRA, never
- **Don't use Devine ideal weight formula for protein** — always use actual body weight
- **Don't let ANCESTRA use double-hyphens or ellipsis** — enforce in system prompt
- **Don't skip Warriors Creed or MESSAGE FROM ANCESTRA** — if token budget is tight, compress middle pillars, never the ending

---

## S30 — BILLION-DOLLAR WOW LAYER (May 15 2026)

Strategic frame: monthly subscription = retention through epic interactivity + visible ascension + daily-return wow. Every micro-moment must reward return.

### Threshold Doorway Page — Three Wow Layers
The doorway page (Step 0 before the wizard) gained three new dynamic layers in the previously-empty bottom half:

1. **9-Pillar Preview Constellation** — small glyph sigils for the 9 Pillars (Light · Air · Water · Nutrition · Earth · Movement · Mind · Tribe · Soul) ignite gold one-by-one starting at ~6.3s with 220ms stagger. Hover tip shows pillar number + name (I · Light, II · Air, etc.). Halo pulse animation continuous on lit state. "THE NINE PILLARS AWAIT" Orbitron label above.
2. **Cycling Ancestor Whispers** — 6 lineage quotes (Spartan Phylakas, Jeffrey/IHT, Lithuanian Romuva, Tibetan Tonglen, Lakota Mitákuye Oyásʼiŋ, The Doorway) fade through every 4.8s in a 42px-tall slot under the constellation.
3. **Ambient Particle Field** — 26 gold + cyan flecks rising from bottom over 12-21s with randomised delays, sizes (sm/lg), and lateral drift. Spawned via `spawnThresholdParticles()` (JS).

Plus "SCROLL FOR MORE" hint with bobbing chevron, em-dash → middle dot in CTA ("I AM READY · BEGIN DECODING").

### Decode Countdown Ritual — 9 Judges Convene
The 10-second moment between "Begin Decoding" and Blueprint stream is the cinematic centrepiece:

- **9 Judge Sigils** render below the existing "BLUEPRINT MATERIALISING IN 3-2-1" countdown. Each represents one of the 9 Pillars personified.
- **Sequential Ignition** — each judge ignites gold at every 1-second mark (seconds 1–9) via `igniteJudge(i)`.
- **Ascending Pentatonic Audio Dings** — each ignition plays a single sine-wave note. Frequencies climb: C4 (261.63Hz) → E4 → G4 → C5 → D5 → E5 → G5 → A5 → C6 (1046.50Hz). Each ding lifts the listener.
- **Final Triumphant Chord** — `playDecodeFinalChord()` fires C5/E5/G5/C6 major arpeggio at the BLUEPRINT DECODED moment (10s).
- **Persistent AudioContext** — `_getDecodeAC()` reuses one context to avoid latency between dings.
- **Heartbeat Halo** — radial gold pulse cycles behind the countdown number (3-2-1).
- **22 Ambient Particles** rising inside the ritual canvas via `spawnDecodeParticles()`.
- **Halo Pulse** on each lit judge — gold ring expands and fades around the pillar continuously.

### Tier Ladder — Now 9 Tiers (S30 Expansion)
Two new aspirational tiers added above Living Mythos. Existing 7 tiers preserved (zero breaking changes for any current pioneer):

- **VIII Alpha Beast** (8000 XP, ⟁ glyph) — *"The beast and the sage are one. The primordial fire of your bloodline burns clean."*
- **IX Eternal Mythos** (16000 XP, ∞ glyph) — *"You walk between worlds. The Akashic field knows your name as one of its own."*

All 9 tiers now carry a `glyph` field (◦ ◇ ⚔ ◈ ♔ ⛰ ✶ ⟁ ∞) for rendering. Warrior pill, Sovereign Tier banner, Journey Logbook eyebrow + ladder all auto-update via `xpLevels.length`. Roman numerals via `_toRoman` already support 1-10.

### Path of Ascension — NEW Dashboard Card
Visible 9-tier ladder so pioneers always see what they're ascending toward. Renders as `[ascension-card]` registered in `dashCardDefs` (default visible). Three states per row:

- **Unlocked** (gold) — already crossed, "✓ EARNED" meta
- **Current** (full halo + breathing animation + "YOU ARE HERE" rotated marker + scaled glyph) — "X XP TO NEXT" meta
- **Locked** (dimmed but visible with XP gates shown) — "X XP TO UNLOCK" meta

Top of card: gold progress rail showing % toward next tier + label "Sentinel → SOVEREIGN · 300 XP TO ASCEND". Eternal Mythos tier gets cosmic shimmer animation (cyan + violet glow cycle). Mobile responsive — collapses to 2-col under 520px. `renderAscensionPath()` auto-fires on every `awardXP()` via the new `renderXP()` hook.

### Epic Level-Up Cinematic
`luLevels` shadow system DELETED. `checkLevelUp()` now reads canonical `xpLevels` (single source of truth). When a pioneer crosses ANY tier boundary, the cinematic overlay opens with:

- **Shimmering animated border** via masked gradient + hue-rotate keyframe (6s cycle)
- **Tier glyph breathes** — scale 1.06 + drop-shadow halo cycle
- **32 gold + cyan particles** rise inside the overlay via `spawnLevelUpParticles(host)`
- **TIER N OF 9 eyebrow** + tier-specific title (e.g. "The Pioneer Awakens", "Warrior Blood Confirmed")
- **Italic blessing** in left-bordered gold rule
- **"✦ NEWLY UNLOCKED" callout block** — gold-bordered card listing benefits of the new tier
- **Big Cinzel "SPEAK ALOUD" decree** per tier (e.g. "I REMEMBER WHO I AM" for Pioneer, "I AM THE TECHNOLOGY" for Warrior)
- **"Next ascension: WARRIOR at 250 XP"** italic hint
- **Button retitled** "I AM PIONEER →" with the new tier name
- **Multi-layer audio**: triumphant chord (C5/E5/G5/C6) + 4-note arpeggio (E5/G5/B5/E6) at 280ms offset
- **Confetti burst** layered on top via `_confettiBurst()`

The complete `TIER_LEVELUP` map defines title/decree/unlocked for all 9 tiers. Pioneers get screenshots they want to share at every tier-cross — the natural retention loop.

### Dashboard Ambient Breathing
Subtle micro-animations across 7 surfaces: streak number ember pulse, streak items hover lift, active streak fire breath, ritual cells glow pulse, zone divider halo breathe, d-card hover elevation, mantra gold ripple.

### Form, Blueprint, Protocols Polish
- **Form**: input focus glow + smooth transitions, form title cyan pulsing dot, wizard active step circle 3px gold ring + 20px halo + breathing animation.
- **Blueprint stream**: each `## H2` section enters with `bpSectionRise` keyframe (fade + translateY), staircase delay 0.18s between sections.
- **Protocols**: hover lift -3px + 18px elevation shadow, accent rule grows 4px → 5px on hover, soft glow blooms on accent rule (8px blur), Roman numeral letter-spacing 4px → 5px on hover.

### Updated Dashboard Card Count
**Dashboard cards** (S30): 19 default-on cards + several optional. Path of Ascension is the newest addition (S30, registered in `dashCardDefs` at the top of the list).
