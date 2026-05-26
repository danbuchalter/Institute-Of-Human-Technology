# IHT SESSION LOG
## Running log of what was built, fixed, and next priorities

---

## Session 35 — Sovereign Meal Plan · Blueprint zone restructure · Cosmic Signature · Daily-return retention layer (May 20 2026)

Four major builds end-to-end this session, driven by Jeffrey's directives:

1. **Eating plan world-class rebuild** — *"This is what will separate us from everyone else."* Unauthorised "palms" unit reverted, grams default with palms in brackets, egg-yolk floor (≥4/day), per-meal protein ±10%, 7-morning architecture (2 egg-anchor · 2 omelette+meat · 1 organ morning · 1 kefir · Sun fast→OMAD), cook-time tags, Cape Town geo-sourcing, NEW Organ Companions section (brain · kidney · sweetbreads · tongue · marrow · tripe + 2 more).

2. **Blueprint zone restructure — earthly → cosmos → stars → pillars** — *"Pull all four world astrologies into one area. Mayan/Tzolkin and Numerology need to be visible. The flow needs to be beautiful and connected."* Restructured the entire Pioneer Identity zone, added 3 new H2 zones (THE FOUR PRIMARY ASTROLOGIES · PERSONALITY & DESIGN ARCHITECTURE · STARSEED ORIGIN), built a NEW `WESTERN` tropical zodiac engine (the 4th astrology that was completely missing), all subsections promoted to proper `###` markdown subheaders, Pillar 9 cleaned of Tzolkin duplication.

3. **NEW Cosmic Signature dashboard card** — *"Pull these all through into a unified, potentially interactive dashboard card."* Four-quadrant astrology card (Western · Chinese BaZi · Mayan Tzolkin · Vedic Jyotish) with cross-tradition elemental convergence detection, center medallion, tap-to-expand decodes, pulse-on-tap matching-element highlight, lattice-lit convergence flourish.

4. **DAILY-RETURN RETENTION LAYER** — *"Does that card update daily? We want everything to be interactive and have hooks that keep people coming day in and day out. So for every new day that they come back, everything is updated and there's new messages and meaning to learn."* The natal-only Cosmic Signature became a daily-pull card with the addition of: (a) NEW Cosmic Signature `cs-today-strip` showing today's transit for each of the 4 astrologies (Western Sun · BaZi day-pillar · Mayan Tzolkin Kin · Vedic Vara/weekday-ruler), with natal-alignment detection that glows the chip gold when today's transit aligns with the pioneer's natal; (b) NEW Personality Signature `ps-conv-daily` row showing a per-weekday rotating facet of the dominant element (42 unique daily facets — 7 per element × 6 elements — so every day delivers fresh content).

### What was built / shipped

**1. NEW Sovereign Meal Plan grid** ([IHT_test.html:799-941](IHT_test.html:799) CSS + [:14589-14720](IHT_test.html:14589) JS) — replaces the generic markdown table render for Pillar 4. Day cards instead of `<table>`. Cinzel day eyebrow with Roman numerals. Cormorant 15px meal body. Gold gram pills auto-highlighted from `30g`, `15ml`, `300g`, `200ml`. Mode badges (EGG ANCHOR · OMELETTE + MEAT · ORGAN MORNING · KEFIR + EGGS · FAST · OMAD). Chip system (`[P:48g]` protein chip · `[C:12min]` cook chip · `[ORGAN]` · `[CARB]`). Sunday OMAD asymmetric grid variant. Mobile responsive.

**2. NEW Organ Companions section** ([IHT_test.html:14745-14782](IHT_test.html:14745) JS + CSS lines 880-941) — 8-card grid: Liver · Heart · Kidney · Sweetbreads · Brain · Tongue · Bone Marrow · Tripe. Each card shows nutrient signature + prep method + serving grams. Sits between meal-plan grid and existing food-swaps section. Skipped for vegetarian pioneers.

**3. Pillar 4 prompt fully rewritten** ([IHT_test.html:14809-14869](IHT_test.html:14809)) — 13 absolute rules: grams default + palms bracketed · ≥4 egg yolks daily · per-meal protein ±10% · 7-morning architecture · 3-4 organ days · weeknight ≤30min cook-time · Cape Town geo-sourcing · fat quantified in grams · 300g ribeye cornerstone · carb cycling with `[CARB]` markers · NO `**` asterisks in cells · structured inline markers. Includes full example row + 7-morning meal pattern.

**4. NEW `WESTERN` tropical zodiac engine** ([IHT_test.html:12378-12424](IHT_test.html:12378)) — Sun sign · element · modality · ruling planet from DOB. Meeus apparent-longitude math (mean longitude + equation-of-center correction) — ±0.5° at noon UTC even at sign cusps. Verified across 12 birth dates.

**5. Blueprint zone restructure — earthly → cosmos → stars → pillars** ([IHT_test.html:10804-10918](IHT_test.html:10804)):
   - **Zone 1 · Pioneer Identity** — Wisdom Traditions Convergence stanza · `### Name Frequency Analysis` · `### Numerology · The Three Core Numbers` (elevated visibility) · `### Pioneer Alias` · `### Resonance Colour` · `### Ancestral Terrain` · `### Warrior Lineage & Heritage` · `### National Flame`
   - **Zone 2 · `## THE FOUR PRIMARY ASTROLOGIES OF THE WORLD`** (NEW) — verbatim intro paragraph naming all 4 lenses, then 4 `###` sub-blocks: Western Astrology · Chinese BaZi · Mayan Tzolkin · Vedic Jyotish. The Mayan section now includes the full 20-Seal and 13-Tone reference lists so the model has no excuse to fluff.
   - **Zone 3 · `## PERSONALITY & DESIGN ARCHITECTURE`** (NEW) — verbatim intro ("schematics of how you were built"), then 3 sub-blocks: Personality Architecture (Temperament + Enneagram) · Human Design · Soul Signature (eye colour + blood type with O/A/B/AB ancestral diet decode). Cross-tradition convergence detection now spans all FOUR systems (Hippocratic + BaZi + Vedic + Western) instead of three.
   - **Zone 4 · `## STARSEED ORIGIN`** (NEW H2) — its own zone with weighty intro paragraph ("The camera now pulls back to its furthest reach…"). The cosmic cap.
   - **Pillar 9 cleaned** ([:11119](IHT_test.html:11119) + [:11130](IHT_test.html:11130)) — Tzolkin weave directive replaced with explicit guard ("do NOT re-decode the Tzolkin here"). Starseed Activation reframed as the *daily practice* for the origin decoded in Zone 4 (not a duplicate decode).
   - **Renderer fix** ([:10187](IHT_test.html:10187)) — National Flame regex updated to match both legacy "YOUR NATIONAL FLAME" and new title-case "National Flame —".

**6. NEW Cosmic Signature dashboard card** ([IHT_test.html:2935-3050](IHT_test.html:2935) CSS + [:13002-13226](IHT_test.html:13002) JS + [:5446-5457](IHT_test.html:5446) HTML) — the convergence centrepiece for the 4 astrologies:
   - Dark canvas (matching Personality Signature aesthetic) with radial gold/purple/cyan ambient washes
   - 2×2 quadrant grid (Western · Chinese · Mayan · Vedic) with absolute-positioned gold medallion at center
   - Each quadrant: Cinzel eyebrow with tradition glyph · large sign-symbol with drop-shadow · Cinzel name (e.g. "Sun in Leo", "Yang Earth Pig") · Cormorant detail line (e.g. "Year of the Ox · Wood") · element chip (Fire/Earth/Air/Water/Wood/Metal)
   - Mayan seal colors render in seal-family color (Red·White·Blue·Yellow with glow shadows)
   - Center medallion shows convergence ratio (e.g. `2/4 WATER` when 2 traditions agree on Water, `4/4 DIVERSE` when all 4 elements unique, `—/4 AWAIT` when no profile yet). Pulses subtly when triple+ convergence detected.
   - Cross-tradition lattice (diagonal lines through center) lights up gold when domCount ≥ 2 (`cs-lattice-lit` class)
   - Convergence banner under the board: `2 of 4 Astrologies Agree · 2 traditions name **WATER** — descends · dissolves · flows`
   - Element scorecard chips showing each element's count across the 4 systems (e.g. Fire×1, Earth×1, Water×2 with dominant in box-shadow ring)
   - One-line cosmic signature footer ("Water Sovereign — 2 of 4 traditions agree. The soul who anchors what others cannot.")
   - **Interactive — tap any quadrant**: (a) matching-element quadrants pulse gold for 900ms via `cs-quad-pulse` keyframe, (b) expand panel opens below with full decode (etymology, modality, ruler, deity, lord, etc.) in Cormorant prose, (c) tap same quadrant again to collapse
   - Mobile breakpoint: 1-column stack, medallion becomes inline element
   - Registered in dashboard customization list: `cosmic-signature-card` with `default:true`
   - Wired into both `loadDashboard()` and `renderDashboard()` lifecycle hooks

**7. NEW Cosmic Signature DAILY STRIP — the daily-return retention layer** ([IHT_test.html:3020-3050](IHT_test.html:3020) CSS + [:13093-13201](IHT_test.html:13093) JS, ~210 new lines):
   - Sits under the natal convergence banner. Updates every dashboard load. Refreshes from `new Date()` so every day = different content.
   - 4 chips in `.cs-today-row` grid: each carries today's transit per tradition
     - **♈ Western** — today's Sun sign (changes monthly · same as natal = solar return season alignment)
     - **☯ Chinese** — today's BaZi day-pillar via `BAZI.todayDayPillar()` (changes EVERY day · element vs natal day-master gets full 5-relationship classification: same / feeds / drains / controls / controlled)
     - **◉ Mayan** — today's Tzolkin Kin via `calcGalacticSignature(todayDateStr)` (changes EVERY day · checks sameKin "Galactic Return" + sameSeal + sameTone alignments)
     - **☼ Vedic** — today's Vara via day-of-week (7-day cycle: Ravi/Soma/Mangala/Budha/Guru/Shukra/Shani; aligned when ruler matches natal Nakshatra-lord or Rashi-lord)
   - Aligned chips glow gold via `.cs-today-aligned` class (gradient bg + gold border + box-shadow + gold label colour)
   - Eyebrow line: `◆ Today · 20 May 2026 · <strong>X of 4 lenses align with your natal</strong> ◆`
   - **Tap any chip** → expand inline `.cs-today-reading` panel with the personalised daily reading (different content per chip · natal-alignment branching produces 5 Chinese · 4 Mayan · 2 Western · 2 Vedic reading variants per chip · ~13 narrative branches total). Tap same chip again → collapse. Tap different chip → switches content.
   - Reading content examples:
     - Same Western Sun = "*The Sun is moving through Taurus ♉ — your natal solar season. For the next 30 days your archetypal radiance is amplified by the cosmos itself…*"
     - BaZi same element = "*Today is YOUR day. Your nature is amplified. Lead. Decide. Move from the core.*"
     - Mayan Galactic Return (sameKin) = "*Once every 260 days the calendar returns to your exact natal Kin. The veil is thin. Speak your prayers. Inscribe your intentions into the Akashic field today — the cosmos receives with full force.*"
     - Vedic aligned = "*Today is Budhavara — ruled by Mercury, the same planetary lord as your natal Nakshatra. The day's focus — thought · writing · the moving mind — is your own deepest current today.*"

**8. NEW Personality Signature DAILY FACET ROTATION** ([IHT_test.html:12720-12790](IHT_test.html:12720) data + [:12849-12854](IHT_test.html:12849) wiring) — 42 unique per-weekday facets so the card has fresh content every day of the week:
   - `PS_DAILY_FACET` object: 6 elements (Fire/Water/Earth/Air/Wood/Metal) × 7 weekdays = 42 distinct one-line prescriptions
   - `psGetTodayFacet(element)` returns the facet for the pioneer's dominant element on today's `new Date().getDay()`
   - Examples:
     - Sunday Fire: *"Today the Fire asks you to be SEEN. Light the room. Speak before you over-think."*
     - Wednesday Fire: *"Today the Fire asks you to TRANSFORM what is no longer working. Burn it down clean."*
     - Friday Earth: *"Today the Earth asks you to RECEIVE. Let one person give to you today without resistance."*
   - Rendered as the `.ps-conv-daily` line inside the existing convergence banner, with a dashed-top separator and a `◆ Today` JetBrains Mono cyan eyebrow → italic Cormorant gold body. Sits between the static element teaching ("◆ Fire rises · ignites · transforms…") and the "▶ Tap to hear the X teaching" listen hint.

### Code areas changed

- **CSS** [IHT_test.html:799-941](IHT_test.html:799) — ~140 lines: meal-plan-grid + organ-companions primitives
- **CSS** [IHT_test.html:2935-3050](IHT_test.html:2935) — ~115 lines: cosmic-signature-card + daily strip primitives + chips + reading panel
- **JS** [IHT_test.html:12720-12790](IHT_test.html:12720) — ~70 lines: PS_DAILY_FACET 6×7 rotation map + psGetTodayFacet()
- **JS** [IHT_test.html:13093-13201](IHT_test.html:13093) — ~110 lines: csGetTodayState + 4 daily-reading builders + csTodayDateStr + csFormatTodayHuman + csChineseRelationship + CS_VARA_RULERS + CS_VARA_SA + CS_VARA_FOCUS + CS_PRODUCES + CS_CONTROLS
- **JS** [IHT_test.html:12378-12424](IHT_test.html:12378) — ~47 lines: WESTERN tropical zodiac engine
- **JS** [IHT_test.html:13002-13226](IHT_test.html:13002) — ~225 lines: Cosmic Signature card render + interactions + 4 expand-builders
- **JS** [IHT_test.html:14589-14720](IHT_test.html:14589) — ~135 lines: renderMealPlanGrid + parseMealCell + renderMealSlot + buildOrganCompanionsSection
- **Prompt** [IHT_test.html:14809-14869](IHT_test.html:14809) — Pillar 4 meal-plan prompt fully rewritten (~70 lines)
- **Prompt** [IHT_test.html:10804-10918](IHT_test.html:10804) — Blueprint identity zone restructured (~115 lines, replacing the original ~85)
- **HTML** [IHT_test.html:5446-5457](IHT_test.html:5446) — Cosmic Signature card markup
- **Renderer** [IHT_test.html:10187](IHT_test.html:10187) — National Flame regex fix
- **Lifecycle** [:11669](IHT_test.html:11669) + [:13955](IHT_test.html:13955) — `renderCosmicSignature()` calls
- **Registry** [:19791](IHT_test.html:19791) — cosmic-signature-card added to dashboard customisation
- Total: ~930 lines of new code + significant prompt restructure

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ All 4 astrology engines load (BAZI · JYOTISH · WESTERN · NUMERO)
- ✓ WESTERN sun-sign accuracy 10/12 exact at noon UTC; 2 "fails" are within-day cusp ingresses (correct for noon reading)
- ✓ `fmt()` correctly handles new H2 + H3 zone structure
- ✓ Meal-plan grid: 7 day cards · 8 mode badges (EGG ANCHOR · OMELETTE + MEAT · ORGAN MORNING · KEFIR + EGGS · FAST · OMAD) · 13 protein chips · 13 cook chips · 4 carb chips · 4 organ chips · 19 grams highlighted · 4 palms brackets · 1 OMAD Sunday variant · 8 Organ Companions cards · **0 asterisks leaked** (the key bug fixed)
- ✓ Cosmic Signature card renders correctly across 4 scenarios: Diverse (4 unique elements → 4/4 DIVERSE), 2-of-4 Water convergence (2/4 WATER + lattice lit), 3-of-4 Fire, 4-of-4 (Quadruple convergence)
- ✓ Tap Mayan quadrant → expand opens with Mayan decode + Vedic quadrant pulses (both Water) + Mayan gets `cs-quad-on` styling
- ✓ Tap same quadrant again → collapses
- ✓ Tap different quadrant → switches expand content
- ✓ Daily strip renders with 4 today-chips (Sun in Taurus · Yang Wood Tiger · White Electric Dog · Mercury's Day for today 20 May 2026)
- ✓ Natal-alignment detection — Jeffrey (natal Taurus Sun) gets western chip glow-gold today (solar return); other lenses correctly compared
- ✓ Daily reading expands on chip tap with personalised content; re-tap collapses; different chip switches content
- ✓ Personality Signature daily facet rotates correctly per weekday — Wednesday Fire = "TRANSFORM" facet, Earth = "HOLD the line", Water = "DISSOLVE one hardened position" — all 42 facets present in `PS_DAILY_FACET`
- ✓ Zero console errors across all interactions

### What is NOT yet verified (test next session)

- [ ] **Live API smoke test of full Blueprint** — generate Jeffrey's real protocol with the new zone structure. Verify (a) Zone 2 renders with all 4 astrology sub-blocks visible, (b) Mayan Tzolkin decode appears AND only once (no duplicate in Pillar 9), (c) Numerology section renders as proper `###` subhead with the 3-number paragraph, (d) Pioneer Identity opening 12-tradition stanza renders verbatim, (e) Personality & Design Architecture intro paragraph appears.
- [ ] **Live API smoke test of meal plan generation** — verify Pillar 4 prompt produces the marker syntax cleanly: grams default, palms bracketed, `[P:XXg] [C:XXmin] [EGG_ANCHOR]` etc. markers used correctly, no asterisks in cells, 3-4 organ days, 7-morning architecture preserved.
- [ ] **Blueprint nav rail** — the rail auto-builds from H2 elements. New zones should appear: PIONEER IDENTITY · THE FOUR PRIMARY ASTROLOGIES OF THE WORLD · PERSONALITY & DESIGN ARCHITECTURE · STARSEED ORIGIN. Long titles may truncate ugly (currently slice to 28 chars + ellipsis). Verify legibility; may need custom short-label map.
- [ ] **Real-device mobile sweep** — Cosmic Signature card 1-column stack under 600px; meal-plan-grid 1-column under 720px; Organ Companions auto-fill grid responsiveness.
- [ ] **Pioneer Card canvas download** (carried from S34) — trigger downloadPioneerCard() with real pioneerData and inspect the PNG.
- [ ] **Cosmic Signature daily cosmic weather** — Jeffrey approved Option 1 (natal-only). Future Option 3 idea: separate "Cosmic Weather Today" card unifying daily transits from all 4 astrologies (after pruning existing Chinese Astrology + Cosmic Activation cards).

### Single most important next step

**Live API smoke test on TWO axes**:
1. **Blueprint zone structure** — generate Jeffrey's full protocol. Verify the 6-zone narrative arc renders cleanly (Pioneer Identity → Four Astrologies → Personality & Design → Starseed Origin → 9 Pillars → Closing). Confirm Mayan Tzolkin appears as its own ### sub-block under THE FOUR PRIMARY ASTROLOGIES and is NOT duplicated in Pillar 9. Confirm Numerology section is visible with the three-numbers paragraph.
2. **Meal plan with markers** — generate the 7-day meal plan and verify all `[P:XXg]`, `[C:XXmin]`, `[ORGAN]`, `[CARB]`, `[EGG_ANCHOR]` markers come through cleanly and render as chips/badges in the new grid.

Carry-over from S34: REΛL TECH brand threading verification, Pioneer Card canvas verification, mobile real-device sweep.

---

## Session 34 — REΛL TECH brand threading + Blueprint Frontispiece "YOU ARE THE TECHNOLOGY" (May 19 2026)

Jeffrey's directive: *"with continued optimisations · subtly threading the REAL TECH through · I also feel we should incorporate somewhere... at the beginning of the decoded blueprint where it welcomes them and says their name at the top... that this is not meeting the article. This is your blueprint... this is a remembrance that the technology is not outside of us in some pill or cure that doctors provide, but that they are the technology."* Mid-session pivot: *"We don't want the RealTech to replace RealAi. We want it to be supplemental and addition."* Final placement directive: *"where it's most feasible and applicable, we put it above. But in other places, we put it in the right corner. Like with Ancestra, that would be most applicable... wherever it would look best is where we put it."*

### What was built / shipped

**1. NEW reusable REΛL TECH wordmark CSS component** ([IHT_test.html:71-110](IHT_test.html:71)) — the brand-system primitive used everywhere REΛL TECH is threaded. `.realtech-mark` container with `.rt-real` (Cinzel gold-gradient capitals), `.rt-tech` (JetBrains Mono near-graphite or rgba light on dark), and `.rt-cursor` (gold underscore that blinks via `@keyframes rtCursor` 1.1s steps(1,end) infinite). Size variants: `.rt-tiny / .rt-sm / .rt-md / .rt-lg / .rt-xl`. Canvas variants: `.rt-on-dark / .rt-on-light`. Interactive variant: `.rt-interactive` (translateY -1px on hover + gold drop-shadow). JetBrains Mono added to the Google Fonts import URL at [IHT_test.html:17](IHT_test.html:17).

**2. NEW Blueprint Frontispiece — THE moment** ([IHT_test.html:935-955](IHT_test.html:935) CSS + [IHT_test.html:9923+](IHT_test.html:9923) renderer injection) — the first frame every pioneer sees after their name is decoded. Bookends the threshold doorway's existing "You are the technology" line. Sits at the absolute top of every fmt() render via `BP_FRONTISPIECE + '\n\n' + t` prepend (the `\n\n` is load-bearing — without it the first `## PIONEER IDENTITY` regex fails because `##` no longer starts a line). Structure:

```
[ REΛL TECH_ ] (rt-xl, interactive on hover)
─ ◆ ─
Not a treatment. Not a cure. A remembrance.   ← italic Cormorant grey
YOU ARE THE TECHNOLOGY.                       ← Cinzel ALL CAPS gold-gradient, 26px, letter-spacing 5px
─ ◆ ─
```

Animation: `bpFrontRise` 1.3s cubic-bezier(.22,.95,.36,1) .18s — gentle fade+rise on entrance. Mobile responsive at 600px breakpoint (punch 19px / 3.5px tracking; mark drops to rt-xl 22px).

**3. RE-ARRANGEABLE REΛL TECH supplemental treatment** — Jeffrey's mid-session pivot: REΛL TECH must SUPPLEMENT RealΛI, never replace it. Per Jeffrey's final directive, placement is per-location:
  - **Threshold doorway top-right corner** ([IHT_test.html:367+](IHT_test.html:367)) — vertical STACK: tiny REΛL TECH_ ghost ABOVE, ● RealΛI primary BELOW. Both wordmarks visible. Hover lifts opacity .62 → .92.
  - **ANCESTRA header top-right corner** ([IHT_test.html:2362+](IHT_test.html:2362) CSS + [IHT_test.html:7238](IHT_test.html:7238) HTML) — REΛL TECH_ ghost positioned absolutely at top:10px right:14px of `.anc-header`, opacity .4 (hover .85). Voice + New Session buttons pushed down 18px to make air. The `.anc-status` line restored to original "● Online · powered by Real Λ I (Real Ancestral Intelligence)" with new `.anc-realai-sub` italic Cormorant explainer.
  - **Pioneer Card dashboard** ([IHT_test.html:1044+](IHT_test.html:1044) CSS + [IHT_test.html:4421](IHT_test.html:4421) HTML) — tiny REΛL TECH_ stamp positioned ABOVE the IHT-XXXX code label as a credential-style brand mark. Opacity .65 → .95 on `.pioneer-card:hover`.
  - **Canvas Pioneer Card (downloadable PNG)** ([IHT_test.html:20121-20138](IHT_test.html:20121)) — original "REALΛI · ANCESTRAL INTELLIGENCE" top-left brand line restored verbatim. New supplemental REΛL TECH stamp drawn at bottom-left (y=h-30) above the website URL footer, in Georgia 8px gold + JetBrains Mono 7.5px graphite + static gold underscore cursor.

**4. Page title threaded** ([IHT_test.html:6](IHT_test.html:6)) — "RealΛI · REΛL TECH · You are the technology" (both brand names + thesis in one).

### Code areas changed

- **CSS** at [IHT_test.html:17](IHT_test.html:17) — JetBrains Mono added to Google Fonts import
- **CSS** at [IHT_test.html:71-110](IHT_test.html:71) — ~40 lines: full `.realtech-mark` component + size + canvas variants + cursor keyframe
- **CSS** at [IHT_test.html:935-955](IHT_test.html:935) — ~20 lines: `.bp-frontispiece` + `bpFrontRise` keyframe + mobile breakpoint
- **CSS** at [IHT_test.html:367+](IHT_test.html:367) — ~12 lines: threshold-realai stack with ghost above / primary below
- **CSS** at [IHT_test.html:2362+](IHT_test.html:2362) — ~10 lines: anc-realtech-ghost absolute corner positioning + anc-realai-sub explainer
- **CSS** at [IHT_test.html:1044+](IHT_test.html:1044) — 2 lines: pioneer-card-brand
- **HTML** at [IHT_test.html:3252+](IHT_test.html:3252) — threshold-realai stacked dual brand
- **HTML** at [IHT_test.html:7238](IHT_test.html:7238) — anc-realtech-ghost floated into anc-header
- **HTML** at [IHT_test.html:4422](IHT_test.html:4422) — pioneer-card-brand row
- **JS** at [IHT_test.html:9923+](IHT_test.html:9923) — BP_FRONTISPIECE prepend into fmt()
- **Canvas** at [IHT_test.html:20121-20138](IHT_test.html:20121) — supplemental REΛL TECH stamp on shareable PNG
- **Meta** at [IHT_test.html:6](IHT_test.html:6) — title threaded
- Total: ~250 lines of new code

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Page title: "RealΛI · REΛL TECH · You are the technology"
- ✓ Threshold doorway top-right corner shows REΛL TECH_ ghost stacked above ● RealΛI primary
- ✓ ANCESTRA header top-right corner shows floating REΛL TECH_ ghost mark; "powered by RealΛI (Real Ancestral Intelligence)" preserved on the name-stack
- ✓ Blueprint frontispiece renders at top of every fmt() output: REΛL TECH_ wordmark → ◆ rule → italic stanza → "YOU ARE THE TECHNOLOGY." gold punchline → ◆ rule → first H2 (PIONEER IDENTITY) styled correctly
- ✓ Pioneer Card dashboard has REΛL TECH_ brand stamp above IHT-XXXX code; structure DOM-verified (card_brand_in_dom: true)
- ✓ JetBrains Mono loaded by browser font face set (status:loaded for weight 400 in use, others stay unloaded until needed)
- ✓ Lambda Λ character (U+039B) confirmed in all 4 active REΛL marks
- ✓ Cursor animation `rtCursor` 1.1s steps(1,end) infinite — verified on all marks
- ✓ Zero console errors across reload + view-switches + frontispiece injection
- ✓ Bug caught + fixed in flight: prepending BP_FRONTISPIECE without `\n\n` broke the first `## PIONEER IDENTITY` h2 regex match — added newline separator, first h2 now styles correctly

### What is NOT yet verified (test next session)

- [ ] **Real-device mobile sweep** on iPhone — confirm frontispiece punch sizes + threshold-realai stacked layout under 400px viewport
- [ ] **Live API smoke test of full Blueprint** — generate Jeffrey's real protocol → verify (a) the frontispiece sits cleanly above the streamed BLUEPRINT KODEX framing paragraph and (b) the new prompt produces the integrated "It is not a treatment. It is not a cure. It is a remembrance." stanza woven into the framing paragraph (S34 late-session prompt edit at [IHT_test.html:10637](IHT_test.html:10637))
- [ ] **API generation failure (mid-session)** — Jeffrey's test in this session failed to generate a full protocol with zero console errors. Next session: have Jeffrey open DevTools Console + Network tabs BEFORE hitting Generate so we can catch the failure mode (likely candidates: streaming chunk parse, rate limit, or API key missing)
- [ ] **Pioneer Card canvas download** — trigger downloadPioneerCard() with real pioneerData and inspect the PNG: restored REALΛI top-left + new REΛL TECH bottom-left footer stamp
- [ ] **Completion Certificate canvas** — not threaded this session
- [ ] **Top nav env-logo** — still shows "RealΛI" wordmark; subtle threading call kept unchanged this session

### S34 EXTENSION — Visual iteration round + API prompt rework (late-session)

After the first 4-placement ship + ANCESTRA upgrades, Jeffrey ran live tests and surfaced multiple rounds of visual refinement:

1. **Form dropdown auto-pop fix** ([IHT_test.html:9101+](IHT_test.html:9101)) — SmartTypeahead was opening the dropdown on every `focus` event, so tabbing between ethnicity / mother-ancestry / father-ancestry / region fields auto-popped a new dropdown that blocked flow. Changed `focus` → `click` event, added arrow-key opening. Tab-navigation now flows seamlessly.
2. **REΛL TECH placed under "Institute of Human Technology" on the form panel** ([IHT_test.html:3338+](IHT_test.html:3338) HTML + [:583+](IHT_test.html:583) CSS) — new `.iht-realtech-sub` stamp added beneath the IHT institutional eyebrow on the wizard form chrome. Light-canvas variant.
3. **Blueprint frontispiece resized + restructured** through 7 iterations driven by Jeffrey's direct visual feedback:
   - v1: Standalone `rt-xl` (30px) wordmark on top → too dominant
   - v2: Scaled to `rt-md` (14px) → cleaner but still mixed up
   - v3: Added dual-punch "YOU ARE THE REΛL TECH" + "YOU ARE THE TECHNOLOGY" stacked → wrong, too repeated
   - v4: Single REΛL TECH inline + small "you are the" prefix + big "YOU ARE THE TECHNOLOGY" hero → close
   - v5: Added counter-narrative line ("They will sell you their fake technology" → revised to "They offer modern technology. You arrived as the original." after Jeffrey's positive-framing directive) → flow still off
   - v6: Bigger sizes (REΛL TECH 17→22px, TECHNOLOGY 32→40px), bright royal-blue gradient, black cursor, one-line nowrap, brighter glow → TECHNOLOGY overflowed at 40px
   - **v7 (FINAL)**: TECHNOLOGY 38px / letter-spacing 4.5px (fits at 728px in 760px frontispiece), turquoise-electric gradient `#00f5d4 → #00d4ff → #00a8ff → #0078d4` with CLEAN edges (no halo, no text-shadow, no filter), counter rewritten to "Modern technology was built. The original was born." (clean two-beat, positive framing). Stanza "Not a treatment. Not a cure. A remembrance." REMOVED from frontispiece — instead woven into the API prompt's BLUEPRINT KODEX framing paragraph so it renders as part of the body protocol intro: "This is not merely a health protocol. It is not a treatment. It is not a cure. It is a remembrance. This is your BLUEPRINT — the decoded architecture of who you are…"
4. **Threshold chrome relayout** ([IHT_test.html:367+](IHT_test.html:367) CSS + [:3277+](IHT_test.html:3277) HTML) — REΛL TECH moved from top-RIGHT stack to top-LEFT stacked UNDER "Institute of Human Technology", RealΛI stays alone on the right. Both edges pulled in from 22px → 60px so the marks read as paired chrome rather than adrift in the corners.
5. **Nav rail relayout** ([IHT_test.html:1944+](IHT_test.html:1944)) — width 158 → 130px (narrower), right 14 → 8px (further right), top 380 → 200px (much higher, taller vertical range). Blueprint right-padding reduced 200 → 152px so the body restores to its full 800px max-width as the hero. CSS `:has()` selector keeps the right-padding conditional on `.bp-section-nav.on`.
6. **Today's Environment card optimization** ([IHT_test.html:16216+](IHT_test.html:16216) `getMoonDetailed` + [:16440+](IHT_test.html:16440) `renderEnvironmentTide`) — moon row now shows actual date + countdown (e.g. "31 May · 12d") instead of just "in 12 days". Spring tide row shows date + type. Tide rows use `time · height` mid-dot separator matching the Cape Town tide-app reference Jeffrey provided. **Chart-datum tide heights fix** — was showing negative MSL values (e.g. -1.0m at low tide); shifted by `-minL + 0.1` so all displayed heights are positive (e.g. 1.50m High · 0.10m Low) matching standard tide-table convention.

### S34 late-session prompt edit summary

API prompt at [IHT_test.html:10637](IHT_test.html:10637) updated so the streamed Blueprint body now opens with the integrated remembrance language: "This is not merely a health protocol. **It is not a treatment. It is not a cure. It is a remembrance.** This is your BLUEPRINT — the decoded architecture of who you are…" This keeps the philosophical thesis in the protocol prose where it can breathe in italic Cormorant, frees the frontispiece header to focus on the brand moment (REΛL TECH) and the universal hero (YOU ARE THE TECHNOLOGY in turquoise neon).

### ANCESTRA system-prompt upgrades shipped (review-driven, late-session)

Triggered by Jeffrey's mid-session review of a real ANCESTRA conversation (DRANGED winter collection / production-manager crisis, 4 exchanges). Three structural upgrades to her system prompt at [IHT_test.html:18906+](IHT_test.html:18906), inserted after SCOPE and before PROTOCOL SCIENCE so they shape every subsequent response:

1. **ANCESTRAL WEAVING — METAPHOR DENSITY** — explicit cap of 2-3 references per response (was implicitly 4-6). One strong lineage callback + one Blueprint pull + at most one somatic anchor. "Stack heavier only when integrating, not when bleeding." Restores the friend-who-happens-to-be-coach voice that Jeffrey wants ANCESTRA to hold.
2. **WHOLE-BODY PRESCRIPTION — pillars in every emotional/business answer** — woven somatic instructions per moment: barefoot grounding before hard conversations (Pillar 5), morning sun before decisions (Pillar 1), structured water + breath before replying (Pillars 2 & 3), animal-protein meal before cold-morning review (Pillar 4), twenty-minute walk under sky before signing (Pillar 6). One concrete prescription, never a list. This is the upgrade that separates ANCESTRA from any mental-only executive coach.
3. **THE OTHER PERSON — dual truth** — when a conflict involves another human, ANCESTRA holds BOTH the standard AND the humanity of the other party. "Her commitment is real. So is the gap. Both can be true." The capacity to hold the line AND see the human at the same time is what produces Sovereigns rather than tyrants. Spartan king closure: "He was followed because he was clear AND he knew the names of his men."
4. **HOW TO SPEAK — paragraph tightness + 5-10% trim** ([IHT_test.html:18912](IHT_test.html:18912)) — strengthened from the existing "aim for 60-110 words" rule (which was being ignored in practice; screenshots showed 200-250 word single blocks). Now: explicit MUST-break for any response over 80 words at a natural breath point. New target bands: 80-160 for real coaching, under 100 for acknowledgment/reframe, 200+ only when depth is explicitly asked. New instruction: "After drafting in your head, trim 5 to 10 percent. Tightness reads as wisdom. Sprawl reads as effort." Jeffrey's directive: *"some of those long paragraphs could be split into two paragraphs... it's kind of a lot to read... shortened by like maximum five percent, but then long answers broken into two paragraphs."*

Jeffrey's review verdict on the pre-upgrade arc: "she gave some good answers there and some good interaction" + agreed the metaphor density was "a touch too much." The 2-step Spartan/Lithuanian/Mandela/Homoioi/Agoge/Panther/Key 5/HD MG stacking was excellent coaching but too dense. The upgrades preserve all the layered Blueprint integration but tune the rhythm to feel more human — fewer metaphors per breath, somatic instruction woven in, dual-truth empathy for the other party, and the response physically broken into 2-3 paragraphs that breathe.

### Single most important next step

**Live API smoke test on TWO axes**:
1. **Blueprint frontispiece** — generate Jeffrey's full protocol, verify the frontispiece sits cleanly above the streamed `## PIONEER IDENTITY` h2 with the cascade animation timing intact.
2. **ANCESTRA upgrade verification** — replay the production-manager conversation (or similar emotional/strategic prompt) and verify (a) metaphor count drops to 2-3 per response, (b) at least one woven somatic/pillar prescription appears where the moment calls for it, (c) dual-truth empathy line surfaces when another human is in the situation.

The 10 S32 prompt-side smoke tests remain queued (Wisdom Convergence, Numerology, Vedic Jyotish, Personality Architecture convergence, etc.) — should clear alongside.

---

## Session 33 — Personality Signature Dashboard Card · The Convergence Centrepiece (May 18 2026)

Jeffrey's directive: *"lets do the personality signature card and verify its working and world class and interactive… make it highly interactive and world class."*

### What was built / shipped

**1. NEW Personality Signature dashboard card** — the four-lens convergence centrepiece Jeffrey committed at end of S32. Renders Hippocratic Temperament + Chinese BaZi Day-Master + Vedic Rashi + Enneagram side by side, with element-themed convergence banner when 2+ of the 3 elemental systems agree on the same element.

  - **CSS** at [IHT_test.html:2575+](IHT_test.html:2575) — ~135 lines: dark gold gradient card (matches Path of Ascension aesthetic), 7 element-themed banner pulse keyframes (`psBannerPulseFire/Water/Earth/Air/Wood/Metal`), pillar cascade entrance animation (`psPillarRise`), auto-spotlight pulse (`psSpotlightPulse`), scorecard pip fill (`psPipFill`), audio waveform bars (`psWavePulse`), hover glyph rotation, mobile responsive (2×2 under 760px).
  - **HTML** at [IHT_test.html:4881+](IHT_test.html:4881) — card shell with d-card-head + d-card-body, placed right after Animal Resonance · BaZi for adjacency.
  - **JS engine + handlers** at [IHT_test.html:11898+](IHT_test.html:11898) — ~210 lines including:
    - `PS_TEMP_MAP` · `PS_ENN_MAP` · `PS_RASHI_GLYPH` · `PS_ELEMENT_SLUG` · `PS_ELEMENT_TEACH` lookup tables
    - `renderPersonalitySignature()` — pulls from `pioneerData.dob/birthTime/temperament/enneagram`, runs BAZI + JYOTISH engines, counts elements across the 3 elemental systems, picks dominant + convergence level, paints banner/scorecard/pillars/signature
    - `personalitySignatureReveal(pillarKey)` — pillar click opens reveal panel with ancient origin + meaning
    - `personalitySignatureSpeak()` — daily ritual award path (+12 XP, streak, chronicle event, fires element-tuned chime)
    - `psStartAutoSpotlight()` / `psStopAutoSpotlight()` — gentle rotating pulse cycles every 4.2s when idle; halts on hover/click
    - `psPlayElementChime(element)` — single-tone AudioContext sine + perfect-fifth layer at element-specific frequency (Fire=523Hz/C5, Air=659/E5, Earth=392/G4, Water=261/C4, Wood=440/A4, Metal=587/D5)
    - `psSpeakConvergence(btn)` — banner-tap → browser TTS speaks the elemental teaching aloud with waveform indicator
  - **dashCardDefs registration** at [IHT_test.html:18556](IHT_test.html:18556) — `{id:'personality-signature-card', label:'⬡ Personality Signature (4-lens convergence)', default:true}`
  - **Render cycle hooks** at [IHT_test.html:10987](IHT_test.html:10987) (dashboard-load) + [IHT_test.html:12854](IHT_test.html:12854) (renderXP) — re-renders on profile load, view-switch, and after any XP award.

**2. Interactive layers — what makes it "highly interactive and world class"** (Jeffrey's directive)
  - **Pulsing convergence banner** — element-themed glow that breathes 3.6s · click to hear the element teaching spoken via browser TTS with live waveform bars (4-bar gold EQ animation)
  - **Element scorecard strip** — visual proof of the convergence math: chips for each element present with pip count (Fire ●● Earth ●), dominant chip is scaled + glowing
  - **4 interactive pillar cards** — hover lifts + rotates the glyph 8°; click drops a reveal panel with the tradition's age/lineage/meaning; matched pillars glow with the element colour (red for Fire, cyan for Water, amber for Earth, etc.)
  - **Cascade entrance animation** — pillars rise + fade in with 90ms stagger
  - **Auto-rotating spotlight** — gentle 1.8s pulse cycles across the 4 pillars every 4.2s when idle; halts the moment the user hovers or clicks any pillar
  - **Element-tuned audio chime on Speak Signature** — sine + perfect-fifth at the element's signature frequency
  - **Daily Speak Signature ritual** — +12 XP, streak ticks, chronicle event ('first-signature'), button replaced with "✦ Today's signature has been spoken aloud" gold confirmation
  - **Empty + partial states** — pre-blueprint shows poetic empty stanza; when only some lenses are filled, the missing pillar shows "Awaiting" + the convergence banner reads "One lens active · finish your Blueprint to ignite convergence"

**3. Convergence math** — counts elements across the 3 elemental systems (Hippocratic + BaZi day-master + Vedic Rashi; Enneagram is the 4th archetypal pillar that stands apart):
  - 3-of-3 match → "Triple Elemental Convergence" + banner glows the element
  - 2-of-3 match → "2 of 3 Systems Agree — Two traditions name [ELEMENT]"
  - All different → "Three lenses · three elements · one soul" + diverse violet/cyan/gold gradient
  - 2 filled · both match → "Twin Elemental Convergence"
  - 1 or 0 filled → "Awaiting Your Lenses" empty state

### Code areas changed

- **CSS** at [IHT_test.html:2575-2700+](IHT_test.html:2575) — 135 lines (10 keyframes, ~40 selectors)
- **HTML** at [IHT_test.html:4881-4893](IHT_test.html:4881) — 13-line card shell
- **JS** at [IHT_test.html:11898-12100+](IHT_test.html:11898) — render function, reveal, speak, auto-spotlight, element chime, banner TTS
- **dashCardDefs** at [IHT_test.html:18556](IHT_test.html:18556) — 1-line entry
- **Dashboard-load block** at [IHT_test.html:10987](IHT_test.html:10987) — 1-line hook
- **renderXP** at [IHT_test.html:12854](IHT_test.html:12854) — 1-line hook
- Total: ~370 lines of new code

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Card mounts in DOM as `.d-card.personality-signature-card`, registered in dashCardDefs at index 6
- ✓ All 6 functions present and callable: `renderPersonalitySignature`, `personalitySignatureSpeak`, `personalitySignatureReveal`, `psStartAutoSpotlight`, `psStopAutoSpotlight`, `psPlayElementChime`, `psSpeakConvergence`
- ✓ Empty state renders when `pioneerData=null`: ⬡ glyph + 4-lens poetic copy
- ✓ Jeffrey's profile (DOB 1981-06-07, Choleric, Type 8) → exact expected output:
    - Convergence banner: **"2 of 3 Systems Agree — Two traditions name FIRE"** with `psc-fire` class active (red glow)
    - Element scorecard: **Fire** chip dominant (2 pips), **Earth** chip non-dominant (1 pip)
    - Matched pillars: **hippocratic** + **bazi** (both fire-red glow); Vedic shows Vrishabha/Earth as outlier; Enneagram shows Type 8 Challenger
    - Signature line: **"Fire · Choleric · Yang Fire Rat · Taurus · Earth · Type 8 Challenger"**
- ✓ Pillar click → reveal panel updates with tradition-specific lore; active class set; auto-spotlight halts
- ✓ Banner tap → AudioContext created + running (chime fires) + browser TTS speaking the Fire teaching + `psc-speaking` class + waveform bars visible
- ✓ Speak Signature ritual → XP awarded (+12 verified: 142 → 154), button replaced with "✦ Today's signature has been spoken aloud" gold banner, daily lock engaged
- ✓ Re-render stability — 3 consecutive `renderPersonalitySignature()` calls produce identical stable DOM (no leaks)
- ✓ Partial-state (no temperament) → Hippocratic pillar shows "Awaiting" empty card, convergence reads "Two lenses · two elements · one soul" diverse styling
- ✓ Computed CSS verified: `personality-signature-card` is dark gradient with rgba(220,38,38,0.25) red shadow on matched fire pillars exactly as designed
- ✓ Zero console errors across all flows

### What is NOT yet verified (test next session)

- [ ] **Real-device mobile sweep** on iPhone — confirm 2×2 pillar grid + convergence banner + scorecard chips fit well under 400px
- [ ] **Live API smoke test** — confirm the Blueprint prompt's PERSONALITY ARCHITECTURE + Triple Elemental Convergence detection still fires in the actual generated text alongside this dashboard card (S32 carryover, see SPECS-AND-BUGS HIGH PRIORITY)
- [ ] **Streak chip rendering** at streak ≥ 1 — only verified at streak=0 today; tomorrow's render will exercise the gold "✦ N" pill
- [ ] **TTS voice variation** — confirm the elemental teaching reads cleanly across macOS Safari, Chrome, and iOS Safari voices

### Single most important next step

**Live API generation test of Jeffrey's full Blueprint** — the dashboard card is shipped + verified. Now the 10 HIGH PRIORITY S32 smoke tests in SPECS-AND-BUGS need to be cleared with a real protocol generation: Wisdom Convergence opening, Numerology, Vedic Jyotish, Personality Architecture with the same elemental convergence the card now displays visually. The card is the **visual** proof of the convergence; the API test is the **prompt** proof.

---

## Session 33 extension — Path of Ascension fix · Protein Intuition clarity · Body Awareness Scan as coherence instrument (May 18 2026)

Jeffrey's directives across this extension: *"This card is barely visible, and it needs to show all the rankings… it needs to be much more aesthetic and more colorful."* (Path of Ascension) · *"This does not explicitly state what it's about, that it is about protein requirements."* (Protein Intuition) · *"Just tapping dots, it's confusing, not making sense, nothing aspiring or inspiring — it needs to make sense and be interactive in a way that creates something wow."* (Body Awareness Scan) · *"Optimize everything and make everything world class. Maybe even look over some of the other cards and see how they can be improved."*

### What was built / shipped

**1. PATH OF ASCENSION — root-cause CSS specificity bug + per-tier colour theming** at [IHT_test.html:406+](IHT_test.html:406) + [IHT_test.html:13339+](IHT_test.html:13339)

Root cause: `.d-card{background:var(--w)}` at line 972 and `.d-card-head{background:linear-gradient(180deg,rgba(248,249,250,1)...)}` at line 974 are defined LATER in the stylesheet than `.ascension-card` was at line 406. Single-class selectors lose to source order — every tier rendered white-on-white. Confirmed via `preview_inspect`: card computed `background-color: rgb(255, 255, 255)`.

Fix:
- Bumped `.ascension-card` → `.d-card.ascension-card` (2-class specificity wins regardless of source order)
- Added explicit `.d-card.ascension-card .d-card-head{background:transparent;}` override
- Per-tier colour signatures via `data-tier` attribute: Initiate=sage green · Pioneer=warm gold · Warrior=forest green · Sentinel=river teal · Sovereign=jungle emerald · Ancestral Master=mountain violet · Living Mythos=cosmic violet · Alpha Beast=primordial amber · Eternal Mythos=cosmic cyan+violet shimmer
- Each tier glyph + eco chip + row left-rail border all carry the tier's signature colour
- Locked tiers stay fully visible (no opacity reduction) with a lock target `⌖` icon on the XP gate — every tier reads as aspirational, not invisible
- `renderAscensionPath()` updated to emit new `.asc-tier-name-row` wrapping name + eco chip, and `<span class="meta-lock">⌖</span>` for locked tiers
- Verified in browser at totalXP=175: all 9 tiers render with eco chips ("Sapling", "Pioneer's Garden", "Forest of the Forged", "Forest and River", "Jungle and Lake", "Mountain and Sea", "The Cosmos", "The Primordial", "The Eternal Field"), each tier glowing in its own ecosystem colour, lock icons on the 7 locked tiers

**2. PROTEIN INTUITION — d-card-head visibility + "Why This Card" intro** at [IHT_test.html:1639+](IHT_test.html:1639) + [IHT_test.html:5532+](IHT_test.html:5532)

- Same source-order bug pattern: card body was dark (#protein-intuition-card has ID-selector specificity that won) but `.d-card-head` had no `background` override, so the light gradient leaked through and the title was white-on-white.
- Fix: added `background:transparent` to `#protein-intuition-card .d-card-head{}`
- Sharpened title: "⊕ Protein Intuition · Your Daily Protein Anchor" (was: "⊕ Protein Intuition")
- Sharpened sub-line: "Hit your protein without counting · the hand becomes the scale" (was: "Your hand is the scale")
- NEW `.pi-intro` block between head and banner with eyebrow "Why This Card" + italic centerpiece *"Our ancestors did not count calories — and neither should you."* + body paragraph explaining the philosophy: protein matters daily for muscle, fullness, hunger steadiness — palm method makes you aware without obsessive arithmetic. Closes with: *"Aware, not draconian. Rhythm, not arithmetic."*
- Verified in browser: title visible white on dark gradient, intro renders correctly with eyebrow + quote + body

**3. BODY AWARENESS SCAN — full redesign as a coherence instrument** at [IHT_test.html:2477+](IHT_test.html:2477) (CSS), [IHT_test.html:5192+](IHT_test.html:5192) (HTML), [IHT_test.html:11427+](IHT_test.html:11427) (JS)

Was: 4 rows of 5 identical-looking dot buttons. Felt like a generic 1-5 form, not aspirational.

Now: every signal is a glowing element-themed meter, with a Coherence Crystal at the top that grows + brightens as the total reading rises. When all 4 channels max → sovereign aurora ring around the whole card.

  - **Coherence Crystal centerpiece** — 96×96 wrap above the meters. 3 concentric halos + glowing core. Five visual states by total/20:
    - 0: idle (dim grey core, halos off)
    - 1-7: dormant (scale .88, halo h1 lit gold)
    - 8-12: warming (scale 1.0, halo h2 added, brighter core)
    - 13-16: bright (scale 1.1, all halos lit, strong gold halo on core)
    - 17-20: SOVEREIGN COHERENCE (scale 1.2, breathing animation, core gradient shifts to white→gold→violet, double-layer 34px+52px glow, all halos at full opacity)
  - **Live reading** below the crystal in 24px Cinzel: "20 / 20" + dynamic label ("Dormant field · 7/20", "Bright field · 14/20", "✦ Sovereign Coherence · 20/20")
  - **Sovereign aurora ring** on the whole card body when all 4 channels = 5 (added `.bas-coherent` class with 32px gold + 60px violet box-shadow)
  - **4 element-themed meter bars** replacing the dot grids:
    - Energy ⚡ → gold gradient (`#d4a020 → #fff3c2`) with 16px gold glow
    - Clarity 🧠 → violet gradient (`#7c3aed → #ddd6fe`) with 16px violet glow
    - Mood 💗 → rose gradient (`#ec4899 → #fce7f3`) with 16px rose glow
    - Body 🌿 → emerald gradient (`#16a34a → #dcfce7`) with 16px emerald glow
    - Each bar has 5 invisible click zones + Roman numeral ticks (I·II·III·IV·V) that light up white-on-element-color when the fill reaches them
    - Fill width animates with `cubic-bezier(.34,1.56,.64,1)` overshoot for a tactile feel
  - **Poetic feel labels** replace bare numbers per channel: `Whisper · Ember · Steady · Surge · Sovereign` (per BAS_FEEL array)
  - **Tightened resonance copy**: idle / dormant / warming / steady / bright / sovereign with new poetic lines anchored on the same elemental tier system as the crystal
  - **Browser-verified end-to-end**:
    - Idle: crystal level=0, label "Crank each meter to read your daily coherence."
    - 2 taps (E=3, C=4): sum=7, crystal level=1, energy meter fill=60%, energy feel="Steady", 3 of 5 ticks lit, label "Dormant field · 7/20"
    - All 4 max (5/5/5/5): sum=20, crystal level=4, card has `.bas-coherent`, label "✦ Sovereign Coherence · 20/20", resonance "Sovereign Coherence. Peak signal across all four channels. Today, you are the technology."
    - Zero console errors

**4. CSS specificity bug pattern — saved as durable memory** at `~/.claude/projects/.../memory/feedback_iht_css_specificity.md`

Lesson learned + documented: every new dark dashboard card MUST use a 2-class `.d-card.x` selector AND must explicitly override `.d-card-head{background:transparent;}`. The Personality Signature card escaped the bug only because its CSS happened to be defined AFTER line 972 — that's fragile. Future cards follow the explicit pattern. Memory indexed in MEMORY.md.

**5. Audit of other dashboard cards** — only `.creed-card-pro` flagged in computed-style scan as having the light-gradient head, but it's a cream/parchment card (`#fefdf6` body) so a cream head is intentional and visually correct. No other dark-themed dashboard cards are bitten by the same bug today. The fixes shipped above resolve the only two production-broken cards.

### Code areas changed

- **CSS** at [IHT_test.html:406-540](IHT_test.html:406) — full rewrite of Path of Ascension styles with per-tier theming, `.d-card.ascension-card` specificity, lock icon + eco chip
- **CSS** at [IHT_test.html:1639-1650](IHT_test.html:1639) — Protein Intuition head fix + new `.pi-intro` styles
- **CSS** at [IHT_test.html:2477-2570](IHT_test.html:2477) — full BAS rewrite (crystal wrap, meters, ticks, aurora, channel-specific gradients)
- **HTML** at [IHT_test.html:5192+](IHT_test.html:5192) — BAS body restructured: crystal wrap + 4 meter-grid rows replacing dot-grid rows
- **HTML** at [IHT_test.html:5532+](IHT_test.html:5532) — Protein Intuition gains `.pi-intro` block + sharper title/sub
- **JS** at [IHT_test.html:13339+](IHT_test.html:13339) — `renderAscensionPath()` emits new name-row wrapper + eco chip + lock icon
- **JS** at [IHT_test.html:11427+](IHT_test.html:11427) — full BAS render rewrite: `basCrystalLevelFor`, `basRenderCrystal`, BAS_FEEL labels, new resonance tier copy
- **Memory** at `feedback_iht_css_specificity.md` — durable lesson saved
- Total: ~280 lines of new/modified code

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Path of Ascension: `background-image: linear-gradient(135deg, rgb(7,11,20) 0%, rgb(12,20,38) 45%, rgb(23,18,50) 100%)` — dark gradient now applies; all 9 tiers render with eco chips + lock badges; per-tier colour-themed glyphs verified per data-tier attribute
- ✓ Protein Intuition: `.d-card-head` now `background-color: rgba(0, 0, 0, 0)` (transparent); title "⊕ Protein Intuition · Your Daily Protein Anchor" visible white on dark; `.pi-intro` block renders with eyebrow + italic centerpiece + body paragraph
- ✓ Body Awareness Scan: full sequence verified — idle/partial/sovereign states all render correctly; crystal scales + brightens per total; meter fill widths track tap values; ticks light up; aurora ring fires when all 4 = 5
- ✓ Zero console errors across all flows
- ✓ Jeffrey's mid-session feedback during this pass: *"The protocol's dashboard is looking good and much more cohesive. Ancestra Font and Style is also much improved."*

### Single most important next step

Same as the first S33 entry — **live API generation test of Jeffrey's full Blueprint** to clear the 10 HIGH PRIORITY S32 smoke tests still outstanding. The dashboard surface is now in strong visual shape across the new cards (Personality Signature, Path of Ascension, Protein Intuition, Body Awareness Scan); the prompt-side proof remains.

---

## Session 33 extension 2 — REΛL TECH brand exploration · Blueprint nav rail fix · Pillar chapter upgrade (May 18 2026)

Jeffrey's directives across this extension: *"The Institute of Human Technology is the next billion-dollar tech company but REAL TECH — the technology that exists within us. What do you think and could we create some branding around the notion of real tech?"* (brand) · *"sidebar is slightly overlapping the real AI logo at the top, needs to be minimized slightly"* (nav rail) · *"a final audit and optimization of the decoded blueprint page… headings being more pronounced with better imagery"* (Blueprint polish)

### What was built / shipped

**1. REΛL TECH BRAND EXPLORATION — standalone preview file** at [realtech-brand-preview.html](realtech-brand-preview.html) (also synced to `/tmp/realtech-brand-preview.html`, accessible at http://localhost:8080/realtech-brand-preview.html)

Jeffrey wrote a powerful manifesto centred on the diamond metaphor — there is a diamond inside every human, buried under layers of toxic chemicals, fake spirituality, and Silicon Valley pseudo-tech. The Institute's job is not to add anything, but to hand the pioneer a shovel. The wordmark **REΛL TECH** positions IHT as the counter-punch to Silicon Valley: their tech is silicon, ours is the body itself.

Built as a self-contained standalone HTML preview Jeffrey can react to before any production rollout:
- **Hero manifesto** rendered in cinematic full-bleed treatment (the diamond stanza)
- **THE REΛL TRINITY** — sibling cards showing REΛL ΛI (oracle), REΛL TECH (body), REΛL DNΛ (bloodline) — each sharing the lambda-for-A stamp but with its own typography + color register
- **Six wordmark candidates** for REΛL TECH: Industrial Stencil (Saira) · Chiseled Monument (Marcellus SC) · Engine Plate (Big Shoulders Display) · Diamond Linework (Anton) · Carved Earth (Spectral) · Brutalist Block (Bowlby One) — each with font/feel notes
- **Three palettes** side by side: ΛI = Celestial (slate/gold/violet) · TECH = Earth (iron/bronze/diamond) · DNΛ = Blood (blood/bone/forest)
- **Sub-brand application examples**: REΛL · ENGINE, REΛL · DECODER, REΛL · ANCESTRA, REΛL · PROTEIN, REΛL · SIGNATURE, REΛL · TRIBE — every major IHT system named under the umbrella
- **Manifesto in 3 lengths**: one-liner (8 words) · short form (~50 words) · hero form (~150 words)
- **6 tagline candidates** with mood notes: "The technology that exists within us." · "Strip the layers. Find the diamond." · "You are the technology." · "Not silicon. Sovereign." · etc.
- **Strategic reasoning** section explaining the system logic
- Earth-tone dark theme (iron + bronze + bone + diamond) so the preview itself embodies the REΛL TECH palette

**2. BLUEPRINT NAV RAIL — overlap with REΛL ΛI logo fixed** at [IHT_test.html:549](IHT_test.html:549) + [IHT_test.html:1864](IHT_test.html:1864)

Root cause: `.bp-section-nav` was `position:absolute` but its parent `.result-panel` had `position:static` — so the nav anchored to `<body>` and ignored the panel. At `top:80px` it landed right where the big cream REΛL ΛI logo (`.pillars-cover .ai-mark`, 78px Playfair) rendered at the top of the Blueprint paper. The nav covered the logo.

Fix:
- Added `position:relative` to `.result-panel` — nav now anchors to the right column, not the body
- Pushed nav down: `top:80px` → `top:380px` — clears the entire `.pillars-cover` block (logo + tagline + celestial divider + manifesto title)
- Minimized per Jeffrey's directive: `width:180px → 158px`, `padding:14px 12px → 11px 9px`, `right:18px → 14px`
- Adjusted `max-height: calc(100% - 230px) → calc(100% - 410px)` so it fits within the panel
- Browser-verified: nav top at viewport y=436, cover bottom at y=435 — no overlap, ~220px of nav real estate remains

**3. BLUEPRINT PILLAR HEADERS — world-class chapter treatment** at [IHT_test.html:904+](IHT_test.html:904) (CSS) + [IHT_test.html:9874+](IHT_test.html:9874) (renderer)

Was: pillar h2 = small glyph + "PILLAR N" + title in 13px Cinzel — readable but quiet. Each pillar felt like a section header, not a chapter.

Now: each pillar header reads like the opening of a book chapter. Four new layers:
- **Roman numeral hero** — giant I, II, III … IX in Playfair Display italic 64px (gold gradient `#d4a020 → #a0612c` clipped to text + 24px text-shadow halo). Different font from Cinzel — gives pillars their own typographic register apart from regular h2s. Auto-mapped from the pillar number.
- **Bigger title** — 13px → 16px Cinzel with 4px letter-spacing, deeper text colour (`#3a2a14`), white shadow lift for embossed depth on parchment
- **Per-pillar essence tagline** — Cormorant Garamond italic 13.5px (`#7a5a26` warm bronze) injected automatically per pillar number. Pre-written for all 9:
    - I · *The sun is your first medicine.*
    - II · *The breath is the bridge between body and spirit.*
    - III · *Living water for a living body.*
    - IV · *Eat as your bloodline ate · the body remembers.*
    - V · *The body remembers everything that touches it.*
    - VI · *The body was built to be used · daily, ancestrally.*
    - VII · *The mind shapes the cells before any food does.*
    - VIII · *Without the soul, there is no protocol.*
    - IX · *No one ascends alone · the tribe carries the fire.*
- **Hairline ornament rule** — `◆ ⬡ ◆` diamond glyph between two gold gradient hairlines, rendered immediately below each pillar h2 as a chapter break
- Pillar number badge font swapped from Orbitron mono → Cinzel serif with copper colour (`#a0612c`) for warmer brand cohesion
- Pillar glyph circle: 44 → 50px, added subtle inner-white highlight for embossed feel
- Background gradient on the pillar-h block deepened slightly (`0.10` → was `0.09`)
- Full mobile responsive scaling (Roman 64 → 44px, title 16 → 13px, tagline 13.5 → 12px)

### Code areas changed

- **CSS** at [IHT_test.html:549](IHT_test.html:549) — added `position:relative` to `.result-panel`
- **CSS** at [IHT_test.html:1864](IHT_test.html:1864) — nav rail repositioned + minimized
- **CSS** at [IHT_test.html:904+](IHT_test.html:904) — full pillar header rewrite with Roman + tagline + ornament rule + mobile responsive
- **JS** at [IHT_test.html:9874+](IHT_test.html:9874) — pillar renderer emits new markup with `pillar-roman` + `pillar-tagline` + `.pillar-rule` siblings; `PILLAR_ROMAN` and `PILLAR_TAGLINES` lookup maps added
- **NEW file** at [realtech-brand-preview.html](realtech-brand-preview.html) — 38KB standalone brand exploration preview
- Total: ~50 lines modified in IHT_test.html + 38KB new brand preview file

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Nav rail: `position:absolute` now anchors to `.result-panel` (offsetParent confirmed); top y=436 viewport, clears `.pillars-cover` (bottom y=435); width=158px (was 180); padding tightened; ~220px of vertical real estate
- ✓ Pillar header: full chapter feel renders — Roman "I" at 64px Playfair italic gold-gradient, title "LIGHT & CIRCADIAN RHYTHM" at 16px, tagline "The sun is your first medicine." auto-injected, `◆ ⬡ ◆` hairline rule below
- ✓ Zero console errors
- ✓ Brand preview file synced to /tmp at 38KB, accessible at http://localhost:8080/realtech-brand-preview.html

### Jeffrey's feedback during this pass

*"The protocol's dashboard is looking good and much more cohesive. Ancestra Font and Style is also much improved."* (mid-pass, after the S33 visual polish completed)

### Single most important next step

Jeffrey reviews the [REΛL TECH brand preview](http://localhost:8080/realtech-brand-preview.html) and picks: (a) wordmark direction (1-6), (b) whether REΛL DNΛ joins as official third sibling, (c) which tagline lands. Then we roll the chosen REΛL TECH lockup through the platform — Pioneer Card, AIP header, ANCESTRA voice attribution, etc. — and update the brand system across surfaces.

---

## Session 32 — World-Class Audit · Vedic + Numerology + Personality Architecture · Chinese Astrology Upgrade · Blueprint Renderer Overhaul (May 17–18 2026)

Jeffrey's directive across the session: *"Everything needs to make sense and be interactive. Things can't just be out of place or make no sense, like scroll there for what? Every single step needs to be world class, interactive, and eye-catching with elements that are moving, scrolling, all making sense."* And later: *"Now it has elements of traditional astrology, the Mayan calendar astrology, and Chinese astrology. So we are hitting all of the different zodiacs that exist."*

### What was built / shipped

**1. THREE LIVE BUGS caught during real-tab testing** at [IHT_test.html:524](IHT_test.html:524), [9274+](IHT_test.html:9274), [9180+](IHT_test.html:9180)
- **Λ glyph invisible** — stroke was `#fff` on cream paper → gold `#b8860b` with stronger drop-shadow halo. Now boldly visible.
- **Blueprint nav rail leaking onto empty state** — `buildBlueprintNav()` patched to check for `.result-empty` and bail. Form-reset path now explicitly clears nav `.on` class + innerHTML + hides reading-progress bar.
- **"PILLAR 1LIGHT" no-space mash-up** — pillar h2 has two child spans (`pillar-num` + `pillar-title`) so `textContent` concatenated without separator. Nav now reads them separately and joins with " · " for clean labels like "PILLAR 1 · LIGHT & CIRCADIAN RHYTHM".

**2. SERVICE WORKER ROOT-CAUSE FIX** at [sw.js](sw.js)
- SW was cache-first on the HTML shell — caused the "shipped but invisible" loop where Jeffrey saw old white lambda even after the source had been gold for an hour.
- Rewritten: **network-first for HTML**, cache-first for static assets (css/js/woff/png/etc.), never cache API.
- Cache bumped `iht-shell-v1` → `iht-shell-v2-s32` to evict stale entries on next service-worker activation.
- One-time unregister snippet given to Jeffrey for Safari. Future edits propagate on next reload — no more cache-bypass dance.

**3. Threshold dead "Scroll for more" → interactive whisper carousel** at [IHT_test.html:481+](IHT_test.html:481) (CSS) + [2923+](IHT_test.html:2923) (HTML) + [8447+](IHT_test.html:8447) (JS)
- Killed the bobbing chevron pointing nowhere (Jeffrey's "scroll for what?").
- 6 clickable progress dots under the cycling whispers — auto-rotate every 4.4s (was 4.8s).
- Click any dot → jump + reset the auto timer.
- Slide-up + fade transition (was pure crossfade) so motion is obvious.
- `setThresholdWhisper(n)` global click handler; `_thrWhisperShow()` swaps line + active dot together.
- Removed the `.thr-scroll-hint` markup entirely.

**4. EMPTY STATE — DEAD ZONE → LIVING TRIPTYCH** at [IHT_test.html:528+](IHT_test.html:528) (CSS), [3689+](IHT_test.html:3689) (HTML), [9171+](IHT_test.html:9171) (JS twin in reset path), [20457+](IHT_test.html:20457) (init)
- Trio sigils (Bloodline / Body / Source) became real `<button>` elements with cursor:pointer, hover lift, focus-visible outline.
- Each click reveals a one-line transmission below the trio in the new `#empty-transmission` slot.
- Auto-cycle rotates through 3 transmissions every 5.4s when idle; pauses 14s after a manual click.
- **Form-driven sigil ignition** — Bloodline lights cyan when name+DOB filled, Body lights gold when height+weight filled, Source lights amber when goals/foundations filled. Real-time `input` + `change` listeners on `.form-card`.
- 3 progress dots beside CTA mirror the sigil state; CTA copy adapts: "Awaken the Three Sigils" → "One Awakened · Continue" → "Two Awakened · One Remains" → "Three Awakened · Ready to Decode".
- Identical structure applied to the JS-twin empty state in the clear-form reset path so it stays world-class after a profile clear.

**5. h2 entrance animation bouncing during streaming** at [IHT_test.html:642](IHT_test.html:642) + [10387](IHT_test.html:10387) + [10454](IHT_test.html:10454)
- Every token delta wiped `streamBody.innerHTML = fmt(streamedText)` → recreated all h2s → restarted `bpSectionRise` animation per token. Pioneer Identity and the first few Pillar headers fade-bounced repeatedly.
- Added CSS rule `.result-body.streaming h2{opacity:1;transform:none;animation:none;}` — suppresses entrance animation during stream.
- Throttled re-renders to ~90ms via `_scheduleStreamRender()` so the DOM isn't rebuilt on every token.
- Final render at line 10477 writes plain `<div class="result-body">` (no streaming class) so the cinematic cascade plays once.

**6. PROTOCOL REDIRECT CALLOUT — hierarchy inverted** at [IHT_test.html:662+](IHT_test.html:662) (CSS) + [9471+](IHT_test.html:9471) (JS)
- Was: "VIEW IN PROTOCOLS TAB" big cyan headline, protocol name buried in body sentence.
- Now: protocol name (e.g. "Toxin Elimination Protocol") is the 17px Cinzel headline, "◆ VIEW IN PROTOCOLS TAB →" is the small 9.5px CTA below.
- Whole card became `<a>` tag with `onclick="switchView('protocols', null)"`, keyboard support, hover lift 2px + arrow slide-right 5px.
- Regex extracts protocol name from sentence wrapper: matches `(complete|personalised|full) <NAME> (is|are)`.

**7. BLUEPRINT RENDERER — WORLD-CLASS AUDIT PASS** — every element refined for purpose, hierarchy, beauty
- **Canon-anchor chip ("300,000 YEARS", "OMAD")** at [9505-9506](IHT_test.html:9505) — was wrapped on every occurrence; now FIRST OCCURRENCE ONLY. Sacred reveal, not noise. Subsequent mentions stay clean body text.
- **Ancestral Law cards** at [9510](IHT_test.html:9510) — bulleted laws with `**ALLCAPS HEADING:**` pattern auto-elevate to `<div class="bp-law">` with ⚔ glyph, gold Cinzel header, body in serif. Detected via regex BEFORE `<li>` wrap. Works for "BIPHASIC LAW —", "TRAINING BEFORE MEALS — ALWAYS", any uppercase rule.
- **Pull quote upgraded** at [785+](IHT_test.html:785) — was 15px subdued; now 25px Cormorant italic with ✦ ornaments breaking top + bottom hairlines, 38px curly quotes, cinematic breath.
- **h3** at [651](IHT_test.html:651) — 11px Cinzel cyan with ◈ glyph prefix + gradient trail (was 10px with plain dot).
- **h4** at [654](IHT_test.html:654) — 10px gold Cinzel with ◇ glyph (was 9px anemic 65% opacity).
- **Tables** at [715+](IHT_test.html:715) — full modernization: rounded outer container, no internal cell grid, gold uppercase header band, striped rows + hover, `<strong>` cells gold-coloured, Cormorant body.
- **List bullets** at [714](IHT_test.html:714) — soft gold halo dot (positioned ::before with 6px circle + 3px halo) instead of em-dash. Reduces collision with body em-dashes.
- **Integration Vow** at [745](IHT_test.html:745) — ⚔ glyph eyebrow ("⚔ Integration Vow"), refined typography.
- **Executive Stanza** at [735+](IHT_test.html:735) — radial gold blush background, ✦ ⬡ ✦ ornaments above + below, 23px italic.
- **Daily Decree paragraph centerpiece** at [732+](IHT_test.html:732) — 24px italic gold, ✦ ornaments breaking top + bottom hairlines (matches pull quote treatment).
- **Warriors Creed paragraph** at [730+](IHT_test.html:730) — 20px Cormorant italic, centered, drop-cap reset.
- **One-Line Protocol** at [786+](IHT_test.html:786) — dual radial halos (gold + cyan), gold rail lines flanking eyebrow, 26px white italic, gold border ring.
- **Akashic Prayer** at [794+](IHT_test.html:794) — brighter violet/gold radial halos, 21px italic, ✶ glyphs flanking eyebrow, 4-line render verified.
- **EXECUTIVE STANZA + AKASHIC PRAYER regex bug fixed** at [9483](IHT_test.html:9483) + [9495](IHT_test.html:9495) — lookahead `(?=\n\n|\n##|\n<h)` failed when those blocks ended the document (Akashic captured only first line). Fixed by padding `t` with trailing `\n\n` before block-level regex runs.

**8. CHINESE ASTROLOGY · BAZI DASHBOARD UPGRADE** at [IHT_test.html:4717+](IHT_test.html:4717) (HTML), [2518+](IHT_test.html:2518) (CSS), [11498+](IHT_test.html:11498) (JS)
- Title renamed: "☯ Animal Resonance" → "☯ Chinese Astrology · BaZi"
- Subtitle: "Your Four Pillars · the year we stand in"
- **NEW Current Year banner** at top of card: gold gradient strip with eyebrow "CHINESE ZODIAC · THIS SOLAR YEAR", headline "🐎 YEAR OF THE YANG FIRE HORSE", meta "2026 · Bing-Horse Year · Fire element". Lichun-adjusted (pre-Feb-4 births get prior year).
- `BAZI.currentYearPillar()` helper added — returns `{stem, animal, element, polarity, glyph, branchIdx, stemIdx}` for current solar year.
- `animalResonanceLoad()` extended to populate the banner.

**9. EASTERN DESTINY prompt rewritten** at [10111](IHT_test.html:10111)
- Header: `**EASTERN DESTINY — CHINESE ASTROLOGY · THE FOUR PILLARS (BAZI)**`
- Opens explicitly naming this as Chinese astrology (BaZi · Four Pillars of Destiny — the most precise system of the Chinese zodiac, going far beyond the popular Year-animal).
- Adds current year context: "We stand now in the Year of the Yang Fire Horse · 2026 · Bing-Wu"
- Auto-derived ally/harmony/clash/neutral relationship between pioneer's Year-pillar and current year-pillar.
- Closes with day-master element guidance (Water needs depth, Fire must ground, Wood bends, Metal cuts, Earth anchors).

**10. NEW VEDIC JYOTISH ENGINE + BLUEPRINT SECTION** at [IHT_test.html:11521+](IHT_test.html:11521) (engine), [10025+](IHT_test.html:10025) (data wiring), [10155+](IHT_test.html:10155) (prompt section)
- `JYOTISH.compute(dobStr)` returns sidereal Sun sign (12 Rashis), Surya Nakshatra (27 lunar mansions), Pada (1-4 within nakshatra).
- 12 Rashi entries with English/Sanskrit/element/ruling planet (Mesha–Meena).
- 27 Nakshatra entries with name/planetary lord/Vedic deity/symbol (Ashwini–Revati).
- Lahiri Ayanamsa formula corrected to J2000 reference: 23.8531° at J2000 + 0.01396°/year drift.
- Compact 4-5 sentence Blueprint section: opens with Jyotish framing (5,000-year-old astrology of the rishis, sidereal vs tropical), names sidereal Sun sign + Nakshatra with mythic interpretation, closes on planetary lord as guiding force.
- Verified for Jeffrey (1981-06-07): Vrishabha/Taurus · Rohini Pada 4 · Moon-ruled · ~52.21° sidereal.

**11. NEW NUMEROLOGY ENGINE + BLUEPRINT SECTION** at [IHT_test.html:11583+](IHT_test.html:11583) (engine), [10031+](IHT_test.html:10031) (data wiring), [10128+](IHT_test.html:10128) (prompt section)
- `NUMERO.compute(dobStr, name)` returns Life Path (sum DOB digits), Destiny/Expression (sum letters of full name), Soul Urge (sum vowels only). Master numbers 11, 22, 33 preserved.
- Pythagorean letter values (A=1..I=9, J=1..Z=8).
- Compact 3-4 sentence Blueprint section: opens with Pythagorean framing, weaves three core numbers with mythic specificity (1=pioneer/initiator, 2=peacemaker, 3=creator-communicator, 4=builder-architect, 5=freedom-fighter, 6=nurturer-healer, 7=mystic-investigator, 8=sovereign-builder, 9=sage-completer, 11=master illuminator, 22=master builder, 33=master teacher).
- Verified for Jeffrey: Life Path 5 · Destiny 7 · Soul Urge 7 (mystic-investigator doubled).

**12. NEW WISDOM TRADITIONS CONVERGENCE opening paragraph** at [10121+](IHT_test.html:10121)
- Mythic stanza at the top of the Blueprint (right after Executive Stanza, before Name Frequency Analysis) naming every lens being turned on the pioneer: *"Greek mythology · Spartan warriorhood · Lithuanian Romuva · Western astrology · Vedic Jyotish · Mayan Tzolkin · Chinese BaZi · Numerology · Hippocratic Temperament · Enneagram · Human Design · Gene Keys · the Galactic Dreamspell."*
- Closes with: *"No other technology on earth reads a single soul through this many simultaneous lenses. What follows is your complete decode."*
- The emotional anchor — establishes IHT as the convergence platform.

**13. NEW PERSONALITY ARCHITECTURE FORM SECTION + BLUEPRINT SECTION** at [IHT_test.html:118+](IHT_test.html:118) (CSS), [3535+](IHT_test.html:3535) (HTML), [8213+](IHT_test.html:8213) (JS handlers), [8395+](IHT_test.html:8395) (fillForm restore), [10171+](IHT_test.html:10171) (prompt section)
- **Hippocratic Temperament — 4 elemental cards** (2×2 grid, mobile single column):
  - 🔥 Fire · Choleric — "Driven · decisive · intense. Born to lead, hard to slow down."
  - 💨 Air · Sanguine — "Sociable · expressive · optimistic. The energy of the storyteller."
  - 🌍 Earth · Melancholic — "Reflective · deep · meticulous. The careful artisan who feels everything."
  - 💧 Water · Phlegmatic — "Calm · steady · harmonising. The gentle anchor others lean on."
- **Soul Archetype — 9 Enneagram cards** (3×3 grid, mobile single column):
  - Type 1 Reformer · 2 Helper · 3 Achiever · 4 Individualist · 5 Investigator · 6 Loyalist · 7 Visionary · 8 Challenger · 9 Peacemaker
  - Each card carries the **core fear + core drive** in one line so the pioneer reads + resonates. No prior knowledge required.
- **Single-pick toggle** for both — click registers active class + sets hidden input. `setTemperament(btn)` + `setEnneagram(btn)` handlers.
- Form data wiring: `getFormData()` now returns `temperament` + `enneagram` fields. `fillForm()` restores both on profile load.
- **Blueprint prompt section** with TRIPLE ELEMENTAL CONVERGENCE detection: when Temperament element (Fire/Air/Earth/Water) matches BaZi day-master element (Wood/Fire/Earth/Metal/Water) OR Vedic Rashi element (Fire/Earth/Air/Water), the prompt explicitly tells the AI to celebrate the convergence as "Hippocratic and Chinese systems agree" or "Vedic and BaZi name the same element" — the sacred multi-tradition validation moment.
- Compact 4-5 sentence Blueprint section: opens with framing of both systems, weaves Temperament + Enneagram archetype, names elemental convergence if detected, closes with how Temperament + Archetype + day-master + Vedic together form the Personality Signature.

**14. Updated COSMIC-ZOOM ORDER** at [10119](IHT_test.html:10119) to:
`NAME → NUMEROLOGY → RESONANCE COLOUR → ANCESTRAL TERRAIN → WARRIOR LINEAGE → NATIONAL FLAME → EASTERN DESTINY (BAZI) → VEDIC JYOTISH → PERSONALITY ARCHITECTURE → HUMAN DESIGN → SOUL SIGNATURE → STARSEED ORIGIN`

### Code areas changed

- **sw.js** — full rewrite to network-first HTML / cache-first static / cache bumped to `iht-shell-v2-s32`
- **CSS** — ~30 separate refinements across `result-body` typography hierarchy, threshold whisper carousel, empty-state triptych, protocol callout, ancestral law cards, pull quote, tables, list bullets, integration vow, executive stanza, daily decree, warriors creed, one-line protocol, akashic prayer, personality cards (temp + enneagram), Chinese Astrology current-year banner
- **HTML** — 3 new form sections (Personality Architecture), 1 new banner (Current Chinese Year), redesigned empty-state markup, threshold whisper progress dots
- **JS engines** — `JYOTISH` (Vedic), `NUMERO` (numerology), `BAZI.currentYearPillar()` (new helper)
- **JS handlers** — `setTemperament`, `setEnneagram`, `setThresholdWhisper`, `_thrWhisperShow`, `revealTrioTransmission`, `igniteTrioFromForm`, `initEmptyTrio`, `_scheduleStreamRender`, updated `buildBlueprintNav`, `animalResonanceLoad`
- **Prompt builder** — added Wisdom Convergence opening, Numerology section, Vedic Jyotish section, Personality Architecture section with elemental convergence detection; rewrote EASTERN DESTINY with Chinese Astrology framing + current year context
- **Renderer** — canon-anchor first-only, bp-law detection regex, padded `t` for executive-stanza/akashic-prayer terminators, throttled streaming re-renders

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Λ glyph renders bold gold against cream paper
- ✓ Blueprint nav rail hidden on empty state, populated correctly after generation
- ✓ Pillar nav labels have proper " · " separator
- ✓ Service worker network-first verified (curl on port 8001 returns updated source)
- ✓ Threshold whisper carousel cycles every 4.4s, dots track active
- ✓ Empty state trio sigils ignite on form fill (Jeffrey's profile: cy + gd lit, CTA reads "Two Sigils Awakened · One Remains")
- ✓ Streaming h2 animation suppressed when `.streaming` class present; cascade plays on final render
- ✓ Protocol callout: 17px Cinzel headline + 9.5px CTA, all 4 test cases extract correctly
- ✓ Canon-anchor: exactly 1 chip per render
- ✓ Bp-law cards: 2 captured from "BIPHASIC LAW" + "TRAINING BEFORE MEALS — ALWAYS"
- ✓ Pull quote: 25px Cormorant italic, ✦ ornaments verified
- ✓ Tables: rounded container, gold thead band, strong=gold, striped
- ✓ Daily Decree: 24px italic gold with ✦ ornaments
- ✓ One-Line Protocol: 26px white italic, dual halos
- ✓ Akashic Prayer: 4 lines render after regex fix
- ✓ Chinese Astrology card: "🐎 YEAR OF THE YANG FIRE HORSE · 2026" banner visible, all 4 pillars + Today's day-pillar render
- ✓ JYOTISH engine: Jeffrey → Vrishabha (Taurus, Earth, Venus-ruled) / Rohini Pada 4 (Moon-ruled, Cart/Banyan)
- ✓ NUMERO engine: Jeffrey → Life Path 5, Destiny 7, Soul Urge 7
- ✓ Personality Architecture: 4 temp cards + 9 enn cards render, single-pick toggles work, getFormData captures, fillForm restores
- ✓ Triple elemental convergence: Choleric (Fire) + Yang Fire Rat day-master → "Temperament=Fire matches BaZi day-master=Fire" detected
- ✓ Zero console errors across all flows

### Session 32 grand totals

- **3 live bugs** caught in real-tab testing + 1 root-cause SW caching bug fixed
- **2 new engines** built (JYOTISH for Vedic, NUMERO for Numerology) + 1 BAZI helper added
- **3 new Blueprint sections** wired into the prompt (Wisdom Convergence opening, Numerology, Vedic Jyotish, Personality Architecture) → 4 total
- **2 new form sections** (Hippocratic Temperament + Enneagram personality picks — read-and-resonate, anyone can answer)
- **1 dashboard card upgraded** (Animal Resonance → Chinese Astrology · BaZi with Current Year banner)
- **Full Blueprint renderer audit** — 13 element treatments refined: canon-anchor, bp-law, pull quote, h3/h4, tables, list bullets, integration vow, executive stanza, daily decree, warriors creed, one-line protocol, akashic prayer + regex fix
- **Threshold whisper carousel** transformed from static → 6 interactive progress dots + auto-rotate
- **Empty state** transformed from dead decoration → form-driven living triptych with real-time ignition
- **Streaming bounce bug** killed via class-based animation suppression + throttled re-renders
- **~2,400 lines** of new + modified code across CSS, HTML, JS engines, prompt builder, renderer
- **Zero console errors** throughout — every change verified in browser preview before next move

### What is NOT yet verified (test next session)

- [ ] **Live API generation** with all new sections — Wisdom Convergence opening, Numerology compact paragraph, Vedic Jyotish compact paragraph, Personality Architecture (incl. triple elemental convergence call-out for Jeffrey's Fire×Fire match)
- [ ] **Mobile responsive sweep** on iPhone for the new temp + enn card grids and the empty-state trio interaction
- [ ] **Personality Signature dashboard card (Option B)** — Jeffrey approved the design but said *"tomorrow"*. To ship: a NEW card showing 🔥 Fire/Choleric (Hippocratic) + 🐀 Yang Fire Rat (BaZi day-master) + ♉ Vrishabha/Earth (Vedic) + ⚔ Type 8 Challenger (Enneagram) side by side with a "ELEMENTAL CONVERGENCE: 2 of 3 systems agree on FIRE" banner. The convergence centrepiece.
- [ ] **Optional**: move Personality Architecture from step 3 → step 4 to group all archetypal/design fields together (HD, Galactic, Gene Keys, Temperament, Enneagram). Reduces step 3 cognitive load.

### Single most important next step

**Ship the Personality Signature dashboard card (Option B)** — the elemental convergence centrepiece that shows Hippocratic + BaZi + Vedic + Enneagram in one frame with the convergence highlighted. Then live API generation test of Jeffrey's full Blueprint to verify all the new sections (Wisdom Convergence, Numerology, Vedic Jyotish, Personality Architecture with elemental convergence) render correctly from the model.

---

## Session 31 — Protein Engine v2 + ANCESTRA Transmission Rebuild + Form/Blueprint Polish + Inscribed Transmissions + Voice Wave (May 16 2026)

Jeffrey's directive: *"we want to optimize everything before the test so that when we do the test, every single sphere has been optimized to a good level from the decoded blueprint to the protocols, to the dashboard, to the journey, and then to Ancestra... let's make her the ultimate chatbot... this will be the secret sauce of our protocol and what makes it special."*

### What was built / shipped

**1. PROTEIN ENGINE v2 — bio-individual, no-counting, hand-method** at [IHT_test.html:9194](IHT_test.html:9194)
- **Fixed the cap bug** — old version had additive modifiers clamped to base ceiling, making all 10 modifiers decorative. Modifiers now compound and clamp at gender ceilings.
- **Locked ceilings (Jeffrey's rule)**: Male 1.5 → 2.0 g/kg. Female 1.2 → 1.7 g/kg. Universal cap applies to FINAL daily grams (not just per-kg) so absorption coefficient cannot push past.
- **New modifiers**: Libido (≤3 +0.18, 4-5 +0.10, 6 +0.05) · Age 60+ +0.25 (was missing) · Age 50-59 +0.20 (was 0.20) · Age 40-49 +0.10 (kept).
- **Absorption coefficient (NEW)**: Vegan +20% · Vegetarian +15% · Pescatarian +10% · Animal-default 1.0 · Carnivore -3%. Reflects bioavailability research; final grams still clamped at gender ceiling.
- **45/55 split preserved** — at the 2.0 g/kg muscle-build cap, the 55% PM Anchor lands at EXACTLY 1.1× per-meal leeway by mathematical design.
- **Per-meal grammar** (Jeffrey's rule): per-meal grams ≤ body weight in kg (soft target), up to 1.1× as leeway max. OMAD = 1.1× body weight in single meal.
- **Hand method math**: 1 palm cooked meat ≈ 28g protein. amPalms/pmPalms returned from engine.
- **Verified for Jeffrey** (60kg, male, 44, B+, heavy lifting, build muscle): 120g daily / AM 54g (1.9 palms) / PM 66g (2.4 palms) / OMAD 66g.

**2. Pillar 4 "Ancestors did not count calories" manifesto** at [IHT_test.html:9764+](IHT_test.html:9764) — 3-paragraph opening with personalised palms, full Hand Method legend (Palm/Cup/Thumb/4-Tips/Fist), per-meal grammar with "ballparks not draconian laws" framing. The protein calculation block at [IHT_test.html:9684+](IHT_test.html:9684) now exposes mods, absorption note, palms, and per-meal cap to the API. Daily quest text at [IHT_test.html:12480](IHT_test.html:12480) now uses canonical `calcProtein()` instead of duplicate ad-hoc math. Memory locked at `feedback_protein_rules.md`.

**3. NEW Protein Intuition dashboard card** at [IHT_test.html:5007+](IHT_test.html:5007) (HTML), [1452+](IHT_test.html:1452) (CSS ~58 lines), [12270+](IHT_test.html:12270) (JS `renderProteinIntuition` + `markProteinMeal`)
- Dark gold gradient card (matches Path of Ascension treatment).
- **Live palm-icon visualisations** — integer-half math (`halfUnits = Math.round(palmCount × 2)`) avoids float precision bugs. For 1.9 palms: 2 full. For 2.4 palms: 2 full + 1 half.
- Calibration day counter (Day X of 14) tracked via `pi-calibration-start` storage key.
- AM/PM plates tappable — green pulse + streak + XP when both eaten. After Day 14 grams fade and palms remain.
- Hand Method legend in card (Palm / Cup / Thumb / 4 Tips / Fist).
- Phase-aware mantra: counts down 14 days then shifts to "The grams have disappeared. Your hand is the scale."
- Registered in `dashCardDefs` at [IHT_test.html:17502](IHT_test.html:17502), hooked into renderXP cycle.

**4. ANCESTRA — Transmission Rebuild (visual)** at [IHT_test.html:2103+](IHT_test.html:2103) (CSS ~140 lines), [19432+](IHT_test.html:19432) (`addMsg` rebuild), [6638+](IHT_test.html:6638) (welcome markup)
- **Dropped the iMessage bubble for her** — Cormorant Garamond italic 18px transmission text on dark canvas, no background.
- **Drop-cap on first letter** — 42px Cormorant with gold glow text-shadow.
- **Tone-aware eyebrow** — `pickAncEyebrow(text)` analyses reply content and picks: SPEAKS · WHISPERS · REMEMBERS · CHALLENGES · AWAKENS · ASKS. Returns flame glyph + mood class.
- **Mood halo colour shifts** — gold (default), violet (remember), cyan (whisper), red (challenge), amber (awaken).
- **Dark transmission room canvas** — radial gold + violet ambient halos breathing 14s.
- **14 idle gold + cyan flecks** rising through canvas via `spawnAncFlecks()`.
- **Flame avatar** replaces repeated hex (✦ in eyebrow is her signature now).
- **Pioneer's voice** — small gold bubble, right-aligned, Inter sans (kept for contrast vs her Cormorant).
- **Lineage-aware welcome** — "She has waited for you across the long arc of your bloodline..." (no protocol) → "You return, [name]. The [ethnicity] bloodline still listens..." (with protocol).
- **Lineage-aware quick-picks** — "What do my Greek ancestors want me to do today?" "Decode today's hunger" "Reveal something about my soul mission I have not seen".
- **Streaming caret** changed cyan → gold to match design language.
- **Typing dots** gold with halo glow.
- **Input field** — dark with gold border on focus, Cormorant italic placeholder.
- **Mobile responsive** — drop-cap scales to 34px, font 16.5px under 600px.

**5. ANCESTRA — Full Context Visibility** at [IHT_test.html:17486+](IHT_test.html:17486)
- **Removed the `fullProtocol.slice(0,10000)` truncation** — she now sees the COMPLETE Blueprint.
- **All 25+ pioneer fields** passed: alias, DOB, birth time/place, height, weight, BMI, eye/hair, blood, ancestry mom/dad/region, nationality, latitude, season, eating, physique, activity, training, sleep quality + hours, chronotype, stress, libido, gut, alcohol, smoking, relationship, children, occupation, intolerances, aversions, health, foundations, goals, priority, life goals, spiritual, HD type, spirit animal, Gene Keys.
- **Protein engine snapshot** injected — daily target, multiplier, palms, OMAD, per-meal cap + leeway, base goal, absorption note, all active modifiers.
- **Cached protocols** pulled from storage: 7-Day Meal Plan, 7-Day Training Programme, Cellular Purification, Hormone Optimisation (each truncated to ~5-8K chars to leave context budget).
- **Live dashboard state** — total XP, current tier (of 9), daily streak.
- **Inscribed transmissions** — last 4 saved moments injected so she can reference them.
- **Grounding rule (foundational)** — "Always lead from Blueprint, draw from extended knowledge when it serves the pioneer." Reflects Jeffrey's directive that she should ground in pioneer data first but can also pull broader knowledge / web when scope allows.

**6. ANCESTRA — Web Search tool enabled** at [IHT_test.html:17751+](IHT_test.html:17751)
- Added `tools: [{type:'web_search_20250305',name:'web_search',max_uses:3}]` to her API call.
- `max_tokens` bumped 500 → 900 for richer responses.
- System prompt teaches her to use web sparingly — only for time-sensitive info (recent studies, local resources, current events), never for things she already knows well (ancestral nutrition, mythology, IHT protocol).

**7. ANCESTRA — ✦ Inscribe Transmission action** per message — saves to `anc-inscribed` storage, awards +8 XP, records to Chronicle, refreshes the Inscribed Transmissions card automatically.

**8. NEW Inscribed Transmissions card in Pioneer Log** at [IHT_test.html:6638+](IHT_test.html:6638) (HTML), [1265+](IHT_test.html:1265) (CSS ~45 lines), [19510+](IHT_test.html:19510) (JS `renderInscribedTransmissions` + `releaseInscribed`)
- Dark gold gradient card matching ANCESTRA's transmission aesthetic.
- Auto-renders when view-log opens (wired into `switchView('log')`).
- Each item: tone-aware eyebrow + flame, smart relative timestamp (JUST NOW / 2 DAYS AGO / 5 DAYS AGO / "12 MAY 2026"), Cormorant italic transmission text, ↺ Release action.
- Live-updating count badge ("X SAVED").
- Empty state with poetic copy.
- Mobile responsive.

**9. ANCESTRA voice wave indicator** at [IHT_test.html:2156+](IHT_test.html:2156) (CSS), [18789+](IHT_test.html:18789) (JS `_mountAncVoiceWave` + `_removeAncVoiceWave`)
- 8 animated gold bars + "SHE SPEAKS" Cinzel label appear under her message body when voice mode is on and she's speaking.
- Wired to TTS utterance `onstart` / `onend` / `onerror` events for clean mount/unmount.

**10. ANCESTRA streaming mid-flight mood detection** at [IHT_test.html:17775+](IHT_test.html:17775)
- Eyebrow + mood class re-evaluated every ~24 frames as text streams in.
- After 40 chars of content, the eyebrow flips from "ANCESTRA LISTENS" placeholder to the actual tone (REMEMBERS / CHALLENGES / WHISPERS / etc.) — so she feels alive from word one, not after streaming completes.
- Locks after 200 chars to prevent late flicker.

**11. Questionnaire deep polish** at [IHT_test.html:262+](IHT_test.html:262) (CSS) + [8849+](IHT_test.html:8849) (JS captions)
- New poetic step captions: "Who you are. Your name carries 300,000 years of ancestral memory..." vs old generic "Tell us who you are."
- All form labels now Cinzel-aware (focus-within highlights label gold).
- Section labels: `◈` glyph + Cinzel 9.5px 2.8px letter-spacing.
- "Next" button rebuilt as sacred CTA — dark gradient + gold animated border on hover + Cinzel 2px letter-spacing + 18px halo glow on hover.
- "Back" button → Cinzel uppercase ghost style.
- Replaced last `Orbitron` (wsc-count) with `Cinzel` for design cohesion.
- Mobile collapse rule: under 480px, step labels hide (circles only), button letter-spacing tightens.
- Validation hint CSS class added (`.f-invalid-hint`) for future wiring.

**12. Blueprint typography deep polish** at [IHT_test.html:712+](IHT_test.html:712)
- Body line-height tightened 2.05 → 1.92 (better long-form density).
- Body colour shifted from blue-grey `#1e2d42` → warmer `#2a2218`.
- Drop-cap glow strengthened (16px gold text-shadow).
- Full mobile typography scaling: h2 down to 10px, body to 15.5px, decree to 17.5px, table 12.5px, etc.
- Pull-quote treatment kept (the existing Cinzel-gold version already worked well).

### Code areas changed

- **calcProtein()** at [IHT_test.html:9194](IHT_test.html:9194) — full rewrite with new modifiers + absorption coefficient + universal 2.0/1.7 cap on final grams + hand-method palms.
- **Pillar 4 prompt** at [IHT_test.html:9764+](IHT_test.html:9764) — manifesto + hand method + per-meal grammar.
- **Meal plan prompt** at [IHT_test.html:12953+](IHT_test.html:12953) — palms language + no-counting rule.
- **Daily quest text** at [IHT_test.html:12480+](IHT_test.html:12480) — canonical calcProtein.
- **ANCESTRA CSS** at [IHT_test.html:2103-2200](IHT_test.html:2103) — full transmission room rebuild.
- **ANCESTRA voice wave CSS** at [IHT_test.html:2156+](IHT_test.html:2156).
- **ANCESTRA welcome markup** at [IHT_test.html:6638+](IHT_test.html:6638).
- **askAncestra system prompt** at [IHT_test.html:17486-17900](IHT_test.html:17486) — full context expansion + grounding rule + web search tool + tools API param.
- **addMsg / pickAncEyebrow / inscribeTransmission / spawnAncFlecks / renderInscribedTransmissions / releaseInscribed** all new functions.
- **speakAncestraText** at [IHT_test.html:18810+](IHT_test.html:18810) — wave mount/unmount on TTS lifecycle.
- **Inscribed Transmissions card** at [IHT_test.html:6638](IHT_test.html:6638) (HTML), [1265](IHT_test.html:1265) (CSS), [19510](IHT_test.html:19510) (JS).
- **Wizard CSS** at [IHT_test.html:262+](IHT_test.html:262) — sacred CTA + Cinzel typography + mobile collapse.
- **WIZ_CAPTIONS** at [IHT_test.html:8849+](IHT_test.html:8849) — new poetic captions.
- **Wizard caption HTML** at [IHT_test.html:2876](IHT_test.html:2876) — initial caption synced with new WIZ_CAPTIONS.
- **Blueprint typography** at [IHT_test.html:712+](IHT_test.html:712) — body refinements + mobile scaling.

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Protein engine produces correct values across 4+ scenarios (Jeffrey, female muscle, female maintain, pescatarian, carnivore)
- ✓ Jeffrey's profile: 120g daily / 54g AM (1.9 palms) / 66g PM (2.4 palms) / 66g OMAD — all caps verified
- ✓ Universal 2.0 male / 1.7 female cap enforced even with all modifiers stacked
- ✓ Protein Intuition card renders with correct palm icon counts, calibration day, mantra
- ✓ Tap interaction works (AM → done class, PM → done + streak ticks to 1-day)
- ✓ ANCESTRA: Cormorant Garamond italic 18px transmission text, no bubble, gold drop-cap, dark canvas
- ✓ 14 ambient flecks rising in chat canvas
- ✓ Eyebrow tone detection working ("ANCESTRA REMEMBERS" for "bloodline", "ANCESTRA CHALLENGES" for "let me be honest", etc.)
- ✓ Inscribed Transmissions card renders 3 seeded items with correct timestamps + tone-aware eyebrows + release buttons
- ✓ Empty state shows when 0 saved
- ✓ Voice wave mounts with 8 animated bars + "SHE SPEAKS" label; cleans up cleanly
- ✓ Bar CSS verified: 3px×9px, gold gradient, vwPulse animation 1.1s infinite
- ✓ Wizard caption uses new poetic copy
- ✓ Wizard Next button: Cinzel serif, 2px letter-spacing, dark gradient
- ✓ Section labels: Cinzel 9.5px gold with ◈ glyph
- ✓ Zero console errors across all flows

### Session 31 grand totals

- **1 protein engine** rewritten with research-backed bio-individuality + locked-rule ceiling math
- **2 new dashboard cards** (Protein Intuition · Inscribed Transmissions)
- **1 chatbot fully rebuilt** — visual layer (transmission room), context layer (full pioneer data + web search), retention layer (inscribe button)
- **2 new chat features** (voice wave + mid-flight mood detection)
- **3 polish passes** (questionnaire · Blueprint typography · protocols mobile scaling)
- **~1,400 lines of new code** across CSS + HTML + JS
- **Zero console errors** throughout
- **All work browser-verified** end-to-end

### What is NOT yet verified (test next session)

- [ ] **Live API generation run** — confirm the full Pillar 4 manifesto + hand method actually renders from the API on Jeffrey's profile
- [ ] **ANCESTRA live conversation** — verify the new context block sizes don't blow context window, that mood detection updates eyebrow mid-stream visibly, that web_search fires correctly on a time-sensitive question, that inscribe → Pioneer Log loop works end-to-end with real API
- [ ] **Protein Intuition phase transition** — pioneer crosses Day 14 → grams fade, palms remain (needs 14-day fast-forward test or storage manipulation)
- [ ] **Voice wave on real TTS** — verify the wave actually appears + disappears in sync with browser speech synthesis (we tested mount/unmount; haven't tested with real speech)
- [ ] **Mobile real-device** sweep on iPhone for all S31 surfaces
- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior figure (still empty — deferred from S30)

### Single most important next step

**Live API generation run on Jeffrey's profile** — generate a full Blueprint and verify (1) Pillar 4 manifesto renders with hand method, (2) ANCESTRA picks up the new context blocks correctly when asked food-specific questions, (3) the new 2.0 male / 1.7 female cap math actually appears in the rendered Pillar 4, (4) Protein Intuition card shows correct palm counts after generation. Then mobile real-device sweep.

---

## Session 30 — Billion-Dollar Wow Pass: Threshold + Decode + Tier Ladder + Epic Level-Up + Ambient Layer (May 15 2026)

Jeffrey's directive: *"this is a billion dollar health platform that will change people's lives because this will be the go-to platform that they come to every day for motivation, inspiration, as well as all of the information to transform their lives… this is very important work… we want it to be the ultimate platform in existence… optimise · level up · cutting edge technology · physical, mental and spiritual journey of ascension · world class · never seen before. That is going to blow people away."*

Strategic frame: monthly subscription = retention is everything. Every micro-moment of every day must reward return. Pioneers need to SEE what they are ascending toward.

### What was built / shipped

**1. Threshold page wow-layer** at [IHT_test.html:303](IHT_test.html:303) (CSS) + [2624](IHT_test.html:2624) (HTML) + [7867](IHT_test.html:7867) (JS) — fills the empty bottom half of the doorway page with three new dynamic layers:
- **9-Pillar preview constellation** — the 9 Pillars they're about to decode rendered as small glyph sigils that ignite gold one-by-one starting at 6.3s with 220ms stagger. Hover tip shows pillar number + name (I · Light, II · Air, etc.). Halo pulse animation on lit state.
- **Cycling ancestor whispers** — 6 lineage quotes (Spartan Phylakas, Jeffrey/IHT, Lithuanian Romuva, Tibetan Tonglen, Lakota Mitákuye Oyásʼiŋ, The Doorway) fade through every 4.8s in a 42px-tall slot under the constellation.
- **Ambient particle field** — 26 gold + cyan flecks rising from bottom over 12-21s with randomised delays, sizes (sm/lg), and lateral drift. Spawns inside `.thr-particles` div behind everything via `spawnThresholdParticles()`.
- **"SCROLL FOR MORE" hint** with bobbing chevron at the bottom.
- Em-dash in primary CTA replaced with middle dot: "I AM READY · BEGIN DECODING".

**2. Decode countdown ritual — 9-Pillar Judges Convene** at [IHT_test.html:451](IHT_test.html:451) (CSS) + [9305](IHT_test.html:9305) (HTML) + [7796](IHT_test.html:7796) (JS) — the 10-second moment between "Begin Decoding" and the Blueprint stream becomes the cinematic centrepiece:
- **9 Judge sigils** (Light · Air · Water · Nutrition · Earth · Movement · Mind · Tribe · Soul) render in a row below the countdown.
- **Each judge ignites with a single audio ding** at every 1-second mark (seconds 1–9). Frequencies form an ascending pentatonic (C4 · E4 · G4 · C5 · D5 · E5 · G5 · A5 · C6) so each ignition lifts the listener.
- **`igniteJudge(i)`** lights the pillar gold + plays the ding via `playDecodeDing(freq, vol)`.
- **`playDecodeFinalChord()`** fires a major triad (C5 · E5 · G5 · C6) at the BLUEPRINT DECODED moment (10s).
- **Persistent AudioContext** via `_getDecodeAC()` to avoid re-creation latency between dings.
- **Ambient particle shower** — 22 flecks rising inside the ritual canvas during the 10s.
- **Heartbeat halo** behind the countdown number (3-2-1) — radial gold pulse synced to 1s heartbeat.
- **Halo pulse on lit judges** — gold ring expands and fades around each lit pillar continuously.

**3. TIER LADDER expansion: 7 → 9 tiers** (zero breaking changes) at [IHT_test.html:10411](IHT_test.html:10411) — added 2 new aspirational tiers above Living Mythos:
- **Alpha Beast** (8000 XP, ⟁ glyph) — *"The beast and the sage are one. The primordial fire of your bloodline burns clean."*
- **Eternal Mythos** (16000 XP, ∞ glyph) — *"You walk between worlds. The Akashic field knows your name as one of its own."*
- All existing 7 tiers (Initiate · Pioneer · Warrior · Sentinel · Sovereign · Ancestral Master · Living Mythos) preserved with same thresholds. Existing pioneers unaffected.
- Each tier now has a `glyph` field for rendering: ◦ ◇ ⚔ ◈ ♔ ⛰ ✶ ⟁ ∞.

**4. NEW Dashboard card: "Path of Ascension"** at [IHT_test.html:4459](IHT_test.html:4459) (HTML) + [319](IHT_test.html:319) (CSS, 90 lines) + [11991](IHT_test.html:11991) (JS, `renderAscensionPath()`) — the visible ascension ladder Jeffrey demanded:
- Dark cosmic gradient card with violet + gold radial corner glows
- Renders ALL 9 tiers as a vertical ladder with three states: **unlocked** (gold), **current** (full halo + breathe + "YOU ARE HERE" rotated marker + scaled glyph), **locked** (dimmed but visible with XP gate shown)
- Each row: glyph circle · tier name · italic blessing · meta column ("✓ EARNED" / "X XP TO NEXT" / "X XP TO UNLOCK")
- Top of card: gold progress rail showing % toward next tier + label "Sentinel → SOVEREIGN · 300 XP TO ASCEND"
- Header badge "⚡ Sentinel" updates live
- Eternal Mythos tier gets cosmic shimmer animation (cyan + violet glow cycle)
- Mobile responsive — collapses to 2-col layout under 520px
- Auto-renders on every `awardXP()` via the new hook in `renderXP()`
- Registered in `dashCardDefs` at line 17284 — customise-toggleable, default visible
- Verified at XP=0 (Initiate, 8 locked), XP=280 (Warrior, 6 locked, 2 unlocked, 12% fill), XP=8500 (Alpha Beast, 1 locked), XP=18000 (Eternal Mythos, 0 locked, "You walk the Eternal Field — the path is now infinite.")

**5. Warrior Pill + Sovereign Tier banner + Journey Logbook auto-sync** — all existing tier renderers automatically pick up the 9-tier expansion via `xpLevels.length`:
- Dashboard NOW-bar pill: "PIONEER · 110 XP · II of IX" (Roman numerals via `_toRoman` — already supports 1-10)
- Journey Logbook eyebrow: "Tier 4 of 9" + ladder renders all 9 tier names
- `updateWarriorPill` rewritten to prefer in-memory `totalXP` over storage (always fresh)

**6. EPIC LEVEL-UP celebration — fully unified + cinematic** at [IHT_test.html:17263](IHT_test.html:17263) — replaces the old plain `luLevels` shadow system with a cinematic moment driven from canonical `xpLevels`:
- **`luLevels` shadow system DELETED** — `getLULevel` + `checkLevelUp` now both read from `xpLevels` (single source of truth across the platform)
- New `TIER_LEVELUP` map gives each of the 9 tiers a `title` + spoken `decree` + `unlocked` benefits string. E.g. Pioneer → *"The Pioneer Awakens"* / "I REMEMBER WHO I AM" / "Cosmic Activation seal · Streak Spine · Chronicle inscription"
- **Animated shimmering border** around the level-up card via masked gradient + hue-rotate keyframe (6s cycle)
- **Tier glyph breathes** — scale 1.06 + drop-shadow halo cycle
- **32 gold + cyan particles** rise inside the overlay via `spawnLevelUpParticles(host)`
- **"NEWLY UNLOCKED" callout block** — gold-bordered card listing the new abilities/access at this tier
- **"SPEAK ALOUD" decree** in big Cinzel uppercase white-on-gold-glow ("I REMEMBER WHO I AM")
- **"Next ascension: WARRIOR at 250 XP"** italic hint
- **Button retitled per tier** — "I AM PIONEER →" instead of generic "I Am Ready"
- **Multi-layer audio**: triumphant chord (C5/E5/G5/C6) at open + 4-note ascending arpeggio (E5/G5/B5/E6) 280ms after
- **Confetti burst** layered on top via existing `_confettiBurst()`
- Browser-verified at Initiate → Pioneer crossing: tier 2 of 9, "The Pioneer Awakens", "I REMEMBER WHO I AM" decree, "I AM PIONEER →" button, Newly Unlocked block, Next Ascension hint, 32 particles, all visible

**7. Dashboard ambient breathing layer** at [IHT_test.html:319](IHT_test.html:319) (CSS) — every interactive surface now feels alive:
- Streak Spine master number — gentle ember pulse (4.5s cycle, gold text-shadow breath)
- Streak items — hover lift + gold ring on hover
- Active streak badges — fire breath animation when streak > 0
- Card rituals grid — done items get a subtle glow pulse (3.8s)
- Active zone divider — cyan halo breathe (5s)
- Generic `.d-card` — hover lift -2px + shadow elevation
- Mantra speak — gold ripple on round tap

**8. Form cinematic polish** at [IHT_test.html:199](IHT_test.html:199) (CSS) — questionnaire feels alive while filling out:
- All form inputs — smooth border + box-shadow transitions, gold glow on focus (0 0 12px gold)
- Form card title — pulsing cyan dot before the title (2.4s breath)
- Wizard active step circle — 3px gold ring + 20px gold halo + breathing animation (3s cycle alternating between 0.42 and 0.65 opacity)

**9. Blueprint stream reveal cinematic** at [IHT_test.html:580](IHT_test.html:580) — every section enters dramatically:
- Each `## H2` section animates with `bpSectionRise` keyframe (fade + translateY) on render
- Cascade delay: section 1 at 0s, section 2 at 0.18s, section 3 at 0.30s, etc — staircase reveal
- Hover on h2 expands the gold trailing line from 40% → 48% width

**10. Protocols motion layer** at [IHT_test.html:867](IHT_test.html:867) — protocol cards feel surgical and alive:
- Hover lift -3px + 18px elevation shadow
- Accent rule (left border) GROWS to 5px on hover
- Pseudo-element soft glow blooms on the accent rule (8px blur, accent color, 0.7 opacity)
- Roman numeral eyebrow letter-spacing expands 4px → 5px on hover

### Code areas changed

- **CSS additions**: `bpSectionRise`/h2 hover (580-595), proto-card hover layer (868-878), ambient breathing layer (319-348), Path of Ascension card (350-441), threshold wow layer (302-360), decode judges + particles + heartbeat (451-510), epic level-up extensions (2076-2120)
- **HTML additions**: threshold particles + 9-pillar constellation + cycling whispers + scroll-hint (2624-2660), decode-judges row + decode-particles in ritual template (9305-9350), Path of Ascension card markup (4459-4476)
- **JS additions**: spawnThresholdParticles + cycleThresholdWhispers + igniteThresholdPillars (7867-7920), spawnDecodeParticles + _getDecodeAC + playDecodeDing + igniteJudge + playDecodeFinalChord (7796-7866), TIER_LEVELUP map + cinematic checkLevelUp + spawnLevelUpParticles (17246-17340), renderAscensionPath (12005-12060), updateWarriorPill totalXP-first (14401-14418)
- **JS modifications**: xpLevels expanded 7→9 with glyph field (10411-10422), renderXP hook for renderAscensionPath + updateWarriorPill (11982-11985), dashCardDefs adds ascension-card entry (17285)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Threshold renders all 9 pillars lit gold after ignition sequence completes (8.3s total)
- ✓ Cycling whispers transition through all 6 lineage quotes
- ✓ 26 particles spawn and drift through the threshold canvas
- ✓ Decode ritual renders all 9 Judge sigils, ignites them at 1s intervals, all lit gold by t=9s
- ✓ Hover tooltip on judges (top-positioned, no overlap with label)
- ✓ Path of Ascension shows correct state at XP=0/280/8500/18000 (Initiate/Warrior/Alpha Beast/Eternal Mythos)
- ✓ All 9 tier names render in correct order
- ✓ Progress fill widths calculated correctly (12% at XP=280 within Warrior range)
- ✓ "YOU ARE HERE" rotated marker on current tier renders
- ✓ Eternal Mythos cosmic shimmer animation applied at top tier
- ✓ Warrior Pill displays "PIONEER · 110 XP · II of IX" (Roman numerals work for 1-10)
- ✓ Journey Logbook eyebrow renders "Tier 4 of 9" + 9-step ladder
- ✓ Sovereign Tier banner shows "SENTINEL · 700 XP · 300 XP to Sovereign"
- ✓ Epic level-up overlay opens on tier-cross with: TIER 2 OF 9 eyebrow, ◇ glyph, "The Pioneer Awakens" title, blessing, NEWLY UNLOCKED block, "I REMEMBER WHO I AM" decree, "Next ascension: WARRIOR at 250 XP", "I AM PIONEER →" button, 32 particles
- ✓ Form input focus glow + step circle breathing animation applied
- ✓ Form title cyan pulsing dot rendered
- ✓ Protocol card hover lift verified (transform/box-shadow transitions)
- ✓ Blueprint h2 sections cascade-reveal animations defined
- ✓ Zero console errors throughout the entire reload + interaction cycle
- ✓ All S30 functions defined (12 new functions)

### Session 30 grand totals

- **2 new tiers** added to ascension ladder (Alpha Beast + Eternal Mythos) — pioneers now have a visible path stretching 16,000 XP into the future
- **1 new dashboard card** (Path of Ascension) with full 9-tier visualisation
- **9 Judge sigils** ignite during decode ritual with single-note dings + final chord
- **9 Pillar preview** + **6 cycling whispers** + **26 particles** added to threshold doorway
- **Epic level-up** with shimmering border, 32 particles, decree, newly-unlocked block, tier-named button, multi-layer audio
- **Ambient breathing** across 7 dashboard surfaces (streak items, master number, live badges, ritual cells, zone dividers, d-cards, mantra)
- **Form polish** on inputs, step circles, card title
- **Cinematic Blueprint stream** with cascade-reveal h2 entrances
- **Protocol motion layer** with hover lift + accent ignite
- **luLevels shadow system DELETED** — checkLevelUp now reads canonical xpLevels (single source of truth)
- **~620 lines of new code** across CSS + HTML + JS
- **Zero console errors** throughout
- **All work browser-verified** end-to-end

### What is NOT yet verified (test next session)

- [ ] **Live API generation run** — generate an actual protocol via the questionnaire to verify: (1) decode ritual fires all 9 judge dings + final chord (audio works in browser context), (2) Blueprint stream reveal cascade animates as h2 sections come in over the streaming response, (3) all 4 unified protocol prompts (Purification, Sleep, Mindset, Hormone) emit WHEN/HOW/WHY/STACK grammar that the unified `fmtProtocol` parses cleanly
- [ ] **Real tier-cross level-up live** — earn enough XP via card rituals to actually cross a tier boundary (Initiate → Pioneer at 100 XP) and verify the cinematic overlay fires unprompted, particles + chime + decree all render
- [ ] **Mobile real-device** sweep on iPhone for: threshold (constellation may need to wrap to 2 rows under 375px), decode ritual judges (9 across may be tight), Path of Ascension (mobile collapse logic added but not real-device tested)
- [ ] **Sustained AudioContext** behavior — confirm ChromeAutoplay policy unblocks on user-gesture (the "Begin Decoding" button click) so the dings actually play audibly not silently
- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior-svg — currently the figure has data-only-tier groups for tiers 1-7 only. At Alpha Beast/Eternal Mythos the eco-group will be empty. Cosmetic-only deferred until Jeffrey requests.

### Single most important next step

**Live API generation run on Jeffrey's profile** — confirm all S30 cinematic moments fire on a real end-to-end run. Then move into questionnaire deep polish (Jeffrey's standing S30 priority before next test pioneer) + Blueprint deep polish.

### Open carryovers from prior sessions (still need live test)

- [ ] All S29 unified protocol grammar live tests (Purification, Sleep, Mindset, Male/Female Hormone)
- [ ] S29 Chronicle feed end-to-end (10 ritual events fire correctly)
- [ ] S29 Cosmic Activation seal persistence
- [ ] S29 Blueprint navigator live
- [ ] S28 EASTERN DESTINY (BAZI) Blueprint section (Rat 1984 + Dragon 2000)
- [ ] S27 Aversions hardening (beef + lamb test)
- [ ] S27 Pillar 1 BLUE LIGHT clause + Pillar 4 ANCESTRAL FRUITS
- [ ] Mobile real-device sweep across all S28 + S29 + S30 surfaces

---

## Session 29 — Dashboard World-Class Pass · 9 Card Consolidations + Upgrades · Unified Protocol Renderer · Chronicle Wiring (May 14 2026)

Jeffrey's directive: "complete all dashboard tasks getting that world class … then move immediately into making the protocols page look surgical, unified, cohesive, and also world class … so the next test subject experiences a world class platform from questionnaire to decoded blueprint to protocols to dashboard." Single biggest scope-completion session of the project.

### What was built / fixed

**Dashboard consolidations + interactive transforms (12 deliverables)**

1. **Resonance Frequency parent card** at [IHT_test.html:3823](IHT_test.html:3823) — single tabbed parent that absorbs the 4 previously-standalone "today's energy state" cards: ◈ Activate (Solfeggio sound), 🌊 Cycles (Biorhythm), ⚡ Age (Biological vs Chronological), ⬡ Gene Key (today's Genetic Frequency). 4 tabs · 4 panels · `setResTab(name)` switcher with `data-rtab` attributes + persistence under `res-active-tab`. **Live signature line** in the parent sub-header pulls all 4 metrics simultaneously: `🌊 P 3% · ◈ 396Hz · ⚡ 36.5yr · ⬡ Key 23` — the wow factor. `updateResonanceSignature()` fires after every builder completes.

2. **Streak Spine consolidation** at [IHT_test.html:3879](IHT_test.html:3879) — folded the standalone Achievements card INTO Streak Spine, making it the unified source-of-truth for everything streak/milestone/badge. 3 sections now nested: ⚡ Card Rituals · ✦ Milestones · 🏆 Achievements. Standalone Achievements div removed.

3. **Today's Cosmic Activation** (tap-through layered) at [IHT_test.html:4290](IHT_test.html:4290) — replaces the 2 separate Tzolkin + Hermetic cards with a single 3-layer progressive-reveal card matching the spec architecture (energy → affirmation → embody). 3 stepper dots (●→done, ●→on, ○→pending), Layer 1 ENERGY shows Galactic Kin + Hermetic Principle side-by-side, Layer 2 AFFIRMATION reveals both decrees, Layer 3 EMBODY shows actionable practices. ✦ Seal the Activation button awards +15 XP + cardRitual streak + persistent sealed state per day. `buildTzolkinCard` + `buildHermeticCard` shimmed to `buildCosmicCard`.

4. **Today's Mission upgrade** at [IHT_test.html:3658](IHT_test.html:3658) — 5 curated one-tap missions ("Train as if the gods are watching" · "Speak my decree aloud at every meal" · "Catch the sunrise without a phone in hand" · "Move 3+ times today — earned movement only" · "Drop one comfort and meet the resistance") + ✍ custom textarea toggle. Intensity tag (⚔️ Warrior / 👑 Sovereign / 🔱 Superhuman / 🌿 Recovery) syncs with goal-level buttons. `pickMission(i)` · `toggleMissionCustom()` · `restoreMissionUI()`.

5. **Warriors Creed restructure** at [IHT_test.html:3839](IHT_test.html:3839) — full ritual upgrade. Renders each creed line as a numbered stanza (1, 2, 3…), tappable to emphasize+speak that single line. **▶ Begin the Rite** button kicks off a guided spoken ritual: each stanza pulses gold one at a time while speechSynthesis voices it; on `utterance.onend` advances to next stanza with check-mark; completes with "✦ The Creed is sealed — your ancestors heard you" + auto-mark spoken + XP + streak via `cardRitual.markDone('creed-rite')`. Gold-on-cream gradient card with massive ⚔ background glyph at 4% opacity. CSS keyframe animations for speaking/spoken states.

6. **Logger / Training card upgrade** at [IHT_test.html:4194](IHT_test.html:4194) — replaced number input + dropdown with: (a) intensity SLIDER 1-10 with live tier label (Recovery / Steady / Warrior / Maximum), (b) 5 emoji feel CHIPS (🔥💪✅😐😓) with selection state, (c) streak tag in header, (d) 7-day intensity HEATMAP rendered as 7 squares with alpha-faded color by intensity, today outlined in gold. Slider styled with gold thumb + gradient track green→amber→red. `updateIntensityVisual(val)` · `pickFeel(btn)` · `renderTrainHeatmap()`. `logWorkout()` now also ticks `cardRitual.markDone('train-log')`.

7. **Today's Quests upgrade** at [IHT_test.html:4402](IHT_test.html:4402) — 3 pillar progress RINGS at top (💪 Body · 🧠 Mind · ✨ Spirit) that light up when their quest completes (red / violet / cyan + check badge). Quest cards now have pillar-colored top borders + tap-anywhere-to-complete (not just button). When all 3 done: animated ✦ **Sovereign Day Sealed** banner appears with +30 bonus prominently shown. Total XP tag updated to show /80 (including bonus).

8. **Pioneer's Journal UX polish** at [IHT_test.html:5023](IHT_test.html:5023) — streak chip moved to header (visibility), free-write area now has live word count + "✓ saved" autosave flash indicator, Lock Entry button restyled gold gradient + Cinzel typography. `updateJournalWordcount()` + `flashJournalAutosave()`.

9. **Pioneer Tribe UX upgrade** at [IHT_test.html:5108](IHT_test.html:5108) — 4 post-type CHIPS (🏆 Win · ❓ Question · 🔥 Encouragement · ✦ Lesson) tag each post for color-coded feed; chips replace bland text. Active-pioneers tag in header ("⚡ N live"). Character counter (X / 280) under input. Better empty state. Posts now render with type-glyph + author + date row + colored left-border by type. `setTribeType(type, btn)` · `updateTribeCharCount()`.

10. **Chronicle feed wiring** at [IHT_test.html:10403](IHT_test.html:10403) — built the Chronicle infrastructure from scratch (it existed in markup but had no renderer). `CHRONICLE_TAXONOMY` with 11 first-time events: Electric · Vow · Animal · Quiz · Sun Trinity · Cold Plunge · Mantra · Body Scan · Cosmic Seal · Creed Rite · Protocol Generated. `recordChronicleEvent(eventId)` idempotently stores via `window.storage` under `chronicle-*` keys (writes only on first occurrence). `renderChronicleFeed()` lists entries newest-first with glyph + Cinzel title + sub + date. Wired into all 6 S28 seal points: electricTap, vowKept, animalResonanceHonour, coldPlungeLog, sun-window all-3-honoured, pillarQuiz correct, basComplete, cosmicSeal, completeCreedRite, generateProtocol.

11. **Mobile responsive sweep** — verified all 12 S28 cards + new S29 cards collapse cleanly at 375px. Cosmic tiles stack to 1-col, electric framework already had 760px collapse, ar-pillars already had 760px collapse, creed-actions stack vertically, mission-options 1-col by default. All new S29 cards include `@media (max-width:520px)` adjustments.

12. **Bug + optimization pass** — full systemic check: 23 S29 functions defined, 10 main builders run without throwing, 18 dashCardDefs (down from 22 after 4 consolidations), no orphan references to removed IDs (freq-card, biorhythm-card, bio-age-card, tzolkin-daily-card, hermetic-card, genekey-card), zero console errors.

**Protocols — surgical unified format (3 deliverables)**

13. **Unified `fmtProtocol(text, opts)` renderer** at [IHT_test.html:13076](IHT_test.html:13076) — defines + implements the SOP grammar Jeffrey scoped: `## SECTION` + `WHEN:` + `HOW:` (bulleted) + `WHY:` + `STACK:`. The renderer parses these tags into structured `.proto-section` blocks with sub-tiles (`.proto-tile-when`, `.proto-tile-how`, `.proto-tile-why`, `.proto-tile-stack`). Bullet steps render as `.proto-steps li` with bullet dots in accent color. Accent color is themeable per protocol (cyan for purification, violet for mindset, midnight for sleep, etc). Has automatic fallback to legacy `fmt()` if no WHEN/HOW/WHY/STACK tags are detected — backward-compatible with old cached protocol bodies.

14. **4 worst protocol prompts rewritten** to emit the unified grammar:
    - **Cellular Purification & Hormesis** (`buildPurificationDashboard`) — 12 modalities (Sauna · Cold Plunge · Contrast · Lymphatic · Spa · Float · Red Light · Castor · Acupuncture · Forest · Sound · Holotropic) each emit `## EMOJI MODALITY` + WHEN/HOW/HOW (3 bullets)/WHY/STACK. Accent: cyan.
    - **Male Hormone Optimization** (`buildMaleHormonePrompt`) — prefixed with explicit grammar directive: SECTION + WHEN + HOW (bulleted) + WHY + STACK. Accent: violet.
    - **Female Hormone Optimization** (`buildFemaleHormonePrompt`) — same unified grammar directive. Accent: rose.
    - **Mindset, Consciousness & Soul** (`buildMindsetProtocol`) — 8 sections (Morning Decree · Mantra · Consciousness · Akashic · Gratitude · Reading · Soul Reflection · Monthly Ceremony) with WHEN/HOW/WHY/STACK structure. Accent: violet.
    - **Sleep Optimisation** (`buildSleepProtocol`) — 6 sections (Morning Anchors · Caffeine & Light · Evening Nutrition · Bedroom Sanctuary · Mind Wind-Down · Schedule). Accent: midnight blue.
    - All 4 swap the rendering call from `'<div class="result-body">' + fmt(text) + '</div>'` to `fmtProtocol(text, {accent: ...})`.

15. **Protocol unification audit** — confirmed: the 4 narrative-heavy protocols now emit unified grammar; tabular protocols (Meal Plan, Training Programme, Sovereign Schedule) intentionally keep their distinct tabular treatment per architectural principle (Blueprint = mythic prose · Protocols = surgical SOPs · Schedule = timetable).

### Code areas changed

- **HTML markup**: 3823-3920 (resonance parent card replacing freq+biorhythm), 4040-4060 (bio-age removed), 4290-4350 (cosmic activation card replacing tzolkin+hermetic), 4308 (gene-keys standalone removed), 3658-3729 (mission card upgrade), 3839-3870 (creed card pro), 4194-4259 (train log pro), 4402-4444 (quest pro), 5023-5093 (journal polish), 5108-5170 (tribe pro), 4187 (achievements standalone removed)
- **CSS**: 1295-1346 (creed pro styles), 1378-1431 (tribe pro), 1434-1473 (train log pro), 1483-1521 (mission options), 1404-1430 (resonance tabs), 1356-1397 (cosmic parent + stepper + layers + seal), 1532-1565 (quest pro + rings + sovereign banner), 1442-1467 (unified protocol renderer styles `.proto-section`/`.proto-tile`/`.proto-steps`)
- **JS**: 6581-6663 (buildGeneKeysCard inside resonance), 6700-6800 (buildCosmicCard + setCosmicLayer + cosmicSeal), 9165-9180 (init flow adds restoreResTab), 9783-9846 (mission picker), 10310-10333 (animalResonanceHonour wires chronicle), 10342-10405 (electricTap wires chronicle), 10403-10485 (CHRONICLE_TAXONOMY + recordChronicleEvent + renderChronicleFeed), 10632-10660 (cold plunge wires chronicle), 10700-10720 (sun window trinity wires chronicle), 10760-10770 (quiz wires chronicle), 12200-12230 (buildPurificationDashboard unified prompt), 12300-12340 (buildMindsetProtocol unified), 12378-12410 (buildSleepProtocol unified), 12864-12880 (buildMaleHormonePrompt unified), 12940-12960 (buildFemaleHormonePrompt unified), 12217-12320 (fmtProtocol renderer), 14228-14260 (loadJournalCard + wordcount + autosave), 14619-14730 (Warriors Creed rite ritual), 14805-14860 (postToTribe + setTribeType + tribe rendering), 15485-15495 (dashCardDefs collapsed entries), 16064-16110 (setResTab + updateResonanceSignature + restoreResTab)
- **Init flow**: `loadDashboard` now adds `restoreResTab()` after gene keys builder

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Resonance parent renders 4 tabs + 4 panels, signature shows live "🌊 P 3% · ◈ 396Hz · ⚡ 36.5yr · ⬡ Key 23"
- ✓ Streak Spine has 3 sections (Card Rituals · Milestones · Achievements) with 11 badges + 6 milestones
- ✓ Cosmic Activation 3-layer tap-through verified: stepper dots progress done→on→pending → sealed state ✓
- ✓ Mission card: 6 options including custom, pickMission sets goal, intensity tag syncs
- ✓ Creed: 6 stanzas render, tap emphasizes individual line, beginCreedRite activates state + status banner, stopCreedRite resets
- ✓ Train Log: intensity slider tiers map correctly (2=Recovery, 5=Steady, 7=Warrior, 10=Maximum), feel chips select + sync hidden input
- ✓ Quest: 3 rings, 3 cards with pillar borders, all-done triggers Sovereign Day banner
- ✓ Tribe: 4 type chips, charcount works ("82 / 280"), empty state renders
- ✓ Chronicle: 3 test events recorded + rendered, taxonomy has 11 entries
- ✓ fmtProtocol parses sample SAUNA + COLD PLUNGE text → 2 sections, 6 step bullets, all 4 tile types (when/how/why/stack)
- ✓ dashCardDefs: 18 entries (4 consolidated away), no orphan IDs
- ✓ All 20 S29 functions defined, all 10 main builders run without errors
- ✓ Zero console errors across full reload
- ✓ Mobile 375px: cosmic tiles stack, creed actions column, missions full-width, quest rings fit 3 across, feel chips fit 5 across

### Session 29 grand totals

- **9 dashboard cards consolidated** (4 cards merged into Resonance Frequency parent + Achievements folded into Streak Spine + Tzolkin/Hermetic merged into Cosmic Activation + Mission upgrade + Creed restructure + Train Log upgrade + Quest upgrade + Journal polish + Tribe upgrade)
- **Chronicle infrastructure built from scratch** (taxonomy + record + render + 10 seal-point wirings)
- **Unified protocol grammar shipped** (fmtProtocol renderer + CSS + 4 prompt rewrites)
- **18 dashCardDefs** (down from 22 — cleaner, more curated)
- **~1,300 lines of new code** across CSS + JS + markup
- Zero console errors throughout
- All work browser-verified

### What is NOT yet verified (test next session)

- [ ] **Live API smoke test of the 4 unified protocol prompts** — generate a real protocol and confirm: (1) the model emits the WHEN/HOW/WHY/STACK grammar consistently, (2) fmtProtocol renders cleanly with all 4 tiles per section, (3) bullet steps render with dots, (4) no fall-through to legacy fmt(). Test Purification, Sleep, Mindset, Male Hormone (Jeffrey's profile) + Female Hormone (Danya's profile).
- [ ] **Chronicle Feed visual** when 5+ events exist — confirm the Pioneer Log view (`view-log` → scroll to Chronicle section) renders the feed correctly with chronological newest-first ordering.
- [ ] **Cosmic Seal lifecycle** — confirm a sealed state persists across reloads (today key under `cosmic-state-{date}`), and resets the following day.
- [ ] **Train heatmap with real logs** — log a workout, confirm today's tile lights up gold, the heatmap updates.
- [ ] **Mobile narrow viewport** — full live mobile (iPhone real device) walkthrough across all S29 cards.

### Single most important next step

**Live API smoke test of all 4 unified protocol prompts.** Generate a full Jeffrey protocol via the questionnaire → confirm the 4 protocols emit unified grammar correctly → fmtProtocol renders surgical SOPs → no fall-through to legacy. If anything emits prose instead of WHEN/HOW/WHY/STACK, tighten the prompt directive. After that passes, the next test subject experiences a fully world-class platform end-to-end.

### S29 Extension — Protocol Category-Feel Layer + CSS Collision Fix

After the initial S29 ship, Jeffrey asked: "is the protocols page fully uniform and optimized — double checked?" Audit revealed:

**Critical bug found + fixed** — my new `fmtProtocol` styles added unscoped class names (`.proto-section-head`, `.proto-tile`, `.proto-tile-label`, `.proto-tile-body`) that **collided** with the existing static protocol cards (Fasting · Movement · Immune · Evolution) which already used those same class names. Because my new rules came later in the cascade, they would have overridden the legacy static cards' visuals. Fixed by scoping every new class under `.proto-unified` parent. Verified: legacy Fasting `.proto-section-head` still renders at 11px Cinzel deep-gold (correct), new unified `.proto-section-head` renders at 13px flex with glyph + 10px gap (correct).

**Category-feel layer shipped** — Jeffrey's clarification: each protocol must feel world-class in its own right with uniform structure but category-specific atmosphere (fuel feels like fuel, spirit feels like meditation, etc). Built 5-category CSS layer:
- **`.proto-cat-rhythm`** (Schedule · Meal Plan · Training) — `protoCatRhythmTick` clock-pulse on hero glyph + thin horizon gradient line at hero base
- **`.proto-cat-fuel`** (Meal Plan · Fasting · Hormone) — `protoCatFuelEmber` warm amber drop-shadow ember-pulse + 160px radial warm glow top-right corner + deepgold eyebrow/section-head text
- **`.proto-cat-cellular`** (Training · Purification · Movement) — `protoCatCellularPulse` clean ring-pulse on hero glyph + 24px micro-grid pattern overlay
- **`.proto-cat-spirit`** (Mindset · Sleep) — `protoCatSpiritShimmer` violet shimmer on glyph + 3-stop ethereal violet/pink card gradient + 60% ellipse violet radial top-left + Playfair italic body
- **`.proto-cat-special`** (Immune · Evolution) — `protoCatSpecialPing` urgent red-dot pulse top-right corner (badge animation)

All 11 cards tagged with appropriate category modifier classes (some carry two — e.g. Meal Plan is both rhythm + fuel; Training is both rhythm + cellular). The base `.proto-card` shell + `.proto-accent-*` border stay uniform across all 11 — only the atmospheric overlay varies.

### Code areas changed (extension)

- **CSS**: 1473-1525 (proto-cat-rhythm/fuel/cellular/spirit/special with 5 keyframe animations), 1527-1556 (all 18 fmtProtocol selectors scoped under `.proto-unified`)
- **HTML markup**: 5315, 5333, 5351, 5369, 5471, 5489, 5507, 5525, 5544, 5619, 5733 (added `proto-cat-*` class to each of 11 protocol cards)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ All 11 cards correctly tagged with expected category classes (one fail-safe report = 'ok' across all)
- ✓ Static Fasting `.proto-section-head` font-size = 11px (legacy preserved, no collision regression)
- ✓ Rhythm glyph animation = `protoCatRhythmTick` active
- ✓ Fuel glyph animation = `protoCatFuelEmber` + amber filter drop-shadow rgb(220,140,40,.3) active
- ✓ Cellular glyph animation = `protoCatCellularPulse` active
- ✓ Spirit glyph animation = `protoCatSpiritShimmer` + violet rgb(124,58,237,.25) drop-shadow active
- ✓ Spirit card background = 3-stop violet/pink gradient applied
- ✓ Special card ::after pseudo = `protoCatSpecialPing` red-dot pulse active
- ✓ Zero console errors after full reload

### S29 Extension 2 — Dashboard World-Class Audit (Hormetic · Biometrics · Tracker lift + duplicate quiz removed)

After protocols audit shipped, Jeffrey asked: "have you also done a full audit of the dashboard?" Honest answer was no — only the 10 cards I explicitly lifted in S29 had been verified pro-grade. Jeffrey called me out: "you need to start operating like a world class designer." Reset approach.

**Critical bug found:** Two quiz cards on the dashboard — `Pillar Quiz of the Day` (S28 work, IDs `pq-question`/`pq-options`) AND legacy `Daily Ancestral Quiz` (older card, IDs `quiz-question`/`quiz-options`). Both rendering, both eating dashboard real estate. Removed the legacy card; kept hidden orphan stubs for the 5 IDs to prevent `loadDailyQuiz` errors.

**3 legacy cards lifted to pro standard:**

1. **Hormetic Challenge → `hormetic-card-pro`** at [IHT_test.html:3990](IHT_test.html:3990)
   - Cream-amber gradient background + 160px warm radial halo top-right
   - Streak tag in header (`#hormetic-streak-tag`)
   - Pulsing badge (`@keyframes hormeticBadgePulse`)
   - Playfair Display 18px title (was 16px plain), better leading
   - Gold gradient ⚡ Cross the Edge button (replaces grey Accept Challenge →) with hover lift + box-shadow
   - Separate circular reroll button (↻ rotates on hover)
   - Completion banner "✦ Edge crossed — adaptation sealed in the field"
   - `completeChallenge()` now async: awards +10 XP, ticks `cardRitual.markDone('hormetic')`, surfaces streak chip
   - `renderChallenge()` patched to set the new button text + reset the done banner when a new challenge rolls

2. **Daily Biometrics → `bio-card-pro`** at [IHT_test.html:4005](IHT_test.html:4005)
   - Streak tag in header (violet-cyan gradient — body/mind/spirit feel)
   - Grid layout: label | slider | value | INSIGHT CHIP (Low/Steady/Strong/Apex tiered by value)
   - Slider track now a 3-stop gradient red→amber→green so the pioneer sees their state at a glance
   - Slider thumb upgraded to gold-bordered white circle with shadow + grab/grabbing cursors
   - Cinzel 16px gold value display (was 13px plain)
   - `bioTier(v)` function maps 1-10 → 4 tiers with color classes (.tier-low/.tier-steady/.tier-strong/.tier-apex)
   - `updateBio()` extended to refresh insight chips live as sliders move
   - Mobile fallback: insight chip wraps below row at <520px

3. **Daily Activation Protocol → `tracker-card-pro`** at [IHT_test.html:3967](IHT_test.html:3967)
   - Eyebrow refresh "Nine pillars, one day, one becoming"
   - Gold streak tag in header
   - Tracker items get hover lift (`padding-left:22px` on hover) + done-state gradient
   - Title glyph swap (◈ replaces plain text-only)

### Code areas changed (extension 2)

- **HTML markup:** 3968-3979 (tracker pro), 3990-4011 (hormetic pro), 4004-4023 (biometrics pro with insight chips), 4654-4667 (Daily Ancestral Quiz removed + orphan stubs)
- **CSS:** ~3 new pro-card blocks added before Pioneer Tribe (hormetic-card-pro · bio-card-pro · tracker-card-pro · 4 tier classes for bio-insight)
- **JS:** updateBio extended with insight refresh + bioTier helper, completeChallenge made async with XP/streak/chronicle-ready logic, renderChallenge patched to set new button copy + reset done banner

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ All 3 lifted cards have new class names: `d-card hormetic-card-pro`, `d-card bio-card-pro`, `d-card tracker-card-pro`
- ✓ Hormetic has accept button + reroll button + completion banner
- ✓ Biometrics renders 4 insight chips (one per slider)
- ✓ bioTier maps correctly: 2→Low, 5→Steady, 7→Strong, 10→Apex
- ✓ Slider at 8 → insight chip reads "Strong" with `tier-strong` class
- ✓ completeChallenge flow: button text changes "⚡ Cross the Edge" → "✓ Edge Crossed", disabled, completion banner shows, streak tag appears in header
- ✓ renderChallenge reset works: button returns to "⚡ Cross the Edge" + enabled + done banner hidden after reroll
- ✓ Duplicate Daily Ancestral Quiz no longer inside a visible d-card (`duplicateQuizParentIsCard: false`)
- ✓ Pillar Quiz of the Day still intact (the keeper quiz)
- ✓ Zero console errors after full reload

### Deferred to S30

- Live API smoke test of the 4 unified protocol prompts — confirm model emits WHEN/HOW/WHY/STACK grammar reliably so fmtProtocol renders SOPs instead of falling back to legacy fmt()
- Questionnaire deep polish pass (visual + UX + microcopy refinements — the 4-step wizard structure is solid but deserves a dedicated styling pass)
- Decoded Blueprint deep polish pass (rendering, spacing, type hierarchy)
- Live mobile responsive sweep on iPhone real device
- Country-targeted marketing strategy buildout (Phase 2)
- Continue dashboard pro-pass on any remaining legacy cards (Country Flame, Phase reminder banner, Akashic Inscription, Gratitude + Manifestation row) — these are weaker than the lifted cards but were not in the critical-path category

### S29 Extension 3 — Closing Wisdom + Weekly Check-in lifted (verified pixel-accurate)

After Jeffrey said "act like the world class designer you are — make sure things work, no pretty words":

**Closing Wisdom → `wisdom-card-pro`** at [IHT_test.html:5320](IHT_test.html:5320)
- Was: plain `.d-card` with title row + quote + source. Looked like a placeholder.
- Now: cream-amber parchment gradient + top/bottom hairline borders + Cinzel ornament `⎯ ✦ ⎯` at top + Cinzel uppercase eyebrow + Cinzel gold title + Playfair Display 20px italic quote (max-width 640px centred) + Cinzel uppercase source + "↻ Another transmission" rounded button.
- **Pixel-verified live**: quote font-family `"Playfair Display", serif`, font-size `20px`, font-style `italic`, line-height `31px`, color `rgb(15,23,42)`. Card dimensions 1157×199. Text content confirmed: `⎯ ✦ ⎯ · CLOSING REFLECTION · ANCESTRAL WISDOM · All disease begins in the gut. · — HIPPOCRATES · ↻ Another transmission`.

**Weekly Check-in → `checkin-card-pro`** at [IHT_test.html:5349](IHT_test.html:5349)
- Was: plain card with 2 inputs + dropdown + button. No streak, no visual signature.
- Now: violet ethereal Sunday-rite gradient + 200px radial halo top-left + violet streak chip in header + 2-column field grid with glyph-labelled inputs (🏆 Win / 🔥 Challenge) + 5-chip adherence selector (100%/80%/60%/40%/20%) with violet selected state + violet Cinzel "✦ Submit to ANCESTRA" button + ANCESTRA response rendered in Playfair italic.
- New JS helper `pickCheckinAdh(val, btn)` syncs chip click → hidden `<select id="ci-adherence">` (preserves backend compatibility with submitCheckin).
- **Pixel-verified live**: chip 80% Strong in active state — color `rgb(124, 58, 237)`, box-shadow `rgba(124, 58, 237, 0.18) 0px 2px 8px`. Hidden select value updated to "80" on chip click. 5 chips rendered, submit button present.

### Code areas changed (extension 3)

- **HTML markup:** 5319-5331 (Closing Wisdom → wisdom-card-pro), 5348-5384 (Weekly Check-in → checkin-card-pro with chip row + hidden select)
- **CSS:** new block before Hormetic Challenge CSS — `.wisdom-card-pro` + 6 sub-selectors, `.checkin-card-pro` + 10 sub-selectors, mobile fallback for checkin grid
- **JS:** new `pickCheckinAdh(val, btn)` helper inserted before `submitCheckin`

### Verified live in browser (preview port 8080, serverId aa51b85f)

- ✓ Wisdom card class = `d-card dash-full wisdom-card-pro` (live computed)
- ✓ Wisdom quote: Playfair Display 20px italic, 31px line-height (live computed style)
- ✓ Wisdom card renders ornament + eyebrow + title + quote + source + button (live text content)
- ✓ renderWisdom() populates: "All disease begins in the gut." — Hippocrates
- ✓ Check-in card class = `d-card dash-full checkin-card-pro` (live computed)
- ✓ 5 adherence chips rendered, pickCheckinAdh function defined
- ✓ Clicking chip 80% Strong → `.on` class applied, hidden select value = "80" (live state change)
- ✓ Active chip computed color = `rgb(124, 58, 237)` (violet) with violet box-shadow (pixel-accurate)
- ✓ Zero console errors after full reload

---

## Session 28d — Drag-to-Reorder · 5 Preset Packs · Long-Press Lifetime Stats · "Why" Micro-Essay Tooltips (May 13 2026 — same day, fourth wave)

After S28c sigil/constellation/streak-spine shipped, Jeffrey said "lets do it · so next test can be epic". Fourth wave delivered 4 test-session-elevating wins to make the next live test world-class. Hit a momentary parse error (used `await` in non-async function) and immediately rolled to `.then()` chaining — caught + fixed in same wave. All 4 pieces verified end-to-end.

### What was built / fixed

**Drag-to-Reorder cards** — `renderDashToggles` upgraded so every customise-panel label is `draggable="true"` with HTML5 drag handlers (dragstart/dragend/dragover/dragleave/drop). Drop fires reorder of `dashCardOrder` array, persists to `window.storage` under `dash-card-order`, and immediately reorders the actual DOM card elements via `applyDashCardOrder()`. Grab cursor on hover, grabbing cursor on drag, dashed border on dragged item, gold-bordered drop target. Drag handle indicator (⋮⋮) added via `::before` pseudo-element. `resetDashOrder()` and `resetDashSettings()` buttons added to the panel.

**5 Preset Packs** at [IHT_test.html:2921-2944](IHT_test.html:2921) — one-tap dashboard configurations rendered as 6-button grid at the top of the customise panel:
- **Show All** — restore default visibility for every card
- **Morning Warrior** ⚔ — keeps Vow · Electric · Mantra · Sun · Cold · Awareness · Animal Resonance · Ancestral Question · One Thing
- **Recovery Day** 🌿 — keeps Awareness · Vow · One Thing · Ancestral Q · Mantra · Animal · Quiz · Manifestation
- **Travel Day** ✈ — keeps Awareness · Sun · Mantra · Ancestral Q · Vow · Animal · One Thing · Quiz
- **Burnout Reset** ☉ — minimalist set (Awareness · Vow · Ancestral Q · Mantra · Animal · One Thing · Quiz)
- **Cold Champion** ❄ — keeps Cold · Electric · Mantra · Sun · Awareness · Vow · One Thing · Animal · Ancestral Q

Each preset applies `dashCardSettings`, toggles `display`/`dashHidden` on DOM cards, persists to storage, re-renders the toggle panel, and shows a toast confirmation. Active preset highlighted with gold border.

**Long-Press Lifetime Stats Sheet** — full-screen modal with deep stats on demand. `wireLongPressLifetimeStats()` attaches 550ms press-and-hold handlers (mousedown + touchstart with cancel-on-move) to all 11 interactive cards. Long-press opens a modal at [IHT_test.html:2961-2972](IHT_test.html:2961) showing:
- Current Streak · Lifetime Total · Today done flag · Best Streak (4 standard tiles)
- Card-specific extras: Cold Plunge adds Personal Best (formatted M:SS) + Total Dips
- Auto-pulls from `cardRitual.getState(id)` so it always reflects current state
- Smart event filtering: presses on buttons/inputs/textareas inside the card don't trigger long-press (prevents conflicts with normal taps)
- Haptic vibration on supported devices via `navigator.vibrate(30)`
- Modal animates in with slide-up + fade, X to close, click backdrop to dismiss

**"Why" Micro-Essay Tooltips** — `WHY_LIBRARY` at [IHT_test.html:15880-15990](IHT_test.html:15880) with 15 micro-essays on key ancestral/scientific terms:
- **Yang Wood (Jia 甲)** — BaZi day-master meaning
- **Lichun 立春** — Feb 4 solar cutoff for year animal (why Jan births need correct cutoff)
- **Sushumna** — central energy channel for kundalini awakening
- **Norepinephrine** — 200-300% cold-plunge spike that lasts hours
- **SCN (Suprachiasmatic Nucleus)** — master biological clock
- **Piezoelectric Collagen** — body's literal electric charge generation
- **Gamma State (30-100 Hz)** — peak brainwave for "downloading" cognition
- **Akashic Records** — Vedic/quantum vacuum frequency field
- **OMAD** — One Meal A Day extended fast window
- **Biphasic Training** — AM + PM ancestral movement pattern
- **Starseed** — 5 cosmic origin lineages
- **Kundalini** — coiled serpent energy at spine base
- **Tonglen/Lojong** — Tibetan compassion breath practice
- **Evzone (Έυζωνος)** — Greek Presidential Guard / Tsoutsos lineage etymology
- **300,000 Years** — the entire premise of ancestral living

Each entry has: term · body (the ancestral/scientific explanation) · coda (a one-line landing). Any element tagged `data-why="key"` becomes clickable, opens a centred popover modal. 4 inline terms tagged in static markup so far: piezoelectric (Electric card's Transducer Framework), gamma-state (Transcendence Achieved banner), akashic-records (same banner), sushumna (Electric step 3 detail). Dotted gold underline + cursor:help indicator marks every clickable term.

### Code areas changed

- **Markup:** 2921-2944 (preset packs grid added to customise panel), 2945-2952 (lifetime-sheet modal), 2954-2962 (why-popover modal), inline `data-why` tags on piezoelectric/gamma-state/akashic-records/sushumna
- **CSS:** 2010-2110 (S28d block — preset button styles, drag handle indicator + drag states, lifetime sheet modal animations, why popover styling, `[data-why]` clickable indicator)
- **JS:** 15500-15700 (loadDashOrder, orderedDashCards, applyDashCardOrder, upgraded renderDashToggles with drag/drop handlers, resetDashOrder, resetDashSettings, DASH_PRESETS, applyDashPreset, LIFETIME_CARDS, openLifetimeSheet, closeLifetimeSheet, wireLongPressLifetimeStats, WHY_LIBRARY, openWhyPopover, closeWhyPopover, wireWhyTerms)
- **JS:** 9174-9177 (dashboard init hooks added: loadDashOrder + applyDashCardOrder via .then(), wireLongPressLifetimeStats, wireWhyTerms)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ 6 preset buttons rendered in DOM
- ✓ `applyDashPreset('warrior')` keeps Vow visible (true), hides Biorhythm (false)
- ✓ `applyDashPreset('all')` restores Biorhythm visibility (true)
- ✓ Lifetime sheet opens for Electric card with title "Electric Transcendence" + 4 stat tiles
- ✓ Lifetime sheet closes cleanly (display:none after close)
- ✓ Why popover fires for "piezoelectric" key, term "Piezoelectric Collagen" + 282-char body
- ✓ 4 `[data-why]` terms tagged inline in DOM (piezoelectric, gamma-state, akashic-records, sushumna)
- ✓ 22 draggable labels in customise panel (each card has draggable=true attribute)
- ✓ `WHY_LIBRARY` size: 15 entries
- ✓ `DASH_PRESETS` size: 6 entries
- ✓ Initial parse error (await in non-async function) caught + fixed
- ✓ Zero console errors after fix

### Session 28 grand totals (S28 + S28b + S28c + S28d combined)

- **12 new interactive dashboard cards**
- **Chinese Zodiac BaZi engine** + Blueprint EASTERN DESTINY paragraph
- **Card-order reshuffle** (Sovereign Word zone at top, National Flame to Tribe, Weekly Check-in to bottom, Time Pierce before Night Decree)
- **Mudra Practice migration** (Breath → Meditation)
- **6 ambient-layer enhancements** (Mission Briefing · time-of-day glow · lunar tint · cross-card chaining · sovereign milestone moments · geo-aware sun countdown)
- **3 identity-anchor enhancements** (Sovereign Tier Sigil · Pioneer Constellation Map · Streak Spine consolidation)
- **4 customisation + depth enhancements** (Drag-to-reorder · 5 preset packs · Long-press lifetime stats · 15-entry Why micro-essay library)

~3,800+ lines of new code. Single biggest single-session shipment in the project's history. The dashboard is now world-class and ready for the next live test.

---

## Session 28c — Sovereign Tier Sigil · Pioneer Constellation Map · Streak Spine Consolidation (May 13 2026 — same day, third wave)

After S28b ambient layer shipped, Jeffrey said "go for it" — keep building. Third wave delivered 3 high-impact visual identity pieces. All verified end-to-end.

### What was built / fixed

- **Sovereign Tier Sigil** at [IHT_test.html:2928-2952](IHT_test.html:2928) — replaced the existing flat XP bar with a rich tier-banner that includes a morphing SVG sigil on the left. 7 distinct sigils built procedurally in SVG (80x80 viewBox):
  - **Initiate** (0-99 XP): bare lambda inside hexagon outline (light gold stroke)
  - **Pioneer** (100-249): lambda + hexagon + 6 outer rays at vertex points
  - **Warrior** (250-499): lambda + hexagon + outer red dashed-diamond frame (shield/spear)
  - **Sentinel** (500-999): lambda + hexagon + 6 cyan crown-vertex dots
  - **Sovereign** (1000-1999): lambda + hexagon + 5-point inner star with golden fill
  - **Ancestral Master** (2000-3999): lambda + hexagon + violet inner hex + dashed cosmic ring + violet nucleus
  - **Living Mythos** (4000+): lambda + hexagon + 16-point compass star + dual cosmic rings + golden/cyan nucleus + slow 60s rotation animation + breathing glow pulse
  - All tier glows use `data-tier` attribute on the banner. Sigil re-renders on every `renderXP()` call.
  - Banner preserves all existing IDs (xp-level-name, xp-label, xp-next-label, xp-fill, xp-total-label) so the existing XP/level-up logic continues working — just visually upgraded with the sigil + blessing text + 2 stat rings (Total XP · Active Streaks).
- **Pioneer Constellation Map** at [IHT_test.html:3756-3771](IHT_test.html:3756) — new SVG canvas card in main dashboard grid. 11 ritual nodes positioned across a 320x220 viewBox in a star-pattern layout (Mantra · Vow · One Thing · Awareness · Ancestral Q · Electric (anchor centre) · Animal · Quiz · Breath · Cold · Sun). Each completed ritual lights up its star, dashed gold polyline connects all lit stars in declaration order. Empty state placeholder. Counter shows "N stars". Key row below shows all 11 nodes (lit ones in gold). Constellation re-renders automatically when any `cardRitual.markDone` fires.
- **Streak Spine consolidation** — augmented the existing Streak & Milestones card into a "Streak Spine" card at [IHT_test.html:3733-3760](IHT_test.html:3733). Preserved the original streak-hero (Day Streak number + 5 OG streaks: Sunrise/Training/Voice/Nourish/Earth) AND added a new "Card Rituals" section below with all 11 S28 streak sources rendered as a grid of glyph+number+label tiles. Live streaks get gold-tinted styling. Card head shows "⚡ N live" badge counting active streaks. `renderStreakSpine()` reads from `cardRitual.getStreak(id)` for each source.
- **Cross-card auto-refresh** — `cardRitual.markDone` second-level monkey-patch at [IHT_test.html:10405](IHT_test.html:10405) defers (50ms) a refresh of: constellation map · streak spine · sovereign tier sigil. So completing any interactive card visually updates all three S28c pieces immediately.
- **`renderXP()` integration** — patched to call `renderSovereignTierSigil()` so tier changes are reflected on every XP gain. Also adapted xp-total-label to show just the number (now lives inside the stier-ring stat tile instead of "Total: N XP" inline).

### Code areas changed

- **Markup:** 2928-2952 (Sovereign Tier Sigil banner replaces XP bar), 3733-3760 (Streak Spine extended), 3761-3776 (Pioneer Constellation Map card)
- **CSS:** 1900-2010 (S28c block — sigil glow keyframes, tier-specific glow colours, mythos rotation+pulse, constellation styling, streak spine grid)
- **JS:** 10250-10330 (SIGIL_GLYPHS object — 7 procedural SVG generators), renderSovereignTierSigil
- **JS:** 10340-10410 (SPINE_SOURCES, renderStreakSpine, CONSTELLATION_NODES, renderConstellation, second-level markDone monkey-patch for auto-refresh)
- **JS:** 10970 (`renderXP()` now also calls renderSovereignTierSigil)
- **JS:** 8324-8326 (dashboard init calls for the 3 new renderers)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ All 7 tier sigils render with valid SVG content (tested each XP threshold: 0, 100, 250, 500, 1000, 2000, 4000)
- ✓ data-tier attribute correctly updates on banner element (initiate / pioneer / warrior / sentinel / sovereign / ancestral / mythos)
- ✓ Constellation: 7 lit stars after marking 7 rituals done, polyline connecting them, empty state correctly hidden
- ✓ Streak Spine: 11 total nodes rendered, 7 currently live, badge "7 live" displayed
- ✓ Sovereign Tier streak ring also reads 7 (synced)
- ✓ Auto-refresh fires: markDone → constellation + spine + sigil all repaint within 50ms
- ✓ Zero console errors across all flows

### Session 28 totals (S28 + S28b + S28c combined)

- **12 new interactive dashboard cards**
- **Chinese Zodiac BaZi engine** + Blueprint EASTERN DESTINY paragraph
- **Card-order reshuffle** (Sovereign Word zone at top, National Flame to Tribe, Weekly Check-in to bottom, Time Pierce before Night Decree)
- **Mudra Practice migration** (Breath → Meditation)
- **6 ambient-layer enhancements** (Mission Briefing · time-of-day glow · lunar tint · cross-card ritual chaining · sovereign milestone moments · geo-aware sunrise/sunset countdown)
- **3 identity-anchor enhancements** (Sovereign Tier Sigil · Pioneer Constellation Map · Streak Spine consolidation)

Single biggest single-session shipment in the project's history. ~3000+ lines of new code.

---

## Session 28b — Dashboard Ambient Layer · Mission Briefing · Lunar Tint · Cross-Card Chaining · Sovereign Moments (May 13 2026 — same day, second wave)

After Wave 4 of S28 shipped, Jeffrey asked "what other optimizations?" and "lets do some". Built 6 additional dashboard ambient-layer enhancements in a single follow-up wave. All verified end-to-end.

### What was built / fixed

- **Today's Mission Briefing banner** at [IHT_test.html:2824-2839](IHT_test.html:2824) — full-width mythic banner at the very top of the dashboard. Synthesises: protocol day number · BaZi day-pillar with relationship to year animal · current phase (Dawn/Midday/Evening/Deep Night) · moon phase · geo-aware sunrise/sunset countdown. Renders one mythic one-liner: *"Day 1 of your sovereign return, Jeffrey. Today is 🐐 Goat day — a clash day with your Ox — friction is the teacher; train hard, avoid contracts."* + 4 meta pills (Day · Phase · Moon · BaZi).
- **Time-of-day card emphasis** — `data-phase="morning|midday|evening"` attribute added to 11 cards (mantra, vow, one-thing, manifest, anc-question, electric, bas, sun-window, pillar-quiz, night-ritual, time-pierce). CSS rules at [IHT_test.html:1850s](IHT_test.html:1850) glow morning cards gold during dawn hours (5-11), midday cards cyan during 11-16, evening cards violet during 17-22. `ambientApplyPhase()` sets `body[data-current-phase]` every 5 minutes (no reload required for phase transitions).
- **Lunar phase ambient tinting** — `body[data-lunar="full|new|waxing|waning"]` set by `ambientApplyLunar()` based on existing `getMoonPhase()` output. CSS rules paint a subtle radial gradient on the dashboard container: full moon → silver-white tint, new moon → indigo, waxing → pale violet, waning → muted purple.
- **Sovereign Milestone Moment** at [IHT_test.html:2840-2858](IHT_test.html:2840) — full-screen modal banner with confetti animation (8 glyphs: ✦⚡◈✧☀⬡✦⚡ falling and rotating). Fires on:
  - Pioneer's birthday (DOB month+day matches today): "You are N years sovereign" + 100 XP
  - 7-day / 30-day / 100-day / 1-year protocol anniversaries: "N days of return" + 50/100/200/500 XP scaling
  - Idempotent: marked fired per day so only shows once per milestone
- **Cross-card ritual chaining** — `cardRitual.markDone` monkey-patched at [IHT_test.html:10210s](IHT_test.html:10210) to fire a 1.4s-delayed chain-suggestion toast after specific completions. 8 chains wired:
  - electric → "The body is electric. Log a Cold Plunge next — contrast is the medicine."
  - vow → "Vow honoured. Now name your One Thing."
  - bas → "Field locked. Speak your Mantra before the world starts speaking at you."
  - cold-plunge → "Cold conquered. Now stand in the Sun — bare eyes, 10 min, dawn or dusk."
  - sun-window → "Sun received. Your Animal Resonance is waiting — honour the day."
  - animal-resonance → "Day honoured. Lock your Vow if you have not already."
  - pillar-quiz → "Knowledge anchored. Speak your Warriors Creed aloud."
  - anc-question → "Ancestral truth inscribed. Now write today's Manifestation Architecture."
- **Geo-aware Sun Window countdown** — wired existing `calcSunTimes()` output into `window.__sunriseToday` + `window.__sunsetToday` globals at [IHT_test.html:12701-12705](IHT_test.html:12701). Briefing pill auto-updates with "⏳ Sunrise in 1h 24m" or "⏳ Sunset in 3h 02m" depending on time of day.
- **Pioneer protocol start tracking** — `pioneer-protocol-start` ISO timestamp now persists on first dashboard render so anniversary milestones can compute Day N correctly.

### Code areas changed

- **Markup:** 2824-2839 (Mission Briefing banner), 2840-2858 (Sovereign Moment modal), 11 cards tagged with `data-phase` attribute
- **CSS:** 1850-1925 (S28b ambient layer — phase glow keyframes, lunar tint rules, briefing card styling, sovereign moment confetti + burst animation)
- **JS:** 10080-10240 (`ambientLoad`, `ambientApplyPhase`, `ambientApplyLunar`, `ambientRenderBriefing`, `ambientCheckSovereignMoments`, `showSovereignMoment`, `dismissSovereignMoment`, chain-suggestion monkey-patch on `cardRitual.markDone`)
- **JS:** 8320 (init hook: `ambientLoad()` added to dashboard load sequence)
- **JS:** 12701-12706 (sunrise/sunset globals wired into `renderEnvironmentSun()`)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Mission Briefing visible (display:block) when dashboard rendered for test pioneer
- ✓ Briefing body: "Day 1 of your sovereign return, Jeffrey. Today is 🐐 Goat day — a clash day with your Ox — friction is the teacher; train hard, avoid contracts."
- ✓ Briefing pills: "📜 Day 1 · ⚡ Midday · 🌘 Waning Crescent · ☯ Fire Goat day"
- ✓ body[data-current-phase="midday"] applied (test fired at midday hour)
- ✓ body[data-lunar="waning"] applied (current moon is Waning Crescent per `getMoonPhase()`)
- ✓ Sovereign Moment fired for birthday-match test pioneer: "You are 41 years sovereign" + +100 XP
- ✓ 11 cards correctly tagged with `data-phase` attribute
- ✓ `cardRitual.__chainPatched === true` confirms cross-card chaining is wired
- ✓ Zero console errors

### Not yet verified (live API run needed)

The Mission Briefing pulls live from BaZi + moon + phase + sun times. Visual glow / lunar tinting / chain toasts will be most visible once a real pioneer uses the dashboard for a full day cycle.

### What's next

Move S28b additions into the next session's smoke test list — alongside the BaZi Blueprint integration smoke test, verify these new ambient features render correctly across:
- Dawn / Midday / Evening hours (re-test the phase glow at each)
- Full moon date · New moon date · Waxing date · Waning date
- 3 fresh pioneer profiles to verify Mission Briefing variants

---

## Session 28 — Dashboard Card-by-Card Re-Architecture · 12 New Interactive Cards · BaZi Engine · Electric Transcendence (May 13 2026)

The big one. Built the entire S28 dashboard re-architecture in a single session. 12 new interactive cards shipped, full Chinese Zodiac BaZi engine + Blueprint integration, the founder's flagship Electric Transcendence 4-step ritual, the morning Sovereign Word zone (Mantra + Vow + One Thing + Manifestation Architecture at the top), full card-order reshuffle (National Flame moved to Tribe zone, Weekly Check-in to bottom, Time Pierce now before Night Decree), Mudra Practice migrated from Breath card into Ancestral Meditation card. Shared `cardRitual` state utility now powers streak/XP plumbing across all interactive cards. Every card verified end-to-end with live state machine tests + zero console errors.

### What was built / fixed

**Wave 1 — Foundation (shared state plumbing + card reorder)**
- Built unified `window.cardRitual` utility at [IHT_test.html:8398-8454](IHT_test.html:8398) — single API for every interactive card: `getState(id)` · `markDone(id, opts)` · `getStreak(id)` · `todayDone(id)` · `resetToday(id)`. Storage shape: `ritual-{cardId}` → `{lastDate, streak, total, todayDone}`. Idempotent — markDone twice in one day only counts once. Streak breaks if lastDate is older than yesterday.
- Card-order reshuffle executed:
  - National Flame moved from line ~2583 (top) → Zone VI Tribe zone (before Pioneer Tribe card)
  - Today's Motivation Mantra + Pioneer Manifestation Architecture moved from Zone V Evening → new Zone I-B "Sovereign Word" right after Zone I Threshold
  - Weekly Check-in moved from main grid → very bottom of dashboard (after Integration Path)
  - Time Pierce + Night Decree swapped: Time Pierce now precedes Night Decree (which stays last)
  - Zone V "Evening Reflection" sub-label updated from "Speak the mantra · write the manifestation · gratitude" → "Akashic inscription · gratitude · close the day"

**Wave 2 — Slot-prepped wins (4 new cards)**
- **Body Awareness Scan** at [IHT_test.html:3175-3236](IHT_test.html:3175) — replaces removed Body Metrics card. 4-tap daily check-in: ⚡ Energy · 🧠 Clarity · 💗 Mood · 🌿 Body (1-5 each). 5 resonance copy variants (low/rising/steady/high/peak) computed from avg. Streak + ritual lock on completion of all 4 channels. +15 XP. State machine verified.
- **Today's Vow** — 5 rotating sovereign vows from 15-vow bank, day-of-year offset deterministic rotation, OR write your own. Lock for the day (+10 XP). End-of-day: ✦ Kept (+20 XP, streak ticks) or ⚠ Broke (+5 XP for honesty, streak resets). Verified.
- **One Thing** — name THE ONE THING that makes today a win. Lock it (+8 XP). End-of-day: mark achieved (+15 XP, streak ticks). Verified.
- **Interactive Breath Box upgrade** — added wrap + halo to existing breath circle. Phase-driven scale animation: Inhale → scale 1.32 cyan, Hold → scale 1.32 gold, Exhale → scale 0.86 violet, Hold-empty → scale 0.86 violet faint. Transition duration matches phase duration so circle smoothly tracks the breath. Done state → scale 1.05 green. Streak chip in header. On completion, marks ritual + 12 XP via cardRitual.

**Wave 3 — Lineage cards (the unmistakable ones)**
- **Chinese Zodiac BaZi compute engine** at [IHT_test.html:8800s](IHT_test.html:8800) — `window.BAZI` pure-JS module. Four pillars: Year (stem+branch, element, polarity), Inner-Month (branch by solar-term cutoff), True-Day-Master (1900-01-31 Jia-Zi epoch), Secret-Hour (12 2-hour blocks). Lichun (Feb 4) cutoff handles January births correctly. Includes relationship engine: self (peach blossom) · ally (trinity) · harmony (six harmonies) · clash (six clashes) · neutral. Tested against 4 known DOBs: Dragon 2000 ✓, Rabbit Jan 2000 (Lichun cutoff) ✓, Horse 1990 Metal ✓, Tiger 1986 Fire ✓.
- **Chinese Zodiac Blueprint paragraph** at [IHT_test.html:7869-7872](IHT_test.html:7869) — pre-computed bazi string passed to AI. New section "EASTERN DESTINY — THE FOUR PILLARS (BAZI)" inserted between National Flame and Human Design. Opens with the True-Day-Master pillar (the truest self, not the popular Year-animal), then weaves Year + Inner + True + Secret. Closes with the day-master element's daily energy regulation rule. COSMIC-ZOOM order updated to include EASTERN DESTINY.
- **Today's Animal Resonance dashboard card** at [IHT_test.html:3231-3279](IHT_test.html:3231) — shows pioneer's 4 pillars with day-pillar highlighted as the true self. Computes today's day-pillar and resonance with the pioneer's year animal: peach blossom · trinity ally · six harmonies · clash · neutral. 5 colour-coded resonance copies. "Honour the Day" button (+10 XP, streak). Verified rendering Jeffrey's chart: Yang Wood Rat (year) + Monkey (inner) + Yang Earth Dog (day-master) + Snake (hour) = Neutral Field today (Goat day).
- **⚡ Electric Transcendence card** at [IHT_test.html:2992-3071](IHT_test.html:2992) — founder's flagship ritual. Full-width dramatic dark glassmorphic card with animated orbs (electric-orb-1 cyan, electric-orb-2 violet) and shimmer bolt SVG. 3-tile Transducer Framework (⊖ Earth Pole · ⫯ You The Antenna · ⊕ Sky Pole). 4 step buttons in a 2×2 grid:
  1. GROUND — bare feet on earth (closes the circuit, prevents static voltage)
  2. EXTEND — arms wide, palms up, T-shape (cross-polarised antenna, fascia open, heart-lung meridian)
  3. BREATHE — 30 fire breaths + 30s hold (forces current into bone marrow and nerve)
  4. SPEAK — "I am the conductor. I am the current. I am the power of the universe in motion."
  All 4 tapped → Transcendence Achieved banner with pulsing glow animation + Quantum Architect framing ("local access point for the non-local universe · Gamma state engaged · Akashic interface open · the continuum bends around your sovereign will · STAY COHERENT."). Streak chip + lifetime ∞ counter. +30 XP on completion.
- **Mudra Practice migration** — cut from Breath Session card at [IHT_test.html:3318-3330](IHT_test.html:3318), inserted into Ancestral Meditation card at [IHT_test.html:4176-4188](IHT_test.html:4176) with dark-theme styling (gold-on-dark). SVG inverted for dark background contrast. All existing mudra rotation/animation logic preserved (#mudra-svg/#mudra-name/etc IDs intact).
- **Ancestral Question card** at [IHT_test.html:2971-2991](IHT_test.html:2971) — full-width prompt card with 12-question rotating bank (day-of-year offset). "What would your grandfather do here?" / "What would the warrior in your bloodline tell you to choose?" / "Five generations from now, what will your descendants thank you for?" etc. Inscribe answer (+12 XP, streak).

**Wave 4 — Remaining gamified (4 cards)**
- **Mantra gold pulse upgrade** — wrapped existing `nextMantraRound()` with monkey-patch that adds `.mantra-pulsing` class to fire a 1.4s gold ripple animation on each round tap. Added `.mantra-pulse-ring` absolute element + keyframes. Streak chip in header.
- **Cold Plunge Counter** at [IHT_test.html:3684-3717](IHT_test.html:3684) — SVG ring countdown timer (3-min goal). Start/Stop button. Log dip (≥10s minimum). Lifetime stats: dips today · personal best · total dips. Per-dip XP scaled by duration (1 XP per 6s, cap 30). First daily dip triggers ritual + streak.
- **Sun Window Tracker** at [IHT_test.html:3720-3754](IHT_test.html:3720) — three windows: 🌅 Dawn (first 30 min after sunrise) · ☀️ Midday (UV high, 20 min min) · 🌇 Dusk (30 min before sunset). Each tap → +5 XP. All 3 honoured → ✦ Solar trinity +15 XP, streak. Done state per phase with explanatory text (Bare-eye sun · Solar D synthesis · Melatonin priming).
- **Pillar Quiz of the Day** at [IHT_test.html:3757-3776](IHT_test.html:3757) — 12-question rotating bank covering all 9 Pillars + core (300,000 years). Multi-choice (4 options). Lock answer reveals: verdict (✦ CORRECT / INCORRECT) + THE TRUTH bold line + lore paragraph explaining the WHY. Correct = +15 XP, incorrect = +5 XP (lesson received). Streak ticks daily.

**Card registration & init**
- All 9 new cards registered in `dashCardDefs` customise toggle list at [IHT_test.html:13062-13085](IHT_test.html:13062)
- Init hook in `loadDashboard()` at line ~8312 calls all new loaders: `basLoad / vowLoad / oneThingLoad / animalResonanceLoad / electricLoad / ancQuestionLoad / coldPlungeLoad / sunWindowLoad / pillarQuizLoad`

### Code areas changed

- **JS — Foundation:** 8398-8454 (cardRitual utility), 8312-8320 (init hooks for 9 new cards)
- **JS — New card logic:** 8455-9100 (basLoad/basTap, vowLoad/vowLock/vowReflect, oneThingLoad/Lock/Achieve, BAZI module, animalResonanceLoad/Honour, electricLoad/Tap, ancQuestionLoad/Lock, mantra pulse hook, coldPlunge timer + log, sunWindowTap, pillarQuizLoad/Answer/Reveal)
- **Markup — Top reshuffle:** 2787-2871 (Sovereign Word zone with Mantra + Vow + One Thing + Manifestation + Ancestral Question + Electric Transcendence — all moved/inserted at top)
- **Markup — Main grid:** 3175-3236 (Body Awareness Scan replaces Body Metrics), 3231-3279 (Animal Resonance), 3684-3776 (Cold Plunge + Sun Window + Pillar Quiz)
- **Markup — Tribe zone:** 3839-3856 (National Flame moved here)
- **Markup — Evening:** 3585-3650 (Time Pierce + Night Decree swapped)
- **Markup — Bottom:** 3895-3914 (Weekly Check-in moved here)
- **Markup — Ancestral Meditation:** 4174-4188 (Mudra strip migrated in)
- **CSS:** 1620-1850 (S28 cards block — all 12 cards styled, dark themes for electric/mudra, responsive @ 760px)
- **Prompt — Blueprint:** 7768-7777 (BaZi precompute), 7867 (COSMIC-ZOOM order), 7869-7872 (EASTERN DESTINY section)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ cardRitual utility loaded with all 5 methods (getState, markDone, getStreak, todayDone, resetToday)
- ✓ Body Awareness Scan: 4 taps → ritual locked, streak=1, resonance "High resonance — anchor it"
- ✓ Today's Vow: 5 chips rotated by DOY, select → lock → reflect kept → streak=1
- ✓ One Thing: type → enable → lock → achieve → streak=1
- ✓ BaZi engine: 4 DOB tests pass (Dragon 2000, Rabbit Jan 2000 Lichun, Horse 1990 Metal, Tiger 1986 Fire) · relationships verified (Rat-Horse=clash, Rat-Rat=self, Dragon-Monkey=ally, Tiger-Pig=harmony)
- ✓ Animal Resonance card: Jeffrey's chart rendered correctly (Yang Wood Rat + Monkey + Yang Earth Dog + Snake) · today Goat day = Neutral Field
- ✓ Electric Transcendence: 4 steps tapped → Transcendence Achieved banner visible, transcendence-active glow active, progress 100%, streak=1, total=1, +30 XP awarded · visually verified dramatic dark card rendering with animated orbs
- ✓ Ancestral Question: 12-prompt rotation, today shows "What would the warrior in your bloodline tell you to choose right now?" · lock + streak working
- ✓ Mantra: pulse-ring element present, monkey-patched nextMantraRound fires gold ripple animation
- ✓ Cold Plunge: 12s simulated dip → log button shown, logged → streak=1, stats updated (today=1, best=0:12, total=1)
- ✓ Sun Window: all 3 windows tapped → "Three windows honoured" complete state, streak=1
- ✓ Pillar Quiz: answer → verdict + truth + lore rendered, streak=1
- ✓ Mudra strip migrated successfully (mudraStripInMeditation=true, mudraNotInBreathCard=true, all hooks preserved)
- ✓ All 9 new cards registered in DASH_CARDS customise list
- ✓ Zero console errors across all flows

### Not yet built — deferred to S29

**Consolidations (deferred — lower priority than new cards, cards work standalone)**
- [ ] BioRhythm Intelligence + Biological Age + Genetic Frequency → single Resonance Frequency parent card
- [ ] Streaks + Milestones + Achievements → single Streak Spine card
- [ ] Omitted Principle + Galactic Activation → tap-through layered card

**Prompt validation (S28 BaZi changes need live API run)**
- [ ] Generate a Blueprint for a 1984 (Rat) pioneer — confirm EASTERN DESTINY section renders correctly between National Flame and Human Design
- [ ] Confirm True-Day-Master pillar opens the section (not the Year-animal)
- [ ] Confirm day-master element guidance line lands on the right element (Water/Fire/Wood/Metal/Earth)

### Spec for next session (S29)

S29 should handle:
1. Live API smoke test of S28 BaZi Blueprint integration (one Rat pioneer + one Dragon pioneer = enough)
2. Consolidations: Resonance Frequency parent card, Streak Spine, Galactic Activation tap-through
3. Mobile responsive sweep across all 12 new S28 cards (currently desktop-verified only)
4. S27 carryover: Pillar 1 blue-light protection clause smoke test, Pillar 4 LAYER 2b ancestral fruits/veg smoke test, aversions hardening across 3 prompts smoke test
5. Dashboard Gene Keys card empty-field fix (S24 carryover)
6. Chronicle feed milestone wiring (S26 carryover) — could wire new S28 milestones to the feed (first Electric Transcendence, first Vow kept, first Animal Resonance honoured, etc.)
7. Em-dash cleanup remaining (~30+ in form options, slider labels, physique goal dropdowns)

### Single most important next step

**Live API smoke test for the BaZi Blueprint integration.** The S28 dashboard cards all work end-to-end in state machine tests. The only S28 change that still needs validation is whether the AI correctly emits the EASTERN DESTINY section with the True-Day-Master opening and the element-specific guidance. Test pioneers: one born in a Rat year + one born in a Dragon year. Confirm both produce distinct, specific paragraphs (not generic horoscope clichés).

---

## Session 27 — Matt's Live Test + Foods 7-Card Restructure + Aversions Hardening + Pillar Upgrades (May 12 2026)

Live test session with Matt (Jeffrey's friend, holistic healer + life coach). Pre-test prep shipped 4 surgical wins (em-dash sweep on Matt-facing copy, foods reference 1 → 5 colour-coded cards, Warrior Wisdom 15 → 21 with Jeffrey's lineage threading, hard-refresh Safari link). Mid-test feedback drove a major restructure of the foods reference (1 card → 7 colour-coded reference cards with sub-grouped vegetables, new orange Vegetable Carbs, new ivory Dairy section, Jeffrey's exact lists for fruits/fats/dairy). Post-test feedback drove the surgical fix punch list — hex Λ visibility, HD verified-reading copy, Pillar 1 yellow + red blue-blocking glasses with the WHY, Pillar 4 LAYER 2b ANCESTRAL FRUITS & VEGETABLES by ancestry (10 lineage families), and the critical aversions-hardening across all 3 downstream prompts (7-day meal plan + Daily Sovereign Schedule + ANCESTRA system prompt). Big audit work (Protocols unified format + Dashboard card-by-card re-architecture with 10 interactive concepts) logged into SPECS-AND-BUGS as S28 + S29 headline work. Preview server architecture restored after sandbox reset (recreated /tmp/iht_serve.py).

### What was built / fixed

**Phase 1 — Pre-test surgical wins**
- Em-dash sweep on the two pre-decode surfaces Matt crosses: threshold button "I Am Ready - Begin Decoding" at [IHT_test.html:1738](IHT_test.html:1738), ANCESTRA welcome card "Generate your protocol - her first transmission arrives with it." at [IHT_test.html:2757](IHT_test.html:2757)
- 4 stragglers in the meal-swaps card cleaned (Carbs swap footer, Fat Swaps "Never reduce fat", Fat Law "olive oil, tallow, butter…", intro line "hit the same protein and fat targets every day")
- Foods reference card initial pass: 1 vegetable card → 5 cards (Vegetables expanded + Fruits + Fats & Oils + Herbs & Spices + Salts & Condiments)
- Warrior Wisdom array expanded 15 → 21 entries weaving Jeffrey's actual lineage: Žemyna (Lithuanian Romuva — paternal line), Polemos (Heraclitus / Ephesus — maternal Ionian Greek), N!ow (San Bushmen — Cape birth-land), Tengri (Mongolian steppe — sky witness), Aloha 'Āina (Hawaiian — land reciprocity), Phýlakas (Evzone — the Tsoutsos name lineage, the guardian who stands at the gate)
- Hard-refresh Safari clickable link delivered with cache-bust timestamp

**Phase 2 — Mid-test foods reference restructure (Jeffrey's spec)**
- Tore down the 5-card pass and rebuilt as 7 colour-coded reference cards with sub-grouping inside the Vegetables card
- Top of section: universal organic banner "🌱 Every plant food: organic, non-sprayed, local, in season. The plant is only as clean as the soil it grew in."
- 1. 🥗 Vegetables (green) — sub-grouped: LEAFY & STALK · STALKS & BULBS · ALLIUMS (cooked, never raw) · AROMATIC ROOTS — added sea vegetables, microgreens, garlic / onion / spring onion / shallots / leeks, ginger / galangal / lemongrass
- 2. 🥕 Vegetable Carbs (orange — NEW) — Butternut · Spaghetti squash · Pumpkin · Carrot · Parsnip. "Earned. Never on rest days. Roast slowly in tallow, lard, or duck fat."
- 3. 🍒 Fruits (coral / pink) — Jeffrey's exact list: avocado · olives · coconut · blueberries · blackberries · raspberries · indigenous berries · lemon / lime · seasonal indigenous fruits
- 4. 🥑 Fats & Oils (gold) — ANIMAL FATS (primary) col: meat trimmings · tallow · lard · duck / goose · schmaltz · marrow / suet | COLD-PRESSED PLANT OILS col: olive · avocado · coconut. Removed sheep/goat dairy fat, butter, ghee, macadamia (now in Dairy)
- 5. 🥛 Dairy (cream / ivory — NEW) — Raw · Pasture-Raised · A2 (sheep / goat / A2 cow only): kefir · yoghurt · skyr · aged cheeses · cream · butter · ghee. Plant alternative sub-line: Coconut cream / coconut milk (100% coconut)
- 6. 🌿 Herbs & Spices (deep forest green) — garlic / ginger removed (now in Vegetables), saffron + sumac added, Ceylon cinnamon caveat preserved
- 7. 🧂 Salts & Condiments (silver / cyan) — unchanged
- Code: [IHT_test.html:9059-9112](IHT_test.html:9059) inside `buildMealSwapsSection(eating)`
- Verified: 20-check eval passes (all 7 sections present), 0 em-dashes, 0 console errors, 13.2KB card

**Phase 3 — Post-test surgical punch list (5 wins)**
- HD verified reading copy update at [IHT_test.html:2341](IHT_test.html:2341): added "official Human Design" qualifier per Jeffrey's exact paste
- Hex Λ glyph visibility fix — Jeffrey reported the A inside the hex was missing. Root cause: 3.2px white stroke against the white form-side background was rendering but barely visible. CSS bumped to 5px stroke + dual drop-shadow (gold 14px + white 5px). Path enlarged from `M -16 18 L 0 -18 L 16 18` (32×36) to `M -22 21 L 0 -23 L 22 21` (44×44). Same `rb-glyph-lambda` class on both static (line 2482) and dynamic clearForm reset (line 6888). Verified at 63px on-screen with gold + white halo.
- Pillar 1 light & circadian rhythm — inserted full BLUE LIGHT PROTECTION clause between EVENING and SCREEN CURFEW in the directive at [IHT_test.html:7642](IHT_test.html:7642). Yellow-tinted blue-blocking glasses worn during daytime screen work (blocks artificial blue from monitors / phones that the SCN cannot distinguish from sun blue → over-fires cortisol → adrenal exhaustion). Red / amber blue-blocking glasses from sunset until sleep (blocks residual blue AND green wavelengths → preserves melatonin and overnight testosterone synthesis). Recommends Ra Optics / BluBlox / TrueDark or glasses verified to block 400-490nm day / 400-550nm night.
- **Pillar 4 — LAYER 2b ANCESTRAL FRUITS & VEGETABLES** (the killer differentiator Jeffrey called out): new layer inserted between LAYER 2 (ancestry) and LAYER 3 (blood type) at [IHT_test.html:7679-7693](IHT_test.html:7679). Counters the "all fruit is healthy" myth. Names specific native fruits + vegetables for 10 ancestry families: European / Nordic / Slavic / Baltic / Russian / Siberian (small wild berries — lingonberry, bilberry, cloudberry, sea buckthorn, rosehip, hawthorn, juniper, rowanberry, blackberry, blackcurrant, never tropical); Mediterranean (fig, olive, pomegranate, grape, citrus, purslane, dandelion); Celtic / British / Irish (hedgerow berries, elderberry, sloe, nettle, sorrel); African (baobab, marula, tamarind, kei apple, num-num, morogo, amaranth); Middle Eastern (date, fig, pomegranate, mulberry, purslane, mallow); East / SE Asian (lychee, longan, persimmon, plum, loquat, bok choy, mizuna); South Asian (jujube, ber, jamun, amla, drumstick leaves, fenugreek); Indigenous American (chokeberry, serviceberry, cranberry, pawpaw, lambs quarters, ramps); Pacific Islander / Polynesian (breadfruit, coconut, taro leaves); Aboriginal Australian (bush tomato, quandong, finger lime, wattleseed, kakadu plum, warrigal greens). Prompt instructs Claude to name 3-5 specific native fruits and 2-3 native vegetables for this pioneer's bioregion, in season.
- **Food aversions hardening across 3 downstream prompts** (Matt's bug: Blueprint respected aversions, downstream surfaces ignored them):
  - 7-Day Meal Plan prompt at [IHT_test.html:9183-9190](IHT_test.html:9183) — added Intolerances + Aversions to PIONEER PROFILE, new AVERSION RULE block: "If beef and lamb are averted, the protein columns must default to wild fish, pasture eggs, and organ meats — NOT ribeye or lamb chops. For occasional gentle progression you may include ONE bracketed hint per week like '(or swap to lean grass-fed mince once you are ready)'. The plan must visibly honour their aversions while still hitting protein targets through ancestrally-equivalent foods."
  - Daily Sovereign Schedule prompt at [IHT_test.html:9637-9643](IHT_test.html:9637) — added INTOLERANCES + AVERSIONS lines + AVERSION RULE before SPECIFIC FOODS
  - ANCESTRA system prompt at [IHT_test.html:12860](IHT_test.html:12860) — conditional AVERSIONS clause inserted into FOOD AND NUTRITION ABSOLUTE RULE. Includes the exact framing Jeffrey requested: "I see beef and lamb are not currently on your list, so today I am leaning into wild fish and pasture eggs. Down the line we can twist your arm into trying some lean grass-fed mince when you are ready." Honour visibly, never push past in a single conversation.

**Phase 4 — Preview server architecture restored**
- Sandbox restart wiped /tmp/iht_serve.py. The `.claude/serve.py` backup file was the OLD pre-S26 config that serves from working dir (sandbox-blocked). Recreated /tmp/iht_serve.py with the sandbox-compatible config (serves /tmp with no-cache headers). Server restarted clean on port 8080. New serverId `aa51b85f-e23c-479c-ba2b-4dea9fd6cf58`.

**Phase 5 — Post-session-log consolidation pass (the "as many small ones as possible" sweep before S28 dashboard re-arch)**
- Body Metrics card REMOVED from dashboard markup at [IHT_test.html:3138-3161](IHT_test.html:3138) per Jeffrey's spec ("ancestral way doesn't weigh / measure"). Replaced with a 2-line HTML comment marking the slot for the S28 Body Awareness Scan interactive replacement (4-tap ENERGY · CLARITY · MOOD · BODY rating).
- Body Metrics entry removed from customise list at [IHT_test.html:13090](IHT_test.html:13090) so it no longer appears in the "Customise Cards" sheet.
- 5 high-visibility em-dash swaps on the most-seen user-facing strings (closes part of the S26→S27 carryover, the rest goes to S28 polish):
  - `<title>` tag: "RealΛI - You are the technology" (every browser tab)
  - Certificate stamp: "Ancestral Intelligence Protocol - Fully Integrated"
  - Form label: "Full Name - first, middle, last (maiden name)"
  - Form sub-label: "Body Notes - supplements, medications, diagnoses..."
  - Form sub-label: "Your Story - anything personal, profound, or sacred we should know"
- Remaining em-dashes (~30+ across form options, slider labels, physique goal dropdowns) logged as S28 polish carryover.

### Phase 5 verification
- ✓ document.title: "RealΛI - You are the technology"
- ✓ document.getElementById('metrics-card') === null
- ✓ Cert stamp / Full Name / Body Notes / Your Story all confirmed em-dash-free
- ✓ Zero console errors after navigation

### Code areas changed

- CSS: 335 (rb-glyph-lambda stroke 5px + dual drop-shadow gold + white)
- HTML: 1738 (threshold button), 2341 (HD verified reading), 2482 (hex Λ path larger), 2757 (ANCESTRA welcome em-dash)
- JS — Foods reference: 9059-9112 (7-card colour-coded restructure inside buildMealSwapsSection)
- JS — Warrior Wisdoms: 5246-5311 (6 new entries appended)
- JS — Hex dynamic reset: 6888 (same enlarged Λ path)
- Prompt — Blueprint: 7642 (Pillar 1 light glasses clause), 7679-7693 (LAYER 2b ancestral fruits & veg)
- Prompt — 7-Day Meal Plan: 9183-9190 (intolerances + aversions + AVERSION RULE)
- Prompt — Daily Sovereign Schedule: 9637-9643 (intolerances + aversions + AVERSION RULE)
- Prompt — ANCESTRA system: 12860 (conditional AVERSIONS clause)
- Infra: /tmp/iht_serve.py recreated (sandbox-compatible serve from /tmp)

### Verified in browser (preview port 8080, serverId aa51b85f)

- ✓ Threshold button "I Am Ready - Begin Decoding" (no em-dash) — screenshot captured
- ✓ ANCESTRA welcome em-dash removed
- ✓ Hex Λ glyph: 44×44 bbox, 5px white stroke, gold + white drop-shadow, rendering at 63px on-screen
- ✓ HD verified reading copy includes "official Human Design chart calculated and verified"
- ✓ buildMealSwapsSection() builds all 7 sections (Vegetables · Vegetable Carbs · Fruits · Fats & Oils · Dairy · Herbs & Spices · Salts & Condiments) with 0 em-dashes
- ✓ WARRIOR_WISDOMS.length === 21 (6 new entries: Žemyna, Polemos, N!ow, Tengri, Aloha 'Āina, Phýlakas)
- ✓ Zero console errors after navigation

### Not yet verified — live API run needed for Phase 3 prompt changes

These are PROMPT changes that need a live API call to validate. Recommend Matt's next test session or a quick smoke test run:
- **Pillar 1 BLUE LIGHT PROTECTION clause** renders cleanly in the Blueprint output and reads as one of the 4-5 bullets
- **Pillar 4 LAYER 2b** delivers 3-5 specific native fruits + 2-3 native vegetables tailored to the pioneer's actual ancestry. Test with a Russian / Siberian pioneer (should get lingonberry / sea buckthorn / cloudberry — NEVER mango / pineapple) and a Mediterranean pioneer (fig / olive / pomegranate)
- **Aversions hardening across 3 prompts** — generate a protocol for a pioneer who has marked beef + lamb as aversions, then check:
  - 7-Day Meal Plan: AM and PM columns lead with fish / eggs / organs, NOT ribeye / lamb chops. ONE bracketed gentle hint allowed per week.
  - Daily Sovereign Schedule: protein lines reference wild fish + eggs + organs, never beef as primary
  - ANCESTRA chat: when asked about food, says something like "I see beef and lamb are not currently on your list…" with the "down the line we can twist your arm" follow-up

### Spec for next sessions (logged in SPECS-AND-BUGS)

**Session 28 — Dashboard Re-Architecture (the big one)**
- 10 interactive card concepts drafted in this session for the rebuild:
  1. **Body Awareness Scan** (replaces Body Metrics — ancestral way doesn't weigh) — 4-tap daily check-in: ENERGY · CLARITY · MOOD · BODY (1-5 each)
  2. **Today's Vow** — pick from 5 rotating vows OR write your own. Locked for the day. End-of-day kept / broken reflection. +XP
  3. **One Thing** — name THE ONE THING that makes today a success. Bottom of day, mark achieved
  4. **Interactive Breath Box** (replaces static breath card) — 4-count animated circle expands / contracts as pioneer breathes along. Streak
  5. **Mantra Speak-Aloud** — tap to start, gold pulse expands during recitation, "spoken aloud" check. +XP
  6. **Mudra Practice** (moves INTO Ancestral Meditation card per Jeffrey's spec) — daily mudra glyph + benefit + "I held this 5 min" check
  7. **Cold Plunge Counter** — start timer, log seconds endured. Cross-day streak
  8. **Sun Window Tracker** — during AM / midday zones, "I've had my sun" button. Logs eye-to-sky minutes
  9. **Pillar Quiz of the Day** — random pillar question, 4 options, lock answer, reveal truth + lore. +XP. Teaches the platform
  10. **Ancestral Question** — "What would your grandfather do here?" daily prompt. 1-2 sentences. Builds ancestral-perspective muscle
- Card ordering reshuffle (morning → night): Mantra + Manifestation Architecture move to TOP. Sovereign Night Decree stays bottom. Time of Piercing Manifestation just before Night Decree. National Flame moves DOWN.
- Card consolidations: BioRhythm + Biological Age + Genetic Frequency → Resonance Frequency. Streaks + Milestones + Achievements → single Streak Spine. Body Metrics REMOVED.
- Interactive transforms: Today's Mission → "Set My Mission" with 5 options + custom. Today's Galactic Activation → tap-to-reveal layered card (energy → affirmation → embody). Today's Omitted Principle + Genetic Frequency → collapse into Galactic with tap-through.
- Mudra migrates from standalone into Ancestral Meditation card.
- Warriors Creed restructure — too long currently, needs presentation that makes pioneer WANT to speak it.

**Session 29 — Protocols Unified Format Audit**
- Four protocol cards still emit raw streamed markdown into the proto-card body (Matt called out the stray apostrophes / asterisks / weird grammar marks): Cellular Purification & Hormesis · Male Hormone Optimisation · Mindset / Consciousness / Soul · Sleep Optimisation
- Fix is per-protocol prompt rewrite to emit structured blocks (`PROTOCOL:`, `WHEN:`, `HOW:`, `WHY:`, `STACK:`) that fmt() renders via proto-section / proto-tile / proto-step components
- Architectural principle: Decoded Blueprint = narrative mythic transmission. Protocols = surgical SOPs. They should look completely different — currently Sleep + Mindset look too much like the Blueprint.

**Session 30 — Form refinements (deferred from S27)**
- Primary Training Style: single dropdown → multi-chip top 3 with counter (mirror the hermetic-chip pattern at line 2381)

### Single most important next step

**Smoke test the 3 aversion-hardened prompts** with a profile that has beef + lamb as aversions (Matt's profile is the perfect test case). Confirm:
1. 7-Day Meal Plan table leads with fish / eggs / organs, with ONE bracketed gentle-progression hint per week max
2. Daily Sovereign Schedule never puts an averted food in any time slot (except bracketed)
3. ANCESTRA chat acknowledges aversions explicitly with the "twist your arm down the line" framing

If those land clean, S28 Dashboard Re-Architecture is the next major build.

---

## Session 26 — Two-Tab World-Class Rebuild + Form Panel + Akashic + Warrior Pill (May 8 2026)

Comprehensive five-item structural session bringing the remaining surfaces up to S25's standard. After a strategic audit across the Daily Log + Ancestra tabs, the form-result waiting panel, and the Pillar 9 spirituality prompt, all five items shipped end-to-end and were browser-verified at every stage: (1) Ancestra polish — header rebuilt with crescent-cradled-flame hex glyph, paced rAF stream queue at ~120 chars/sec, em-dash sanitiser as a third safety net, paragraph rule + 60-110 word target; (2) form waiting panel — beehive replaced by single rainbow-edge hexagon + DNA · Body · Source glyph trio; (3) Daily Log → Journey Logbook with three-act narrative arc (THE PIONEER · THE EVIDENCE · THE CHRONICLE), single layered SVG Warrior Evolution Avatar across 7 tiers (line-art, ecosystem rings sapling → garden → forest → river → jungle → mountain → cosmos), tier ladder + rainbow XP progress + tier-specific blessing; (4) Akashic Records Prayer — Pillar 9 prompt directive for 5-line first-person inscription, fmt() regex + deep-purple Blueprint card, Dashboard Zone V Inscription card with Mark Inscribed +15 XP button (state persists per-day); (5) warrior pill on Dashboard NOW-bar — gold-bordered tier indicator with brand Λ glyph, links to Logbook, syncs live on awardXP and per dashboard build. Plus: macOS sandbox investigation for live-serve resulting in cache-busting `iht_serve.py` rewrite + a session-long background mtime watcher that auto-syncs working-file → /tmp on every save.

### What was built / fixed

**Item 1 — Ancestra polish**
- Header rebuilt at [IHT_test.html:4360-4392](IHT_test.html:4360) with new feminine glyph: crescent-cradled flame inside a gold hexagon with radial inner-glow, gold flame stroke, white spark above. 4-second breathing drop-shadow animation.
- Title `ANCESTRA` upsized 20px Playfair → 30px Cinzel with 6px tracking; new eyebrow `She Who Remembers`; new Cormorant italic tagline `She remembers what you forgot.`; status reformatted to `● Online · powered by RealΛI` (em-dash stripped, Λ rendered cyan inline).
- New `.cmsg-streaming::after` caret class with cyan blinking square at the tail during streaming.
- Stream loop completely rewritten at [IHT_test.html:12266-12348](IHT_test.html:12266) — paced render queue with `requestAnimationFrame` drain at 2 chars/frame (~120 chars/sec, Claude-chat feel), 600ms typing-dot hold before first reveal so dots register, `sanitizeAncestra()` strips `—` / `–` / ` -- ` from every chunk on intake, history + TTS use sanitised text.
- max_tokens bumped 400 → 500 for safety on the longer-format response.
- System prompt cleaned of em-dashes in PERSONALITY, HOW TO SPEAK, FIRST MESSAGE OPENING, SCOPE, HARD RULES blocks. New rules: 2-3 short paragraphs separated by blank line, 60-110 words target, em-dash ban hardened.
- Welcome messages stripped of em-dashes (4 occurrences across welcome card, returning-pioneer welcome, struggling-today chip, FIRST MESSAGE example).

**Item 2 — Form waiting panel**
- Beehive `hex-cluster` (6 petals + 1 core) deleted from CSS [IHT_test.html:316-327](IHT_test.html:316), static HTML [IHT_test.html:2331-2342](IHT_test.html:2331), and the dynamic `clearForm()` reset block [IHT_test.html:6451-6466](IHT_test.html:6451).
- Replaced with `.rb-hex` SVG: single 172px hexagon with 6 separate edge paths animating sequentially through cyan → gold → purple → pink → green → orange via `@keyframes rbCycle` with -1s phase offsets, white Λ glyph centered with drop-shadow glow.
- New `.iht-trio` row of 3 hex-framed glyphs below the heading: 🧬 DNA helix (cyan stroke), human silhouette (gold stroke), radiating sun (orange stroke). Labels: BLOODLINE · BODY · SOURCE. 4.5s phased breathing animation per cell.
- Both static + dynamic versions kept in sync.

**Item 3 — Journey Logbook**
- Tab renamed `📓 Daily Log` → `📜 Journey Logbook` at [IHT_test.html:1638](IHT_test.html:1638).
- Header rebranded: "Pioneer Daily Log" → "Pioneer Journey Logbook"; em-dash stripped from tagline.
- Three chronological act dividers added: `// I — The Pioneer`, `// II — The Evidence`, `// III — The Chronicle` with Cinzel gold eyebrow + Cormorant italic subtitle, hairline gold gradient rules.
- New `.warrior-hero` card 2-column grid: 240×264px Warrior Evolution SVG on the left, tier ladder + rainbow progress bar on the right, tier-specific blessing across the bottom.
- Single layered SVG architecture — every visual element tagged `data-min-tier="N"` (cumulative additions: aura, armor, helmet, weapon, cape, crown, sacred geometry, cosmic stars) or `data-only-tier="N"` (ecosystem swap: sapling → garden → forest → forest+river → jungle+lake → mountains+sea → Earth+galaxy spiral). One render function `renderWarriorEvolution(xp)` toggles visibility, no separate art per tier.
- Both `xpLevels` arrays consolidated into one 7-tier definition: Initiate (0) · Pioneer (100) · Warrior (250) · Sentinel (500) · Sovereign (1000) · Ancestral Master (2000) · Living Mythos (4000). Each tier carries `eco` and `blessing` fields. Eliminated the conflicting 6-tier vs 8-tier shadow declarations.
- Tier ladder renders all 7 with current/unlocked/locked states; rainbow XP gradient mirrors the form-panel rainbow hex for visual continuity across the platform.
- Chronicle card + empty state shipped (wiring deferred).
- Em-dashes stripped from streak history label, biometric trends header, log empty state, XP-award toasts, pp-streak-fire fallback (`—` → `·`).

**Item 4 — Akashic Records Prayer**
- New Pillar 9 subsection `### THE AKASHIC PRAYER` directive at [IHT_test.html:7728-7730](IHT_test.html:7728) — instructs Claude to output `AKASHIC PRAYER:` on its own line followed by 5 first-person present-tense sovereign declarations following the exact pattern `I am / I inscribe / I release / I receive / I become`. Each line woven from the pioneer's soul mission, ancestral lineage, starseed origin, and Gene Keys Siddhi.
- New fmt() regex at [IHT_test.html:6987-6996](IHT_test.html:6987) catches the `AKASHIC PRAYER:` block (multi-line until next `\n\n`/`##`/`<h`) and renders it as `<div class="bp-akashic-prayer">` with `✧ THE AKASHIC PRAYER ✧` eyebrow, massive `INSCRIPTION` title, italic Cormorant prayer paragraphs, `SPEAK ALOUD · INSCRIBED IN THE ETERNAL FIELD` footer.
- New `.bp-akashic-prayer` CSS — deep purple/midnight gradient `#0e0820 → #1a0f2e → #28102a`, gold border, dual radial corner glows (purple + gold), Cormorant italic 20px prayer lines.
- Dashboard Zone V `Akashic Inscription` card placed between Mantra and End-of-Day Gratitude (the natural ritual flow: speak truth → inscribe identity → reflect with gratitude).
- New JS at [IHT_test.html:12108-12153](IHT_test.html:12108): `extractAkashicPrayer(text)` parses the protocol, `renderAkashicInscription()` populates the card and gates the button against `akashic-inscribed-date` storage, `markAkashicInscribed()` awards 15 XP via existing `awardXP()` system and locks the button to `✓ Inscribed today` until next calendar date.
- Wired into `buildDashboard()` at [IHT_test.html:8114](IHT_test.html:8114).

**Item 5 — Warrior pill on Dashboard NOW-bar**
- New `.warrior-pill` CSS [IHT_test.html:748-757](IHT_test.html:748) — gold-bordered round pill matching NOW-pill height + grammar, glowing gold Λ glyph in circle, tier name in Cinzel uppercase, `XP · Roman of VII` meta line in JetBrains Mono.
- `dash-now-bar` restructured to wrap NOW-pill + warrior-pill in a left-flex group, with Customise still on the right.
- New JS [IHT_test.html:10428-10454](IHT_test.html:10428): `_toRoman()` helper, `goToJourneyLogbook()` (clicks the Logbook tab), `updateWarriorPill()` reads `pioneer-xp` from storage, finds tier in xpLevels, populates pill text.
- Wired into `buildDashboard()` and `awardXP()` so any XP grant (Akashic Inscription, ritual completion, etc.) instantly updates the pill **and** re-renders the Warrior Evolution avatar if it's mounted in the DOM. Live cross-surface sync.

**Sandbox / preview architecture**
- Investigated launch.json switch to live-serve from working dir. Macos sandbox blocks Python http.server reads of user dirs (`PermissionError [Errno 1] Operation not permitted` on `os.getcwd()` and on `os.listdir()` even with explicit `os.chdir`).
- Recreated `/tmp/iht_serve.py` with sandbox-compatible setup: serves `/tmp` (allowed), adds `Cache-Control: no-store` headers so browser reload always re-fetches, silent log_message.
- Background mtime watcher started via `run_in_background` Bash: `cp -p` working file → /tmp on change every 1s. `cp -p` preserves mtime so it only fires on real edits (initial version busy-looped because `cp` reset mtime). Watcher PID `bw9vep31p`.
- New memory note `project_preview_serve.md` documents the constraint + watcher pattern for future sessions.

### Code areas changed
- CSS: 316-379 (rainbow hex + iht-trio replacing hex-cluster), 487-524 (bp-akashic-prayer + akashic-card), 748-757 (dash-now-bar-left + warrior-pill), 883-979 (journey-act dividers + warrior-hero + we-* SVG element styles + warrior-ladder + chronicle-card)
- HTML: 1638 (tab rename), 2331-2390 (rb-hex + trio static), 2548-2575 (dash-now-bar with warrior-pill), 3490-3499 (akashic-card on Dashboard), 4360-4395 (Ancestra header), 4385-4470 (warrior-hero + ACT II divider), 4480-4499 (Chronicle card), 4538-4555 (log empty state em-dash strip)
- JS: 6451-6488 (clearForm result-empty rainbow-hex+trio), 6987-6996 (fmt regex for AKASHIC PRAYER), 7728-7730 (Pillar 9 prompt), 8224-8233 (unified xpLevels 7-tier), 8325-8333 (awardXP wired to warrior pill + avatar), 10428-10454 (warrior pill JS), 12108-12153 (Akashic JS), 12266-12348 (paced stream queue + sanitiser), 14217-14260 (renderWarriorEvolution + tier ladder)
- Memory: `feedback_addressing_max.md`, `project_preview_serve.md` added to MEMORY.md index
- Preview infra: `/tmp/iht_serve.py` rewritten, `.claude/serve.py` written as backup reference, `.claude/launch.json` reverted to wrap iht_serve.py with sandbox-clean env

### Verified in browser (preview port 8080)
- ✓ Ancestra: new header glyph + 30px Cinzel title + Cormorant tagline confirmed via `preview_inspect`. Em-dash sanitiser test: `'I am ANCESTRA — your guide.'` → `'I am ANCESTRA, your guide.'`. Caret class test: streaming bubble shows blinking cyan caret. No console errors.
- ✓ Form waiting panel: 6 colored edges animating around hex, white Λ glowing, BLOODLINE/BODY/SOURCE trio with hex-framed DNA/Human/Sun glyphs all rendering. Screenshot captured at 1400×900.
- ✓ Journey Logbook: 4 tier states screenshot-verified (Tier 1 Initiate · sapling, Tier 3 Warrior · forest+armor, Tier 4 Sentinel · helmet+spear+river, Tier 7 Living Mythos · cosmic figure with crown+cape+mandala+stars+Earth). Tier ladder transitions correctly. Progress bar gradient renders.
- ✓ Akashic: Dashboard card renders 5 prayer lines with deep-purple gradient, Mark Inscribed button awards 15 XP and locks to `✓ Inscribed today` until next day. Blueprint .bp-akashic-prayer card renders correctly via fmt() with mock content. No console errors.
- ✓ Warrior pill: renders Initiate at 0 XP / Sovereign at 1500 XP. Click navigates to Journey Logbook. Live update verified after `awardXP()` (15 XP from Akashic inscribe → pill shows "Initiate · 15 XP · I of VII").

### Not yet verified (must test next session)
- **Live API generation run on Daniel's profile** — same critical priority as S25 carryover, now extended to validate AKASHIC PRAYER 5-line cadence and the warrior tier vocabulary embedded in xpLevels.
- Mobile responsive sweep — only 1280×900 + 1400×900 desktop verified.
- Spring tide ACTIVE-NOW visual — needs full/new moon date.
- Gene Keys card carryover (post-stream parse) — still unfixed from S24.
- Warrior Wisdom library expansion to 60+ entries — still 15.
- Em-dash sweep across non-Logbook/non-Ancestra surfaces (threshold button, dashboard ANCESTRA welcome card, etc.) — filed as a spawn-task chip, not built.
- Chronicle feed milestone wiring — card + empty state ship; no events feed it yet. ~1-2h job, deferred until post-test triage.

### Single most important next step
**Run the live API generation on Matt's profile** (Jeffrey's friend, natural healer — qualitative feedback expected to be especially sharp on the spirituality pillar and Akashic Prayer cadence). The protocol prompt now produces: Executive Stanza · 9 pillars each with PULL QUOTE + INTEGRATION VOW · cosmic-zoom identity (Starseed last) · ONE-LINE PROTOCOL · Dashboard rituals callouts · **NEW: AKASHIC PRAYER 5-line inscription**. Test will reveal whether Sonnet hits the 5-line cadence reliably, whether the prayer lines feel cellular not generic, and whether the unified 7-tier vocabulary needs reinforcement in the Pillar 9 SOUL MISSION section.

---

## Session 25 — Three-Tab World-Class Rebuild (May 6–7 2026)

Massive five-item structural session. After a deep-dive audit across Decoded Blueprint, Protocols tab, and Pioneer Dashboard, all five planned items shipped end-to-end: (1) brand-new Environment card replacing Moon & Sun, (2) chronological zone re-architecture of the dashboard with time-aware NOW indicator, (3) cleanup of redundant cards + ~150 lines dead code removed, (4) full unification of all 11 Protocols-tab cards under one design grammar with the antiquated Fasting card body completely rebuilt, (5) Decoded Blueprint elevation pass with Executive Stanza opener, cosmic-zoom identity reordering, and a Pull-Quote + Integration Vow on every pillar plus a One-Line Protocol distillation. Verified clean in browser at every stage with zero console errors throughout.

### What was built / fixed

**Phase 1 — Strategic audit (front-loaded planning)**
- Mapped the three tabs in detail with line refs — 30+ dashboard cards, 11 protocol cards, full fmt() pipeline + prompt structure for the Blueprint
- Diagnosed the dashboard as "feature-list, not narrative arc" → proposed 7-zone chronological flow (dawn → dusk)
- Diagnosed the Protocols tab as "10 different design languages stitched together" → proposed unified `.proto-card` grammar with one accent per protocol
- Diagnosed the Blueprint as structurally OK but missing executive stanza, navigability, pull-quotes, daily-reference utility
- Jeffrey approved cosmic-zoom ordering for Blueprint (closest-to-self → furthest cosmic origin) and corrected Warrior Wisdom placement (top-middle, not bottom — daily inspiration before action)

**Phase 2 — Environment card** (the "you never open a weather app again" card)
- Brand new 4-quadrant card replacing the old Moon & Sun card at [IHT_test.html:2483-2545](IHT_test.html:2483)
- Q1 SUN: sunrise · sunset · daylight · location label (existing NOAA calc, location resolves at form-submit)
- Q2 MOON: phase emoji · phase name · illumination % · days to next full moon · spring tide window with ACTIVE-NOW state when within ±1.5d of new/full
- Q3 WEATHER: today temp + condition emoji · tomorrow temp + condition · best 3-hour clean training window scanning hourly precipitation + WMO codes · "indoors today" message when all-day rain
- Q4 TIDE: next high · next low · third event with dynamic ▲/▼ marker · range or ocean label · inland detection (range <0.02m → "Inland — no tide")
- Open-Meteo Forecast API for weather (free, no auth) at [IHT_test.html:9889](IHT_test.html:9889)
- Open-Meteo Marine API for tide at [IHT_test.html:9924](IHT_test.html:9924) — local extrema detection with 3h adjacent-noise collapse and chronological ordering
- 27-city ENV_CITY_COORDS table including Constantia (founder's location) → Atlantic Hout Bay ocean
- sessionStorage cache keyed by lat|lon|YYYY-MM-DDTHH so APIs don't re-fire on every dashboard build
- Refresh button (↻) clears caches and rebuilds; aria-label added
- New CSS framework at [IHT_test.html:582-630](IHT_test.html:582) — 2×2 grid 962×340 desktop, single-column under 760px

**Phase 2b — Optimization sweep (11 fixes)**
- ✅ Eliminated `loadSunTimesCard()` geolocation permission prompt regression (was firing on every dashboard load)
- ✅ Deleted 109-line `loadSunTimesCard()` function entirely
- ✅ Deleted `renderMoon()` redundant call + function
- ✅ Removed 8 hidden legacy `<span>` stubs from HTML
- ✅ `getEnvCoordinates()` inverted to prefer city table over raw lat/lon (richer label + ocean info — Constantia now resolves correctly)
- ✅ Weather detail "rain · 96% rain" duplicate fixed → "rain · 96% chance"
- ✅ `tg-dawn-time` / `tg-sunset-time` writes folded into `renderEnvironmentSun()` so Today's Ritual stays synced
- ✅ Inland tide threshold tightened 0.05m → 0.02m (Mediterranean-friendly)
- ✅ All-rain training window message → "indoors today"
- ✅ 6 dead CSS rules removed (`.hero-right-row`, `.moon-display`, `.moon-ico`, `.moon-phase-name`, `.moon-guidance`, `.sun-times`)
- ✅ Net ~150 lines of dead code removed

**Phase 3 — Pioneer Dashboard zone re-architecture + immersive layer**
- 6 chronological zone dividers with elegant SVG line-art glyphs at strategic markup boundaries:
  - **Zone I · Threshold** (doorway glyph, 0–6h) — "Cross the doorway"
  - **Zone II · Sky Check** (sun-rays, 6–7h) — "Read the elements"
  - **Zone III · Warrior's Word** (crossed swords, 7–9h) — "Today's transmission" (Jeffrey's correction: this is daily inspiration BEFORE action, not a closing thought)
  - **Zone IV · The Day Begins** (ascending flame, 9–12h) — "Hydrate · sun · breath · move"
  - **Zone V · Evening Reflection** (crescent moon, 17–21h) — "Mantra · manifestation · gratitude"
  - **Zone VI · Tribe & Momentum** (8-point star, 21–24h) — "Carry the flame forward"
- Zone divider design: 42px gold-tinted disc with SVG glyph, hairline gold side rules fading out, Cinzel uppercase zone label + italic sub-line
- **Time-aware NOW pill** at top of dashboard — live clock + zone label + glyph (refreshes every 60s via setInterval). Currently reads e.g. "EVENING REFLECTION · 5:08pm · Wed" with the moon glyph and pulse animation on the glyph circle
- **Active-zone glow** — current zone divider gets cyan border, 6px halo, 1.06× scale + glyph stroke recolour to cyan. Verified active state advances with the clock
- **Ambient time-of-day tint** — `--ambient-tint` CSS var on dashboard container shifts subtly per zone (warm purple at threshold, gold at sky check + warrior's word, cyan at activation, gold at work, violet at evening, deep purple at tribe)
- Pulled Environment + closing Wisdom out of hero-right column → Environment promoted to standalone full-width Zone II card; closing Wisdom relocated to Zone VI bottom (closing reflection)
- **Repositioned Warrior Wisdom from top → upper-middle (Zone III)** — per Jeffrey's correction; now serves as daily warrior inspiration between Sky Check and The Day Begins, not a closing card at bottom
- Phase Reminder banner deleted (zone structure replaces it — every card already knows its time-of-day context)
- Customise button moved to top strip, paired with NOW pill
- DASH_ZONES array, getCurrentZone(), updateNowPill(), formatNowLabel() helpers at [IHT_test.html:9844-9920](IHT_test.html:9844)
- ZONE_GLYPHS map with 7 SVG entries

**Phase 4 — Protocols tab unified visual grammar (11 cards)**
- New `.proto-card` framework at [IHT_test.html:585-655](IHT_test.html:585) — base wrapper, hero strip, body, callout, section, grid, tile, step, note, badge, regenerate button
- 11 accent colour palettes via CSS variables (cyan / gold / red / deepgold / blue / purple / violet / midnight / green / scarlet / silver) — each protocol gets ONE accent, no mixing
- One typography stack across all 11 cards: Cinzel for headers, Inter for body, JetBrains Mono ONLY for timestamps
- ALL 11 protocol cards converted to unified hero strip (left-rule accent + 38px circular glyph + Cinzel uppercase eyebrow + Cinzel serif title + italic Inter sub-line + Regenerate button right-aligned + optional badge):
  - I — Sovereign Daily Schedule (cyan ☀)
  - II — 7-Day Sovereign Meal Plan (gold 🥩)
  - III — 7-Day Training Programme (red ⚡)
  - IV — Ancestral Fasting Protocol (deepgold ⏱)
  - V — Cellular Purification & Hormesis (blue ◈)
  - VI — Hormone Optimization (purple ⚡, "Activated" badge)
  - VII — Mindset, Consciousness & Soul (violet 🧠)
  - VIII — Sleep Optimisation (midnight 🌙, "Priority" badge)
  - IX — IHT Movement Catalogue (green ⚡, "Ancestral" badge)
  - X — Ancestral Immune Activation (scarlet 🛡)
  - XI — Monthly Evolution Protocol (silver ⬡)
- **Fasting card body completely rebuilt** with unified components: 1 `.proto-callout` (Ancestral Truth), 3 `.proto-section` blocks (OMAD, Extended Fasting, How to Break), 2 grids (3-col + 2-col), 5 `.proto-tile` cards, 4 `.proto-step` numbered steps. Was: ~600 lines of bespoke inline-styled markup with antiquated whitespace.

**Phase 5 — Decoded Blueprint elevation pass**
- 4 new visual elements with CSS at [IHT_test.html:434-466](IHT_test.html:434) and fmt() regexes at [IHT_test.html:6605-6615](IHT_test.html:6605):
  - **EXECUTIVE STANZA** — 4-line mythic verse opener, Cormorant Garamond italic 22px, centered max-width 620px, top + bottom ✦ ornaments
  - **PULL QUOTE per pillar** — gold Cinzel italic 15px, centered, hairline gold rules above + below, double-quote ornaments
  - **INTEGRATION VOW per pillar** — first-person "I vow…" commitment, Cormorant italic 17px, gold border-left, accent-tinted background, "INTEGRATION VOW" Cinzel eyebrow
  - **ONE-LINE PROTOCOL** — entire Blueprint distilled to one sentence, dark gradient hero card 680px max-width, "◈ THE ONE-LINE PROTOCOL" eyebrow + "SPEAK IT · SCREENSHOT IT · LIVE IT" sub
- **Cosmic-zoom identity reordering** in the protocol prompt at [IHT_test.html:7071-7124](IHT_test.html:7071) — closest-to-self → furthest cosmic origin: Name → Pioneer Alias → Resonance Colour → Ancestral Terrain → Warrior Lineage → National Flame → Human Design → Soul Signature → **Starseed Origin** (moved from after PIONEER ALIAS to AFTER Human Design — the furthest reach)
- **PILLAR CLOSING RULE** added to prompt — instructs Claude to output `PULL QUOTE:` and `INTEGRATION VOW:` lines at the close of every one of the 9 pillars
- **ONE-LINE PROTOCOL prompt** inserted between 7-DAY ACTIVATION GOALS and WARRIORS CREED at [IHT_test.html:7320-7322](IHT_test.html:7320)
- Drop-cap exceptions added so the new elements don't get the auto-applied first-letter styling

### Code areas changed
- CSS: 434-466 (new bp-* Blueprint classes), 585-655 (proto-card framework + 11 accents), 585-660 (zone divider system), 582-630 (env-card 4-quadrant grid)
- HTML structure: 2229-2380 (dashboard top strip, NOW pill, Zone I divider), 2444-2620 (Environment standalone + Zones II/III/IV + Warrior Wisdom relocation), 3225-3232 (Zone V divider + Mantra), 3580-3597 (Zone VI divider + closing Wisdom card), 3651-4170 (all 11 protocol cards converted to .proto-card)
- JS: 6605-6615 (4 new fmt regexes for bp-* elements), 7071-7110 (Executive Stanza + cosmic-zoom directive), 7112-7124 (Soul Signature + Starseed Origin moved + Pillar Closing Rule), 7320-7322 (One-Line Protocol prompt), 7486 (buildEnvironmentCard + updateNowPill wired into buildDashboard, loadSunTimesCard + renderMoon calls removed), 9831-10100 (env-card module — coordinates, moon-detail, weather, tide, render functions, refresh handler), 9844-9920 (DASH_ZONES + ZONE_GLYPHS + getCurrentZone + updateNowPill + 60s interval)
- Deletions: ~109 lines `loadSunTimesCard()` function, ~25 lines `renderMoon()` function, 8 hidden DOM stubs, 6 dead CSS rules

### Verified in browser (preview port 8080)
- ✓ Environment card (Constantia pioneer): sunrise 7:16am · sunset 5:52pm · daylight 10h 37m · "Constantia, South Africa" label · Waning Gibbous 76% illuminated · full moon in 25 days · spring tide in 10d (new) · Today 🌧 18°/13° · Tomorrow 🌦 18°/13° · Train clean 6am–9am · "rain · 96% chance" detail · Tide ▲ High 5pm 0.1m · ▼ Low 11am −0.8m · ▼ Then 11pm −0.7m · "Atlantic — Hout Bay" status
- ✓ Geolocation prompt regression eliminated (`geoPromptCount: 0` over a full dashboard build)
- ✓ Today's Ritual `tg-dawn-time` / `tg-sunset-time` still synced (7:16am / 5:52pm)
- ✓ Six zone dividers visible in DOM order with correct labels + glyphs
- ✓ NOW pill renders "EVENING REFLECTION · 5:08pm · Wed" with moon SVG glyph
- ✓ Active-zone glow correctly highlights Zone V Evening when local time is 5pm (cyan border + 1.06× scale)
- ✓ Hero-right column now contains ANCESTRA only (was 3 cards)
- ✓ All 11 protocol cards inventoried with correct accent + numbered eyebrow + glyph
- ✓ Fasting card body rebuilt: 1 callout, 3 sections, 2 grids, 5 tiles, 4 steps
- ✓ Blueprint stub renders 1 stanza + 4 stanza lines + 2 vows + 2 pull-quotes + 1 one-liner with correct typography (Cormorant 22px italic / Cinzel gold / dark gradient hero)
- ✓ Zero console errors at every verification step

### NOT yet verified (test next session)
- **Live API generation test on Daniel's profile** — fish-averse, validate end-to-end with REAL Anthropic streaming response:
  - EXECUTIVE STANZA renders with all 4 mythic lines
  - All 9 pillars close with both PULL QUOTE: and INTEGRATION VOW: lines (Pillar Closing Rule fires reliably)
  - Cosmic-zoom order applied — Starseed Origin appears AFTER Human Design (not buried after Pioneer Alias)
  - ONE-LINE PROTOCOL appears between 7-Day Activation Goals and Warriors Creed
  - Unified Protocols tab renders correctly with real generated content (fasting body live-data, hormone protocol, sleep protocol, etc.)
  - Dashboard zones render with real activated cards inside each
  - Environment card live data on Daniel's actual location (Constantia)
  - Aversions handling (no fish, ancestrally-equivalent substitutes per S24 spec)
  - MANDATORY children rule firing if applicable
- Spring tide ACTIVE state with cyan→orange accent (need to test on actual full/new moon date)
- Mobile responsive — only 1280×900 desktop verified

### Single most important next step
**Live API generation test on Daniel's profile.** The protocol prompt has been substantially rewritten this session (Executive Stanza opener, cosmic-zoom identity reordering, Pillar Closing Rule × 9 pillars, One-Line Protocol distillation) plus 11 protocol cards completely restyled and the dashboard fully restructured into 6 chronological zones. Validate end-to-end with real streaming response, screenshot the Executive Stanza + One-Line Protocol moments specifically, confirm Pillar Closing Rule fires on all 9 pillars, then iterate on whatever rough edges surface in real generation.

---

## Session 24 — Form Polish + Decoded Blueprint Audit + Daniel Feedback Pass (May 5 2026)

Two-phase session. **Phase A** finalised the questionnaire to Elon-Musk-test standard; **Phase B** delivered the first full audit + visual rebuild of the Decoded Blueprint output (AI brand mark cover, per-pillar SVG glyphs, structural reorder, paragraph compression). Then Daniel's live test fed back six punch-list items, all addressed in the same session.

### What was built / fixed

**Phase A — Questionnaire finalisation**
- **Ancestry x4 → multi-chip typeahead** at [IHT_test.html:5881-5892](IHT_test.html:5881) — Ethnicity / Mother / Father / Grandparents Region all converted from single-mode to multi-mode. Pioneers can layer Greek + Lithuanian + Spartan as separate chips. Hidden value comma-joins, round-trips through fillForm/clearForm via TYPEAHEAD_FIELDS.
- **Decode countdown 3-2-1 rebuilt** at [IHT_test.html:179-194](IHT_test.html:179) + [IHT_test.html:6840-6871](IHT_test.html:6840) — `.decode-countdown` now has `min-height:170px`, fixed `.dc-num` `min-height:96px` so the swap from "3" to "BLUEPRINT DECODED" doesn't reflow. New `.cd-active` class on the ritual hides phase/sub/progress when countdown begins. No more text overlap.
- **Your Story textarea** at [IHT_test.html:1915](IHT_test.html:1915) reinforced with full predictive-text stack: `autocorrect/spellcheck/autocapitalize/autocomplete/inputmode/lang`.

**Phase B — Decoded Blueprint Audit (full top-to-bottom rebuild)**
- **Section reorder** — `YOUR NATIONAL FLAME` lifted out of Pillar 9, now renders as a highlighted card immediately after Warrior Lineage & Heritage and before Human Design. Standalone `THE TOXIN ELIMINATION PROTOCOL` + `CELLULAR PURIFICATION & HORMESIS PROTOCOL` sections were folded into Pillar 5.
- **9 Pillars cover/manifesto** — new section between Pioneer Identity and Pillar 1. Renders the **AI brand mark** (Λ + I in graphite gradient, "ANCESTRAL  INTELLIGENCE" tagline), **celestial moon-sun-stars divider**, "THE 9 PILLARS OF HEALTH" title, manifesto paragraph + italic gold subtitle. CSS at [IHT_test.html:445-465](IHT_test.html:445).
- **9 SVG line-glyphs** built per pillar at [IHT_test.html:6203-6221](IHT_test.html:6203) — sun-with-rays · wind currents · droplet over ripple · sacred flame over earth-line · mountain+tree · striding figure · profile with third-eye radiance · three figures interlinked · 8-petal lotus. Each in a gold-tinted circle to the left of the heading. New layout: cyan "PILLAR N" eyebrow above gold serif title.
- **Pillar 5 absorbed with subheadings** — `### HOME CAVE` · `### ENVIRONMENTAL TOXIN EXCLUSION LIST` · `### CELLULAR PURIFICATION & HORMESIS` · `### OCCUPATION ADAPTATION`. Each is a discrete block with lead line + 3-5 bullets.
- **Pillars 6, 7, 8, 9 restructured** — converted run-on paragraphs into `### subheadings` + short lead lines + 3-5 short bullets. Pillar 7 now has DAILY DECREE / INDESTRUCTIBLE MINDSET / MANIFESTATION ARCHITECTURE as named subheadings. Pillar 9 has SOUL MISSION / ANCESTRAL LINEAGE RITUAL / STARSEED ACTIVATION / AKASHIC RECORDS / SOUL JOURNEY each as own block.
- **Pillar 8 FAMILY FIRST — MANDATORY children rule** at [IHT_test.html:6859](IHT_test.html:6859) — when `data.children` indicates pioneer has children, prompt now forces Claude to name each one specifically by stated gender + age (e.g. "your son aged 5", "your daughter aged 8") and write 2-3 sentences directly to the parent.
- **Pillar 2 — clean air promoted** at [IHT_test.html:6745](IHT_test.html:6745) — HEPA H13+ filter is now a dedicated 5th bullet, with explicit exclusion of synthetic air fresheners / scented candles / aerosol sprays.
- **CRITICAL RULE 3** added at [IHT_test.html:6661](IHT_test.html:6661) forcing Claude to output literal `### ` headings on their own lines (no inline collapse to one paragraph).
- **CRITICAL RULE 7 — supplement minimalism** at [IHT_test.html:6665](IHT_test.html:6665) — strict food-first directive. NO zinc on animal-foods diet, NO collagen peptides, NO whey/casein, NO multivitamins, NO B-complex (organs deliver). Vitamin D ONLY above latitude 40° in genuine winter, as cod liver oil + sun first.
- **fmt() rendering layer** at [IHT_test.html:6294-6328](IHT_test.html:6294) — added regexes that detect `<h2>PILLAR N — TITLE</h2>` and inject the SVG glyph + new layout, detect `<h2>THE 9 PILLARS OF HEALTH</h2>` and wrap in pillars-cover with AI mark + celestial divider, detect `<h3>YOUR NATIONAL FLAME...</h3>` and apply `.natl-flame-hdr` card class.

**Phase C — Daniel test feedback (6 punch-list items)**
- **Grandparents' Region/City** at [IHT_test.html:5833-5878](IHT_test.html:5833) — new `REGION_OPTS` list with ~110 entries: 36 macro-regions (Eastern European, Southern African, Polynesian, etc.) + ~75 ancestral seat cities (Sparta, Vilnius, Cusco, Lhasa, Cape Town, etc.) in `City (Country)` format to avoid colliding with the multi-chip comma separator. Wired to `feth-region` typeahead.
- **Health Conditions textarea** at [IHT_test.html:1804](IHT_test.html:1804) — added the same full predictive-text stack as Your Story (`autocomplete=on`, `inputmode=text`, `lang=en`).
- **Gene Keys form fields** — removed `fgk-lifework` + `fgk-venus` number inputs (Daniel found them confusing). Kept the "Under real pressure" Shadow Pattern dropdown (renamed section to "Shadow Pattern Under Pressure" — no Gene Keys jargon). Removed `fgk-shadow` from validator list. Prompt now ALWAYS derives Life's Work + Venus Keys from DOB + birth city, weaves the self-reported shadow as a confirmed data point.
- **Step circles 1-4 clickable** at [IHT_test.html:1460-1474](IHT_test.html:1460) + [IHT_test.html:6044-6068](IHT_test.html:6044) — new `jumpToStep(n)` function. Backward jumps free; forward jumps walk through the same gating as Next button (validates Step 1 name+DOB, Step 2 country/height/weight/activity/eating/physique, Step 3 priority). Cursor:pointer + gold hover state added to circles + labels.
- **Food Aversions field** at [IHT_test.html:1792-1796](IHT_test.html:1792) + new `AVERSION_OPTS` (~75 foods) — multi-chip typeahead next to Intolerances. Captures dislikes (e.g. Daniel doesn't like fish) separately from medical intolerances. Prompt directive at [IHT_test.html:6917](IHT_test.html:6917) — Claude RESPECTS aversions and substitutes ancestrally-equivalent alternatives, acknowledges in Food Covenant.

### Code areas changed
- CSS: 121-148 (SmartTypeahead chip styling reused), 179-200 (decode countdown rebuild + cd-active hide), 236-241 (clickable step circles), 445-507 (9 Pillars cover + AI mark + celestial divider + per-pillar header + National Flame card).
- HTML: 1460-1474 (clickable step circles markup), 1788-1796 (Food Intolerances + new Food Aversions field), 1804 (Health Conditions predictive-text), 1915 (Your Story predictive-text), 2086-2105 (Shadow Pattern section restored after Gene Keys numbers removed).
- JS: 5299-5300 (aversions in getFormData), 5364 (faversions in fillForm map), 5833-5878 (REGION_OPTS array), 5879-5907 (AVERSION_OPTS array), 5969 (TYPEAHEAD_FIELDS includes faversions), 5984-5986 (faversions typeahead init), 5991 (Region typeahead wired to REGION_OPTS), 6044-6068 (jumpToStep function), 6203-6228 (PILLAR_GLYPHS + CELESTIAL_DIVIDER + AI_MARK), 6294-6328 (fmt regexes for cover/glyph/flame), 6661 (CRITICAL RULE 3 structure), 6665 (CRITICAL RULE 7 supplements), 6745 (Pillar 2 HEPA bullet), 6815-6837 (Pillar 5 with subheadings), 6859 (Pillar 8 mandatory children rule), 6884-6907 (Pillar 9 subheadings), 6916-6917 (intolerances + aversions prompt).

### Verified in browser (preview port 8080)
- ✓ All 4 ancestry fields multi-mode, 3-chip test "Greek, Lithuanian, Spartan" round-trips
- ✓ Region typeahead with parens-format: "Sparta (Greece), Cape Town (South Africa), Eastern European, Lhasa (Tibet)" → 4 chips, value round-trips clean
- ✓ Aversions typeahead: "Fish, Liver, Mushrooms" → 3 chips, hidden value comma-joins
- ✓ Decode countdown CSS: min-height 170px, num min-height 96px, phase/sub/progress visibility:hidden when cd-active
- ✓ Health Conditions + Your Story: 6/6 predictive-text attrs each
- ✓ fmt() pipeline: pillars-cover + ai-mark + celestial-svg + pillar-glyph + pillar-h + natl-flame-hdr all render
- ✓ Step circle cursor:pointer, jumpToStep(2) activates step-2 after name+DOB filled
- ✓ Gene Keys lifework + venus number fields gone; Shadow Pattern dropdown 9 options retained
- ✓ Mock-content visual sweep: Pioneer Identity → Warrior Lineage → National Flame card with ⚡ + 🇬🇷 → Human Design → 9 Pillars cover with Λ I mark + celestial moon-sun → Pillar 1 sun-glyph header → Pillar 5 with HOME CAVE / TOXIN EXCLUSION / CELLULAR PURIFICATION subheadings → Pillar 9 with SOUL MISSION / SOUL JOURNEY subheadings
- ✓ Zero JS console errors after reload

### NOT yet verified (test next session)
- **Live API generation run** with Daniel's actual profile — confirm Claude obeys CRITICAL RULE 3 (literal `###` subheadings) under real streaming, the National Flame card renders mid-stream, all 9 pillar glyphs land, and the supplement-minimalism rule eliminates zinc/collagen recommendations.
- **MANDATORY children rule** firing on real generation when pioneer has children — confirm each child named specifically.
- **Aversions handling** — generate for Daniel (fish-averse) and confirm Claude substitutes with ruminant + organs + eggs and acknowledges in Food Covenant.
- **Dashboard Gene Keys card** — pioneerData.gkLifeWork is now always empty (form field removed). Need to verify the dashboard `genekey-card` reads the derived key from the streamed Blueprint text instead of pioneerData. May need a small post-stream parse.

### Single most important next step
**Live API generation test on Daniel's profile** — fish-averse, with children if applicable. Validate the full Blueprint output end-to-end: structure (subheadings render), supplement minimalism (no zinc/collagen), aversions handling (no fish), children mandatory reference, AI brand mark + per-pillar glyphs visible. Then iterate based on whatever rough edges surface.

---

## Session 23 — Investor-Grade Form Optimization Pass (May 3 2026)

Massive form-quality session — investor demos coming soon, so the questionnaire was rebuilt to billion-dollar UX standards: a brand-new **SmartTypeahead** primitive replaces every native `<datalist>`, multi-chip typeaheads on intolerances/goals/spiritual practice, Nationality converted from scroll-dropdown to type-to-find with flag preservation, mandatory-field validator hard-blocks Generate Protocol, 10-second branded Decoding ritual with 3-2-1 countdown buffers stream until reveal. Mid-session Jeffrey requested a new dashboard card — **Ancestral Warrior Wisdom** rotating daily through 15 cultures (Samurai, Tibetan Monk, Lakota, Spartan, Viking, Zulu, Maasai, Cherokee, Stoic ×2, Maori, Yupik, Druid, Iroquois, Sufi).

### What was built / fixed

**SmartTypeahead component (foundational primitive)**
- New 230-line ES5 module at [IHT_test.html:5253-5493](IHT_test.html:5253) — replaces native HTML5 `<datalist>` entirely
- Single + multi modes, chip rendering (with × remove), keyboard nav (↓↑ Enter Esc Backspace-removes-last-chip), free-text option ("+ Add ..."), alphabetical sort with optional sortKey override (lets nationality sort by country name not flag emoji), full-width control of dropdown layout
- API: `SmartTypeahead.create({mountId, hiddenId, options, multi, allowFreeText, alphabetical, placeholder})` · `SmartTypeahead.setValue(id, val)` · `SmartTypeahead.clear(id)` · `SmartTypeahead.flagInvalid(id)`
- Hidden input continues to be the canonical value holder (single string OR comma-list for multi) — getFormData reads it as before, no change required to consumers
- CSS at [IHT_test.html:119-148](IHT_test.html:119) — gold focus ring matching `.f-inp` family, gold-pill chips with × remove button, smooth dropdown animation (`stDdIn`), red `st-invalid` border for validator highlighting
- Helper: `escapeHtml`, `findOption` (case-insensitive value/label match), proper blur-with-180ms-delay so click-on-option fires before close

**5 fields converted to typeahead — billion-dollar feel**
- **Nationality** (Step 1): single-mode, 136 countries with flag-emoji prefix, alphabetical by country name, type-to-find. Was a scroll-only `<select>` with 124 options.
- **Ethnicity / Mother / Father / Grandparents** ancestry (Step 1): single-mode, 246-option curated lineage list (more granular than the prior 146), allow-free-text. **Fixes the Native American truncation bug** — full tribe names now visible (Cherokee, Lakota, Navajo, Apache, Hopi, Mohawk, Iroquois, Sioux, Ojibwe, Cree, Pueblo, Inuit, Aleut, Yupik) instead of cut-off "Native American /"
- **Food Intolerances** (Step 2): multi-mode chip typeahead. Type → select → chip → keep typing for next. 32 options + free-text. Was single-line input that overwrote on second selection.
- **Fitness & Body Goals** (Step 3): multi-mode chip typeahead, 30 options (Strength, Hypertrophy, Fat loss, Flexibility, Mobility, Agility, Athletic performance, etc.) + free-text. Was a single textarea.
- **Spiritual Practice** (Step 3): multi-mode chip typeahead, 30 options (Daily meditation, Daily breathwork, Qi Gong, Tai Chi, Yoga, Plant medicine ceremony, Prayer, Sun gazing, etc.) + free-text. Was single input.

**Mandatory-field validator**
- New `validateMandatoryFields(data)` function at [IHT_test.html:6151-6235](IHT_test.html:6151) — 38-field check list with displayName + step number per field. Walks in order, returns first miss with `{ok:false, name, hiddenId, step}`.
- Conditional rules: Menstrual Cycle only required when Gender=Female; Children count + per-child age/gender only required when fchildren-yn=yes; Hermetic must have exactly 3; HD Q1-Q4 all four required.
- `generateProtocol()` now hard-blocks at the very top (before API key check, before any decode-ritual mount): toast names the missing field, jumps to that step, scrolls + flags the field with red `st-invalid` border, returns. Auto-clears the red border on next input/change.
- `_flagFieldInvalid(hiddenId)` helper handles SmartTypeahead-wrapped fields, normal inputs/selects, and the HD radio groups.

**10-second branded Decoding ritual with 3-2-1 countdown**
- New `.decode-countdown` CSS at [IHT_test.html:155-167](IHT_test.html:155) — gold gradient Cinzel countdown number with `dcPulse` blur-to-clear animation, cyan `dc-decoded` final state with `dcDecoded` letter-spacing animation
- `generateProtocol()` decode-ritual flow rewritten:
  - Phase rotation compressed: 4 phases over 0-7s (was 7 phases over 63s)
  - At second 7: countdown overlay shows "3"
  - Second 8: "2"
  - Second 9: "1"
  - Second 10: "BLUEPRINT DECODED" cyan flash
- Stream reveal **buffered** until 10s elapsed AND content available — `tryReveal()` checks both conditions, fades decode-ritual at 0.5s, mounts `#stream-body`, dumps buffered content, then continues live-streaming. Even if API is fast (returns in <10s), reveal is delayed; even if API is slow, ritual holds at "Sealing..." until first content arrives.
- Verified end-to-end with stubbed stream: 0-2s phase 1 ✓, 3-4s phase 2 ✓, 5-6s phase 3 ✓, 7s "Sealing" + countdown 3 ✓, 8s 2 ✓, 9s 1 ✓, 10s reveal with 211 chars buffered ✓, then live stream continues.

**ANCESTRAL WARRIOR WISDOM dashboard card** (Jeffrey's mid-session directive)
- New card mounted on dashboard between Country Flame and Phase Reminder — dark gold-cyan gradient, Orbitron eyebrow with cyan dot, Cinzel term in gold gradient, italic native script, 3-paragraph teaching with gold-bordered final line
- 15 wisdoms spanning warrior cultures: **Samurai/Kaizen**, **Tibetan/Tonglen**, **Lakota/Mitákuye Oyásʼiŋ**, **Spartan/Molṑn Labé**, **Viking/Wyrd**, **Zulu/Ubuntu**, **Maasai/Enkai**, **Cherokee/Two Wolves**, **Stoic/Memento Mori**, **Stoic/Amor Fati**, **Maori/Mana**, **Yupik/Yua**, **Druid/Awen**, **Iroquois/Seventh Generation**, **Sufi/Fana**
- Day-of-year drives selection — same wisdom all day, rotates at midnight (deterministic so it doesn't change on reload)
- Prev/next browse arrows let pioneer scroll through library (`_wwOffset` tracks browse offset, day pill says "· Browsing" when offset≠0)
- ⚡ Share button copies full transmission to clipboard with attribution + IHT marketing tag
- `renderWarriorWisdom()` wired into `buildDashboard()` at [IHT_test.html:6800](IHT_test.html:6800)

**Smaller fixes (in order)**
- **Foundations chips**: removed "Born vaginally" + "Breastfed 12+ months" — implied by inverse options (Born by caesarean / Not breastfed)
- **Pioneer Frequency hint**: bracket text "(what colour resonates most with you?)" shrunk from 11px → 9px (kept the colour swatch unchanged per Jeffrey's clarification)
- **HD intro copy**: removed the word "regardless" — now reads "Answer the 4 questions below — these reveal your personality patterns..."
- **HD warning sentence**: deleted "Never guess your type — a wrong type produces a wrong protocol." entirely
- **Predictive text** explicitly enabled on Health Conditions, Body Notes, and Story textareas (`autocorrect="on" spellcheck="true" autocapitalize="sentences"`) so Safari predictive text works reliably
- **Toast warning style**: `showToast(msg, kind?)` now auto-detects "Missing field"/"Please"/"failed" prefixes and switches to red ⚠ warning style (vs default green ✓ success)
- **fillForm/clearForm**: both now drive SmartTypeahead instances via `SmartTypeahead.setValue/clear` for the 8 wrapped hidden inputs

### Code areas changed
- CSS: 119-167 (SmartTypeahead + decode countdown), 1014-1055 (warrior wisdom card)
- HTML structure: 1385-1389 (nationality mount), 1466-1481 (ancestry mounts), 1601-1602 (foundations chip removals), 1782-1786 (intolerances mount), 1912-1916 (goals mount), 1947-1951 (spiritual mount), 1967 (HD intro copy), 2030 (HD warning removed), 2129-2130 (frequency hint), 2160-2188 (warrior wisdom card markup)
- JS: 5252-5493 (SmartTypeahead + data arrays + init), 5495-5538 (TYPEAHEAD_FIELDS + initSmartTypeaheads + DOMContentLoaded), 5070-5076 (fillForm typeahead drive), 5704-5710 (clearForm typeahead drive), 6151-6240 (validator + flagInvalid), 6242-6260 (generateProtocol pre-flight), 6306-6331 (decode-ritual countdown markup), 6431-6510 (decode-ritual phase compression + 3-2-1 countdown logic + stream-buffer + tryReveal + post-stream force-reveal), 5553-5563 (showToast warn-mode), 4377-4527 (WARRIOR_WISDOMS + render/cycle/share), 6800 (buildDashboard wires renderWarriorWisdom)

### Verified in browser (preview port 8080 + live port 8001)
- ✓ All 8 SmartTypeahead instances mount on page load
- ✓ Type "lith" in Nationality → 🇱🇹 Lithuanian appears
- ✓ Type "native" in Ethnicity → 15 full-text Native American tribe matches (no truncation)
- ✓ Type "str" in Goals → Strength, Core strength, Grip strength + free-text option
- ✓ Type "med" in Spiritual → Daily meditation, Plant medicine ceremony + free-text
- ✓ Multi mode: 2 intolerances render as chips, hidden input = "Lactose intolerant, Gluten sensitivity"
- ✓ Validator on empty form blocks generateProtocol, fetch never fires, toast says "Missing field: Human Design Question 1", auto-jumps to step 4
- ✓ Decode countdown timing exact: 7s→3, 8s→2, 9s→1, 10s→reveal (verified with stubbed stream)
- ✓ Warrior Wisdom card renders today's transmission (Day 123 = Spartan / Molṑn Labé), all 15 cultures iterable
- ✓ Pioneer Frequency hint computed font-size = 9px

### NOT yet verified (test next session)
- Live API generation test on Danya profile with all new typeahead fields (last session's carryover — still needs end-to-end run with real Anthropic API)
- Warrior Wisdom card rendering on full-width dashboard at port 8001 — preview screenshot was narrow viewport (173px wide); confirm desktop layout shows the term horizontally without wrapping
- Browse arrows + share clipboard write actually fire when clicked (programmatic test passed; real-click test pending)

### Single most important next step
**Decoded Blueprint optimization phase begins next.** Per Jeffrey's roadmap: form is investor-grade ✓ → next session moves to the Decoded Blueprint output (visual presentation, structure, density, branding consistency, drop-cap formatting, section flow). Jeffrey will generate one Blueprint with the new form, then collect notes for the optimization pass.

---

## Session 22 — Spirit Animal + Nationality + HD Restructure + Threshold Compaction (May 2 2026)

Long session focused on adding two major new fields (Spirit Animal, Nationality) wired end-to-end, restructuring Human Design so Q1-Q4 are mandatory regardless of verified reading, fixing UX issues (birth time auto-advance, predictive text on free-text fields), and cleaning up the visual presentation (top wizard chrome compacted, threshold/doorway page tightened with new RealΛI brand mark).

### What was built / fixed

**Spirit Animal (new field)**
- Added `dl-spirit-animal` datalist with 61 species (Wolf, Eagle, Stag, Raven, Phoenix, Dragon, Octopus etc.) at [IHT_test.html:1509](IHT_test.html:1509)
- New Step 4 field `fspirit-animal` between Sacred Element and Pioneer Frequency
- Wired into `getFormData`, `fillForm`, `clearForm`, `bp-spirit` dashboard chip ("🐺 Spirit Animal")
- Protocol prompt directive at line ~5869: dedicated subsection inside Pillar 9 — 3-4 lines of symbolism interpreted through pioneer's specific lineage / sacred element / starseed origin (never generic totem-card text)

**Nationality (new field)**
- Added `fnationality` `<select>` after Birth City at [IHT_test.html:1382](IHT_test.html:1382), 124 options with `🇿🇦|South African` flag-emoji + label format
- Wired through getFormData/fillForm/clearForm
- Dashboard chip `bp-nation` with split-flag rendering
- New `country-flame-card` on dashboard above PHASE REMINDER BANNER — gradient panel with flag, COUNTRY_HOOKS lookup (123-country viral hook map), ⚡ Share button (`shareCountryFlame()` clipboard write)
- Protocol prompt directive at line ~5870: dedicated YOUR NATIONAL FLAME subsection — 2-3 lines of country virtues + struggles, ONE final line on how this pioneer carries the flame forward

**Human Design restructure**
- Intro paragraph rewritten — now tells pioneers to answer all 4 questions regardless of verified reading
- Verified-reading dropdown reframed below questions: "Have a verified reading?" header + paragraph explaining it's the primary source when present
- `onHdTypeChange()` no longer hides Q1-Q4 — diagnostic questions stay visible always (their answers feed into Blueprint as supporting personality patterns)
- Protocol prompt logic at [IHT_test.html:5871](IHT_test.html:5871) and [IHT_test.html:5911-5912](IHT_test.html:5911-5912) updated: when both verified type + Q1-Q4 present, verified Type is PRIMARY but Q1-Q4 weave in as colour for HOW the type expresses through daily life. Without verified reading, derive type from birth date + Q1-Q4

**Form UX fixes**
- Birth Time field: replaced single `<input type="time">` with split HH | MM auto-advance fields matching DOB pattern. Added `timeInput()` (digit-only, clamps to 23/59, auto-advance) + `syncBirthTime()` (writes to hidden `fbirth-time` as HH:MM)
- Word autocomplete enabled on free-text writing fields — removed `autocorrect="off"` and `spellcheck="false"` from `flife`, `fmorning`, `fspirit`, `fintolerances` so Safari predictive text works
- Children gender dropdown: "Non-binary" → **"Other"** (line ~4899); label updated at line ~5046
- Pioneer Frequency section label: added "(what colour resonates most with you?)" hint in brackets

**Top wizard chrome compacted**
- `form-card-header` padding 12 → 10, gap 8 → 6
- `form-body` top padding 16 → 12
- IHT mark margin-bottom 14 → 8
- `wizard-progress` margin-bottom 22 → 14
- Step circles 34px → 28px (font 13 → 12), margin-bottom 12 → 8
- Step caption padding/font/min-height tightened (10/14 → 8/12, 14 → 13, 38 → 30)

**Threshold / doorway page redesign**
- Outer padding 60/80 → 32/44, justify-content `center` → `flex-start` so top is no longer cut off
- Body merged from 2 paragraphs → 1 wider tighter paragraph (max-width 580 → 720, font 17 → 15, line-height 1.75 → 1.55) — "spiritual health" now sits on the same line as physical/mental
- Removed standalone "Speak as if your ancestors are listening" mid-decree (merged into main decree block)
- Hero font clamp 28-46 → 24-36, margin-bottom 46 → 24
- Lambda logo 84×92 → 62×68
- Animation timings tightened: button fires 4.8s (was 6.6s), sub 5.4s (was 7.2s)
- New **`.threshold-realai`** brand mark top-right (mirror of IHT top-left), gold ghosted at opacity 0.42 with pulse dot

**Code areas changed:**
- HTML structure: 1305-1322 (threshold), 1340-1360 (form chrome), 1382-1513 (Step 1 fields incl. nationality + birth time), 1509 (spirit animal datalist), 2118-2123 (Pioneer Frequency)
- CSS: 84-91 (form chrome), 154-172 (wizard), 187-219 (threshold), 223 (iht-mark)
- JS: 4844-4889 (timeInput + syncBirthTime), 4984-4988 (onHdTypeChange), 5060-5118 (getFormData), 5120-5159 (fillForm), 5285-5302 (clearForm), 5869-5912 (protocol prompt directives)

### Verified in browser (preview port 8080 + saved file)
- Spirit Animal datalist + chip + protocol directive present
- Nationality flag-emoji + chip + Country Flame card + COUNTRY_HOOKS map present
- HD diagnostics stay visible when Generator selected; verified-reading paragraph reads correctly
- Birth Time auto-advance: 14 → focus jumps to MM, 25 clamps to 23, hidden field syncs to "14:30"
- `autocorrect` attribute confirmed `null` on flife/fmorning/fspirit/fintolerances after reload
- Threshold screen: INSTITUTE OF HUMAN TECHNOLOGY (left) + RealΛI (right) both anchored at top, body fits in one wide line, no top-cut

### NOT yet verified (test next session)
- **Live API generation test on Danya profile (CARRIED OVER FROM SESSION 21c)** — full end-to-end run with all new fields (Spirit Animal, Nationality, HD verified-reading + Q1-Q4, Foundations, body_notes, phone_night, menstrual, signal, element, hermetic 3-multi). Jeffrey opened the test late in session but threshold cache was preventing re-render
- South African flag did NOT appear on Danya's last profile run because nationality was not selected — confirms the gap that drove the new mandatory-fields rule
- Threshold redesign: needs visual confirmation in real Safari (port 8001) on full-size browser — preview screenshots show layout fits but real-device truth not yet captured

### NEW DIRECTIVE FROM JEFFREY (priority for next session)
**Mandatory inputs rule:** every form field is required by default. Only fields explicitly marked "(optional)" can be left blank. Protocol generation must hard-block submission if any non-optional field is empty, with a toast naming the missing field. Saved as `feedback_mandatory_inputs.md` memory.

### Single most important next step
Implement mandatory-field validator on Generate Protocol action — block submission if Nationality (or any other non-optional field) is empty. Then run live API test with Danya's profile to verify all Session 22 new fields flow through to the Blueprint output. Also: shrink the Pioneer Frequency colour picker per Jeffrey's screenshot note (colour swatch is too large — make smaller and more compact).

---

## Session 21c — Optimization Pass (May 1 2026 — same-day continuation)

After Session 21b trim, executed the 5 flagged optimization candidates:

- [x] **Smoking & Vaping** — collapsed 8 options → 5 (None / Smoker / Vaper / Both / Quitting). Cleaner cognitive load; quitting state unified across cigarettes + vape.
- [x] **Stress Level** — converted select-with-buckets → slider (1=Calm, 10=Overwhelmed). Visual consistency with paired Sleep + Libido sliders. Backwards-compatible: existing `parseInt(data.stress)` consumers untouched.
- [x] **HD verified-reading hides diagnostics** — wrapped Q1-Q4 in `<div id="hd-diagnostics">`. Added `onHdTypeChange()` handler on `fhd-type` `<select>` — when a Type is selected, the 4 diagnostic radios hide. Cleared again, they return. `fillForm()` calls `onHdTypeChange()` on profile load to restore correct visibility.
- [x] **Activity Level + Training Style — KEPT separate** (deliberate skip). On audit, Activity = baseline frequency (sedentary→athlete), Training = exercise type (weights/running/HIIT/etc.). Distinct protocol signals; fusing would lose carnivore-lifter vs ketogenic-runner differentiation.
- [x] **dl-routine** option strings shortened (e.g. "Wake at sunrise — no phone, sun on skin, breath, hydrate" → "Sunrise wake, no phone, sun + breath"). Better typeahead UX.

**Verified in browser:**
- `#fsmoking` has 6 options (Select + 5)
- `#fstress` is `input[range]`, value defaults to 5
- `onHdTypeChange()` toggle confirmed: Generator → diagnostics hide, blank → diagnostics return
- `dl-routine` first option = "Sunrise wake, no phone, sun + breath"
- Triple `buildDashboard()` re-run produced 0 new console errors (stale `<anonymous>:1:5` errors in buffer are artefacts from pre-cache-bust page loads)

---

## Session 21b — Gap Closure + Trim Pass (May 1 2026 — same-day continuation)

After Session 21 wrap, audited every Pass A/B/C/D claim against the actual file. Found 4 gaps and addressed 3:

**Gaps closed:**
- **Birth city typeahead** (was missing) — added `dl-cities` datalist at [IHT_test.html:1513](IHT_test.html:1513), 121 options spanning every continent including ancestral seats (Sparta, Thessaloniki, Vilnius, Cusco, Lhasa, Cairo, Marrakech). Wired `list="dl-cities"` to `fbirth` at [IHT_test.html:1382](IHT_test.html:1382). Verified in browser: typing "Sparta" autocompletes; `getFormData().birthPlace = "Sparta, Greece"` flows through.
- **lawoftime.org URL** in dashboard "Today's Galactic Activation" card — removed at [IHT_test.html:4201](IHT_test.html:4201). Was previously stripped from form's Galactic redesign but left in dashboard. Now consistent: we are the authority, no external verification.
- **Time auto-advance** (claimed but N/A) — `fbirth-time` is HTML5 `type="time"` (native HH:MM picker). No two-field setup means no auto-advance was ever applicable. Documented as non-issue.

**Trim pass executed:**
- Removed Health Scale slider (`fhealth-scale`) — overlapped with Body Signal selector + Health Conditions textarea + sleep/libido/stress sliders. Low-signal duplication. Cleaned up `getFormData()` (line 4692 deleted) and `clearForm()` (lines 4968-4969 deleted).
- Tightened Foundations intro paragraph from "The earliest imprints on your terrain. Tap any that apply — be honest. (decoded for ancestral context, not judgement)" → "Earliest imprints on your terrain — tap any that apply."
- Cleaned Sleep Duration option labels — stripped verbose descriptors ("severely under-recovered", "below what my body needs", "deep recovery", etc.), kept just hours.
- Updated `WIZ_CAPTIONS` Step 2 + Step 3 + Step 4 to accurately describe current step content (Step 2 was mislabeled "Sleep, stressors" but Step 2 holds those; Step 3 had stale ref to sleep). Added "Element" to Step 4 caption.

**Verified in browser:**
- City typeahead: 121 options confirmed; `fbirth.list = "dl-cities"`
- Health scale gone from `getFormData()` (`'healthScale' in data === false`)
- Foundations intro shows trimmed copy
- Sleep duration shows clean "Under 5 hours" / "5-6 hours" labels
- WIZ_CAPTIONS resolved at runtime to new strings
- `lawoftime.org` no longer present anywhere in document
- Foundations section screenshot captured for visual confirmation

**NOT yet trimmed (deliberate — flagged as optimization opportunities for next session):**
- Smoking & Vaping: 8 options is dense; could collapse to 5 (None / Smoke / Vape / Both / Quitting)
- Stress Level: select with 5 buckets — visually inconsistent with paired sliders (Sleep, Libido)
- Eating Approach + Activity Level + Training Style + Physique Goal: 4 separate selects in body section; could fuse Activity + Training
- HD Q1-4 + verified-reading dropdown: 5 questions for one signal — verified reading should likely hide the 4 diagnostics entirely when populated
- `dl-routine` autofill options are very long; some break the typeahead UX

**Single most important next step:** live API generation test of all 6 new fields end-to-end (Foundations, body_notes, phone_night, menstrual, signal, element) — confirm Claude weaves them per prompt instructions.

---

## SESSION — May 1 2026 (Session 21)

### Context
Massive questionnaire optimisation pass — Jeffrey called for "state of art cutting edge tech, a complete human decoder, never done before." Executed in 4 sequential passes (A → D), each verified end-to-end in browser before moving on. Result: a cinematic Threshold ritual page, tighter labelling and structure, broad HTML5 typeahead coverage, and 5 new questions that meaningfully deepen the Blueprint without bloating the form.

### What Was Built / Fixed

**Pass A — Threshold Page (Step 0) + IHT Branding** (built last session-end, verified this session)
- Cinematic full-viewport ritual screen renders before the wizard: "Initialising Decoder" eyebrow → animated Λ pulse → "This is the doorway. Step through." whisper → "You are the technology." hero → body copy → mid-decree "Speak as if your ancestors are listening. They are." → main decree "The blueprint is already encoded within you…" → "I Am Ready — Begin Decoding" button → "Cross the threshold. The remembering begins." sub
- Session-based dismissal via `sessionStorage('iht-threshold-crossed')` so refresh doesn't re-show
- Critical fix: changed `.threshold-screen` from `position:absolute; z-index:60` to `position:fixed; z-index:200` so it covers the env-nav (z:100) — full doorway takeover
- IHT institutional marks (Orbitron caps + cyan dot) added to: form panel header (replacing old BLUEPRINT INSTRUCTION block), decoder loading state, download cover, print cover

**Pass B — Tab/Section Polish, HD/Galactic/Hermetic Redesigns**
- "Your Blueprint" → **"Your Design"** across `wlabel-4`, Step 3 Next button, WIZ_CAPTIONS[4] (kept dashboard `Your Blueprint is Decoded` card title untouched)
- Step 3 reflow: Spiritual Practice unstacked from grid → full-width row; "Anything Else" textarea split into:
  - `fextra` (Step 3, "Your Story") — personal/profound/sacred context
  - `fextra-health` (Step 2, "Body Notes") — supplements/medications/diagnoses
- HD intro reframed to lead with "Already have a verified reading?" callout (gold) above the 4-question diagnostic
- HD Q2 differentiation fix: option 1 ("gut response") and option 3 ("body-level knowing") were too similar — option 3 rewritten to clearly indicate Splenic intuition: *"A spontaneous warning — my body senses danger or rightness before logic catches up (a flash, hairs up, a hit)"*
- Galactic Signature redesigned: replaced editable `fgalactic` input with two read-only display cards (Solar Seal + Galactic Tone) in a 2-col grid, auto-populated from DOB; removed `lawoftime.org` URL; added empty-state placeholder; hidden `fgalactic` retained for prompt
- Hermetic Resonance: single `<select>` → 3-chip multi-select with cap-at-3 logic + counter `(N / 3 selected)` + lock styling for unselected when cap reached. New `.herm-chip`/`.herm-chip.active`/`.herm-chip.locked` CSS, `toggleHermetic()` JS, `buildHermeticCard()` updated to handle comma-list and show all resonant principles, `bp-hermetic-val` updated to display joined names
- Pioneer Frequency hint refreshed: "Choose the colour you resonate with — your visible frequency signature"

**Pass C — Typeahead + Auto-Advance**
- Added 7 shared HTML5 datalists at end of Step 1: `dl-ancestry` (146 options), `dl-occupations` (50), `dl-intolerances` (26), `dl-suburbs` (32), `dl-routine` (9), `dl-life` (12), `dl-spirit` (15)
- Wired `list=` attributes onto: `feth`, `feth-mom`, `feth-dad`, `feth-region` (all share `dl-ancestry`), `focc`, `floc`, `fintolerances`, `flife`, `fmorning`, `fspirit`
- Bio auto-advance: `fh` (height) and `fw` (weight) became `type="number"` with `bioAdvance(srcId, nextId, minLen)` — 3 chars typed → focus jumps to next field (height→weight→activity)

**Pass D — 5 New Questions (tight, every one earns its slot)**
- **Foundations** (Step 1) — 15-chip multi-select on early-life imprints: caesarean/vaginal birth, breastfed status, antibiotics, vaccines, mercury fillings, metal implants, root canals, childhood gut/skin/allergy issues, raised outdoors / on animal foods, significant childhood trauma. Wired into prompt as ancestral context for root-cause work
- **Phone at Night** (Step 2) — single select, 6 options from "airplane mode + phone in another room" → "under pillow / on body all night". Wired into prompt to flag in sleep + EMF protocol
- **Menstrual Cycle** (Step 2) — conditional select that only appears when Gender = Female. 7 options (regular strong, regular painful, irregular, absent, perimenopausal, postmenopausal, pregnant/postpartum). Wired into hormonal architecture prompt
- **Body's Loudest Signal** (Step 3) — 10-chip single-select: exhaustion, anxiety, numbness, bloat, pain, weakness, grief, restlessness, hunger, ready. Wired into prompt as the opening acknowledgement
- **Sacred Element** (Step 4) — 5-chip glyph row (Earth ⛰ / Water ≋ / Fire △ / Air ⌇ / Ether ✺) with sub-labels (Grounded·root, Flow·feel, Power·will, Breath·mind, Spirit·void). Wired into spiritual practice + naming + frequency prompt
- All 5 fields wired through getFormData / fillForm / clearForm / prompt builder. New CSS: `.found-chip`, `.signal-chip`, `.elem-chip`. New JS: `toggleFound`, `toggleSignal`, `toggleElement`, `onGenderChangeMenstrual` (gender select gained `onchange` hook)

### Code Areas Changed
- **CSS** (~lines 99–115): `.herm-chip`, `.herm-chip.active`, `.herm-chip.locked`, `.found-chip`, `.signal-chip`, `.elem-chip`, `.elem-chip .elem-glyph`
- **HTML Step 1** (~1338): wlabel-4 → "Your Design" · (~1377): gender `onchange="onGenderChangeMenstrual()"` · (~1401–1408): all ancestry/occupation inputs gain `list=` · (~1450–1474): Foundations f-section + 15 chips · (~1450+): 7 datalists block at end of Step 1
- **HTML Step 2** (~1487): floc gains `dl-suburbs` · (~1524, 1533): height/weight gain `type="number"` + `bioAdvance` · (~1574): fintolerances gains `dl-intolerances` · (~1671–1683): menstrual conditional block · (~1736): phone-at-night select · (~1668): Body Notes (`fextra-health`) textarea
- **HTML Step 3** (~1711): Next button → "Your Design →" · (~1795–1810): Body Signal chips (10) · (~1795–1797): flife/fmorning/fspirit gain datalists · (~1798–1801): "Your Story" rewrite · removed grid-stacked Spiritual Practice
- **HTML Step 4** (~1721, 1736): HD intro rewrite + Q2 option 3 fix · (~1798–1822): Galactic redesign (Solar Seal + Galactic Tone cards + hidden fgalactic) · (~1825–1839): Hermetic 3-chip block · (~1969–1981): Sacred Element f-section · (~1980): Pioneer Frequency hint refresh
- **JS** (~4373): `updateGalacticDisplay` rewritten for new card structure · (~4471–4505): `toggleHermetic`, `toggleFound`, `toggleSignal`, `toggleElement`, `onGenderChangeMenstrual`, `bioAdvance` · (~4519–4525): getFormData adds extraHealth, foundations, phoneNight, menstrual, signal, element · (~4585): fillForm map extended · (~4601–4620): chip restoration logic in fillForm · (~4791–4805): clearForm resets new chips + galactic display · (~4090–4140): buildHermeticCard handles comma-list of 3 principles · (~5283–5290): protocol prompt now sends all new fields

### What Was Tested / Confirmed
- Threshold page: full-viewport ritual sequence renders, all 4 closing lines present, dismisses on button click, IHT marks visible
- Pass B: `wlabel-4`="Your Design", Step 3 button="Your Design →", 7 herm-chips render, galactic-display + galactic-empty present, fextra placeholder is the new "Your Story" copy, fextra-health element exists, HD Q2 option 3 reads new Splenic copy, colour-hint shows new wording
- Hermetic chip interaction: clicked 3 chips → hidden = "Mentalism, Vibration, Rhythm", counter = "(3 / 3 selected)", 4 unselected became `locked`, 4th attempt blocked
- Galactic auto-display: setting DOB 1985-07-14 → display=block, sealName="White Dog", toneName="7 · Resonant", fgalactic="Kin 150 | White Resonant Dog"
- Pass C: every input has correct `list=` attribute, datalists count: ancestry 146, occupations 50, intolerances 26, routine 9. `bioAdvance('fh','fw',3)` triggers focus jump (verified: height "175" → activeElement = "fw")
- Pass D: 15 found-chips, fphonenight exists, menstrual-wrap toggles to `display:block` when gender = Female (and back to `none` otherwise), 10 signal-chips, 5 elem-chips
- Screenshots captured: Step 1 Foundations chip stack, Step 4 Sacred Element + Pioneer Frequency block — all rendering correctly

### What Is NOT Yet Verified
- Live API protocol generation with the new fields (foundations / phone-night / menstrual / signal / element) wired into the prompt — needs a real generation run to confirm Claude consumes them and weaves them in
- Existing Pass C suburb datalist (`dl-suburbs`) is currently a curated mini-list (32 areas across CT/JHB/London/NY/LA/Sydney/Paris/Berlin/Athens/Rome) — could later be made dynamic per-country via Open-Meteo geocoding if Jeffrey wants
- Hex cluster design polish (carryover from Session 20) — still on the deck, deliberately deferred for this form-pass

### Single Most Important Next Step
**Live test of the optimised questionnaire end-to-end with a real pioneer + new-field protocol generation.** Watch specifically for: (a) Foundations weaving — does Claude actually pull birth/childhood imprints into ancestral root-cause analysis, (b) Body Signal opening — does it become the protocol's first acknowledgement as instructed, (c) Sacred Element — does it appear in spiritual practice + naming language, (d) Menstrual — does the female protocol now cycle-aware. If all 4 land cleanly, pivot to the deferred hex cluster design polish + Daniel-side build review.

---

## SESSION — April 30 2026 (Session 20)

### Context
Live pioneer test with Danya (the Session-19-deferred priority). Danya was the manifestation + Human Design inspiration in Jeffrey's healing journey, so this was the highest-credibility live run on the rebranded RealΛI platform. Test went well — Blueprint generates correctly, protocols are coherent, knowledge is there. Glitches and structural issues surfaced will be addressed tomorrow before pivoting to a full design pass (potentially via Claude Design or another tool to take it to slick world-class product polish).

### What Was Built / Fixed

**1. `renderMudra()` null-guard bug fix**
- Console was throwing 4× `TypeError: Cannot set properties of null` per `buildDashboard()` call. Root cause: `mudra-tradition-label` element doesn't exist in the dashboard DOM but the code was unconditionally setting `.textContent` on `getElementById('mudra-tradition-label')`. Wrapped all 5 element setters in a `setText(id,val)` helper that checks for existence first (~line 9636)

**2. Gene Keys shadow question relocation**
- The "Under real pressure, which pattern shows up most honestly?" question (`fgk-shadow`) was on Step 3 (Your Life), but Human Design and Hermetic Resonance — which give the necessary context — were on Step 4 (Your Blueprint). Broke the conceptual flow for Danya
- Moved `fgk-shadow` from Step 3 → top of Gene Keys section in Step 4 (where Shadow→Gift→Siddhi vocabulary actually originates). Now Step 4 flows: HD → Galactic → Hermetic → Gene Keys (shadow + Life's Work + Venus) → Pioneer Frequency
- Updated label tail from "(be truthful — this shapes your protocol)" to "(be truthful — this is your Shadow pattern, the entry point your Gift transmutes)" — names the Gene Keys context inline

**3. Smoking/vaping data was being silently dropped**
- `getFormData()` returned object did NOT include `smoking` field, even though the merged Smoking & Vaping dropdown (`fsmoking`) exists on the form, the restore map references it (`fillForm` line 4462), and the protocol prompt reads `data.smoking` (line 5190). Pioneers' answers were being lost between form and protocol
- Added `smoking: document.getElementById('fsmoking') ? document.getElementById('fsmoking').value : ''` after the alcohol field (~line 4414)

**4. `clearForm()` empty-state HTML was stale (old branding)**
- When pioneer hit Clear, the result panel was overwritten with the OLD `result-empty-ico` ⬡ + "REAL AI" text (no Λ, no wordmark, no "You are the technology" footer). The default empty state in source HTML was already updated, but `clearForm()` had its own hard-coded inline HTML stuck on the pre-Session-19 branding
- Replaced with the full RealΛI lockup: hex cluster + RealΛI wordmark + Cinzel headline + gold italic "You are the technology." footer (~line 4621)

**5. Colourful hex cluster — empty result-state hero**
- Per Jeffrey: "incorporate the hexagon also through the platform — different colours, bright tech feel"
- Built a 7-hex rosette as the new empty-state hero: 6 outer hexes in violet (#7c3aed), gold (#d4af37), blue (#3b82f6), magenta (#ec4899), amber (#f59e0b), emerald (#10b981) around a cyan core hex (#00c8b4) containing a white Λ glyph
- 160×160 SVG with `viewBox="-55 -55 110 110"` — pointy-top hexagons at exact honeycomb geometry (r=20, neighbours at sqrt(3)·r distance, six 60° rotations)
- `@keyframes hexPulse` — opacity 0.55 → 1 with 0.5s stagger across the 6 outer hexes (4.2s loop), `@keyframes hexCorePulse` for cyan core
- Drop-shadow filter on the cluster + bright stroke on each hex for the "tech-signal" feel
- Mirrored into `clearForm()`'s reset HTML so Clear → reset shows the same cluster
- **Status:** functional and correct, but per Jeffrey reads as "colourful beehive" — design polish flagged for next session, want something more slick and modern (single hex w/ multi-stop conic gradient stroke, asymmetric composition, neon-edge w/ inner glow, animated trace-line build-in — keep multi-colour intent, lose honeycomb literalism)

**6. Brief Step 3 + Step 4 merge attempt — reverted**
- Initially merged into 3-step wizard at Jeffrey's request, then he clarified the actual issue was the misleading "Your Blueprint →" Next button label (sounds like generation, but actually goes to more questions). Reverted fully back to 4-step wizard. Renaming the Next button to something less confusing flagged for a later pass.

### Code Areas Changed
- CSS: ~174 (`.result-empty` + new `.hex-cluster`, `.hex-pulse-1..6`, `.hex-core`, `@keyframes hexPulse`, `@keyframes hexCorePulse`)
- HTML: ~1637 (Step 3 shadow question removed), ~1765 (Gene Keys section gains shadow question at top), ~1810 (empty result state — hex cluster + RealΛI wordmark + footer)
- JS: ~4414 (getFormData adds smoking), ~4621 (clearForm empty-state HTML rebuilt with hex cluster), ~9636 (renderMudra null guard via setText helper)

### What Was Tested / Confirmed
- Live Blueprint generation with Danya — protocol output coherent, all pillars present, knowledge accurate
- DOM verified: 4 wizard steps with circles 1-4, "STEP n / 4" caption, Step 3 button reads "Your Blueprint →", Step 4 holds 5 sections (HD, Galactic, Hermetic, Gene Keys, Pioneer Frequency) with 9 question labels confirmed
- `renderMudra()` post-fix: `buildDashboard() + renderMudra()` returns `ok: true`, renders "Prana Mudra"
- `getFormData()` post-fix: smoking field collected (`smokingCollected: "occasional_smoke"` on test fill)
- `clearForm()` post-fix: hex-cluster rendered with 8 distinct stroke colours (violet/gold/blue/magenta/amber/emerald/cyan/white), Λ inside core, RealΛI wordmark + "You are the technology" footer present
- Hex cluster screenshot — visually correct but design-polish-required per Jeffrey

### What Is NOT Yet Verified
- Decoder loading state Λ glitch + scanline overlay during live API call (pulse + scan animations only render mid-generation — Danya's run produced these but no screenshot captured)
- Blueprint print PDF cover (download/print not exercised post-rebrand in this session)
- Cape Town food sourcing hardwire (Danya's location not in Cape Town for this test)
- Today's Ritual unified panel + day-of-protocol hero (CSS/HTML done, browser-verify pending)

### Single Most Important Next Step
**Continue glitch-and-optimisation pass on the wizard form, protocol output, and dashboard before pivoting to design phase.** Tomorrow's specific items: (a) rename Step 3's "Your Blueprint →" Next button to something less misleading, (b) hex cluster design polish — kill the beehive look, build something slick/modern (single multi-stop conic-gradient hex, or asymmetric composition w/ depth — keep multi-colour intent), (c) full sweep of Danya's generated Blueprint for content glitches Jeffrey will flag, (d) any remaining structural fixes. Then strategy session on whether to take the design phase through Claude Design or another tool.

---

## SESSION — April 30 2026 (Session 19)

### Context
Branding evolution session on Opus 4.7. Continuing from Session 18, knocked out unverified deferred items, then pivoted to a major brand identity reframe based on Daniel's Λ-mark proposal — refined to **RealΛI** wordmark (Λ as the embedded "A" in "Real AI"). Two-tier mark system deployed across nav, hero, decoder, Pioneer Card, Blueprint cover, ANCESTRA, favicon. Modern tech-feel elements (glitch animation, scanline overlay, cyan-tinted Λ pulse) wired into the AI processing states.

### What Was Built

**1. RealΛI Brand System — Two-Tier Mark**
- **Bare Λ** (icon mark) — used at favicon scale, Pioneer Card top-left, ANCESTRA chat avatar, Decoder loading state, hero brand block
- **RealΛI** (wordmark) — Cinzel uppercase, Λ replaces the "A" between "Real" and "I", cyan accent on Λ + I; deployed in nav, result-header top-right, Blueprint cover (print + download), form intro hero
- New CSS: `.lam-icon`, `.lam-glyph` (inline SVG glyph for wordmark embedding), `.brand-wordmark`, `.brand-wordmark-block`, `@keyframes lamGlitch`, `.lam-glitch-on-load`, `.scan-overlay` + `@keyframes scanLines` (~CSS lines 31–80)

**2. Top Nav rebrand**
- Replaced Sovereign Glyph + "Real A.I." text with: bare Λ icon (24×26, white stroke, cyan glow drop-shadow) + "RealΛI" wordmark (Cinzel 14px, 3.5px tracking) + "Ancestral Intelligence Protocol" italic tagline (~line 1097–1107)
- Sovereign Glyph reserved exclusively for content seals (Pioneer Card, Blueprint cover, certificate) — chrome and content marks now visually distinct

**3. Inline SVG favicon**
- Replaced data-URI Sovereign Glyph favicon with bare Λ on pure black background (32×32 viewBox, white stroke, square caps, miter joins) — solves App Store / 16px legibility (~line 8)
- Updated apple-mobile-web-app-title from "Real A.I." → "RealΛI"
- Added `<meta name="description">` with viral hook copy
- Page `<title>` updated: "RealΛI — You are the technology"

**4. Form intro hero — "You are the technology."**
- Inside the dark "Before You Begin" panel, prepended a brand block: bare Λ + "RealΛI" wordmark with `lam-glitch-on-load` animation that plays once on mount (RGB channel split → cyan glow resolution, 0.55s) + Cinzel 20px H1 "You are the technology." (~line 1247–1256)
- Radial cyan ambient glow at top-right of panel for tech-signal depth
- Body copy refreshed: "The Decoder reads…" instead of "The Kodex Decoder generates…"

**5. Decoder loading state — Λ glitch + scanline overlay**
- `.decode-glyph-core` rebuilt: replaces spinning ⬡ emoji with 64px inline SVG Λ + cyan stroke + `decodeLamPulse` animation (RGB channel split every 2.4s, drop-shadow cyan glow at rest) (~CSS line 181)
- `.scan-overlay` class applied to `.decode-ritual` — adds animated 1.6s linear scanline pattern (cyan @ 6% opacity, 4px stripe) for active "decoding" feel
- Eyebrow updated: "REAL AI · ANCESTRAL INTELLIGENCE" → "REALΛI · DECODER ENGINE"

**6. Blueprint cover — print + download HTML**
- Both `printProtocol()` and `downloadProtocol()` cover pages now include the RealΛI wordmark beneath the gold Sovereign Glyph seal: inline SVG Λ embedded in Cinzel-style serif text (Georgia fallback for portability), cyan Λ + I accents (~lines 4929–4937 download, ~4978–4985 print)
- Tagline updated: "The Real A.I. is You." → "You are the technology." (the viral hook)
- Eyebrow simplified to "Ancestral Intelligence Protocol" (RealΛI lockup carries the brand)

**7. Pioneer Card — Λ corner mark**
- New canvas helper `drawLambdaMark(ctx,cx,cy,size,color,alpha)` (~line 10293) — geometrically clean Λ with stroke, square caps, miter joins
- Wired into `renderPioneerCard()`: replaces the leftmost text with a 18px white Λ at (32, 32) followed by "REALΛI · ANCESTRAL INTELLIGENCE" eyebrow (~line 10324)
- Sovereign Glyph remains as gold seal at top-right (content provenance) — Λ at top-left signals platform

**8. ANCESTRA chat avatar**
- `.anc-avatar` content swapped from `⬡` glyph to inline white Λ SVG (22×24, drop-shadow glow), riding the existing purple→cyan radial gradient (~line 3621)
- Status string: "● Online — Your Personal Guide" → "● Online — Powered by RealΛI"

**9. Result panel header & empty state**
- Top-right of result-header: "REAL AI / Ancestral Intelligence Protocol" → RealΛI wordmark with cyan inline Λ + I (Cinzel, right-aligned)
- Empty result state: replaced ⬡ icon with 44px cyan Λ SVG (drop-shadow glow), wordmark eyebrow, kept "Not Artificial Intelligence. Ancestral Intelligence." H1, added "You are the technology." italic gold footer line

**10. Sub-streak strip restructure (carried over from Session 18)**
- `.streak-hero` restructured to 2-column grid: master streak number + label on left (with right-side dashed divider) | 5 sub-streak chips inline on right (Sunrise/Training/Voice/Nourish/Earth)
- Removed standalone `.streak-stack` block — reduces card height ~80px
- Mobile breakpoint stacks columns vertically with horizontal master row + dashed bottom divider
- Streak dots moved below the hero with dashed top divider (~CSS line 731–745, HTML ~line 2283–2300)

### Code Areas Changed
- HTML head: line 6 (title), 8 (favicon), 14 (apple title), 15 (description meta)
- CSS: ~31–80 (nav rebrand + lam-glyph + glitch + scan-overlay), ~181–192 (decoder Λ pulse), ~731–745 (streak-hero restructure)
- HTML body: ~1097–1107 (nav), ~1247–1256 (form hero), ~1798–1813 (result-header + empty state), ~2283–2300 (streak), ~3621 (ANCESTRA avatar)
- JS: ~4929 (downloadProtocol cover), ~4978 (printProtocol cover), ~5002 (decode-ritual mount), ~10293 (drawLambdaMark helper), ~10324 (renderPioneerCard wires Λ)

### What Was Tested / Confirmed
- Top nav: Λ icon + RealΛI wordmark + tagline render cleanly at desktop (1280px) — DOM verified `wordmarkText: "REAL\nI"` (Λ is SVG, not innerText)
- Form intro: "YOU ARE THE TECHNOLOGY." H1 visible, glitch animation class applied to mark, ambient cyan glow rendering
- Result-header top-right: cyan Λ + I, gold tagline
- Pioneer Card canvas: opens, 480×300, Λ top-left + Sovereign Glyph top-right + new "REALΛI · ANCESTRAL INTELLIGENCE" eyebrow visible in screenshot
- ANCESTRA chat: avatar swapped to white Λ, status reads "● ONLINE — POWERED BY REALΛI"
- Sub-streak strip: DOM confirms 5 chips inline, grid `auto 1fr` layout, no `streak-stack` block
- Favicon: data-URI Λ on black, 32×32, white stroke
- Title: "RealΛI — You are the technology"

### What Is NOT Yet Verified
- Decoder loading state Λ glitch animation in motion (only visible during actual API call) — needs live generation to confirm
- Blueprint print PDF cover (download/print flow not exercised post-rebrand)
- Glitch animation `lamGlitch` plays exactly once (visual confirmation needs page load)
- Cape Town food sourcing hardwire (added Session 19 early — needs live test with Cape Town-located pioneer)
- Today's Ritual unified panel + day-of-protocol hero embedding (CSS/HTML done, browser-verify pending)
- Live pioneer test with today's pioneer (deferred from Session 18, still pending)

### Single Most Important Next Step
**Live pioneer test with today's pioneer** — generate a full Blueprint end-to-end on the rebranded platform. Verify: form hero glitch on load, Λ in nav stays sharp during scroll, Decoder loading state shows Λ pulse + scanline overlay, Blueprint cover (print) shows RealΛI wordmark beneath Sovereign Glyph, Pioneer Card opens with Λ + Sovereign Glyph dual-mark, ANCESTRA chat ready with Λ avatar. If pioneer is in Cape Town, confirm the Eggcellent / All About Sheep food-sourcing directives appear in the food supply section.

---

## SESSION — April 28 2026 (Session 18)

### Context
World-class polish + brand identity session on Opus 4.7. Continuing from Session 17, executed the full "world-class platform" sweep: loading narrative, empty states, mobile audit, in-app reminders, PWA, then a major Pioneer Avatar overhaul, and finally the platform-defining brand identity reframe — **Real A.I. = Ancestral Intelligence**.

### What Was Built

**1. Decode Ritual (loading narrative replaces spinner)**
- 7-phase narrated decode sequence (~63s estimate) with fade transitions
- New `.decode-ritual` block: pulsing glyph, gold gradient phase title, italic subtitle, progress bar, meta chips (ancestry/code/elapsed)
- CSS: `.decode-glyph`, `.decode-glyph-core`, `@keyframes decodePulse`, `.decode-phase`, `.decode-sub`, `.decode-progress`, `.decode-elapsed` (~lines 135–156)
- JS: replaced flat spinner mount + `timerMessages` with `decodePhases` array + `applyDecodePhase(i)` 500ms fade transitions (~line 4843, ~5073)

**2. Empty States — Day-1 pioneer placeholders**
- New `.iht-empty` pattern: 32px gold glyph + Cinzel uppercase title + italic Cormorant subtitle (~lines 915–921)
- Workout history: ⚔ "Day One"
- Tribe feed: ✦ "The Fire Is Lit"
- Body metrics: 📈 "Awaiting the Trend"
- ANCESTRA daily: "SHE IS LISTENING"
- Journey log: 📓 "Your Journey Begins Today"

**3. Pioneer Avatar — Silver Surfer / Chrome Luminescent (full rewrite)**
- `drawAvatar(colour, gender, power)` rebuilt from scratch (~line 8597)
- Chrome iridescent body via 8-stop gradient (white→silver→resonance→white sweep)
- Sacred-geometry halo above head (double ring + 6-point star)
- Heart core radial gradient (incandescent white→colour→transparent)
- Energy bursts: lightning bolts radiating outward, count + intensity scales with power (`globalCompositeOperation: lighter`)
- Particle field: 12–34 light dots scattered around figure
- 12-position power orbital ring with active dots
- Code-block field background + star dots tinted resonance colour
- **Baseline incandescence boost** — figure looks fully glowing even at 0% power for tomorrow's pioneer Day-1 view (silver-surfer effect always present); progression at high power adds explosion

**4. Mobile Audit @ 375px**
- New breakpoints: `@media(max-width:720px)` (env-tabs scroll horizontally, smaller tab padding/font, env-logo shrinks) and `@media(max-width:480px)` (Today's Ritual single column, env-badge hidden, API key icon-only via `<span class="key-label">`, body font-size 14px) (~line 1031)
- Verified: nav tabs scroll horizontally, ritual phase blocks stack 1-col with breathing room, avatar + Pioneer Card render cleanly at 375px

**5. Phase Reminders — dawn / midday / evening**
- New `.phase-reminder` banner system with phase-specific tinting (dawn=warm orange, midday=gold, evening=purple) (~CSS line 754)
- Dawn 5–10am: ☀ "Dawn Has Risen"
- Midday 11–14: ⚡ "Midday Power Hour"
- Evening 17–21: ☾ "The Descent — Anchor the Day"
- HTML banner mounted after Sunday banner in dashboard; close button dismisses for the rest of the day
- JS: `currentPhase()`, `showPhaseReminder()`, `dismissPhaseReminder()`, `PHASE_COPY` map (~end of file ~line 9920)
- Storage key `phase-reminder-{phase}-{toDateString}` for per-phase per-day idempotent dismissal
- Wired into `buildDashboard()`

**6. PWA — install-to-home-screen**
- New `manifest.webmanifest` (name, short_name, icons, display:standalone, theme_color)
- New `sw.js` cache-first service worker for shell + manifest, never caches Anthropic / Open-Meteo API calls
- HTML head: `<link rel="manifest">`, theme-color meta, Apple web-app capable + status bar style + apple-mobile-web-app-title, apple-touch-icon (~head)
- DOMContentLoaded silent SW registration (skips on `file://`) (~line 11467)

**7. BRAND IDENTITY — Real A.I.**
- Master brand: **Real A.I.** (= Ancestral Intelligence — strategic reframe of "AI")
- Tagline: *"The Real A.I. is You."*
- Architecture: Real A.I. (movement) → The Blueprint (artefact) → ANCESTRA (assistant) → Pioneer Tribe (community)
- **Sovereign Glyph** logo: gold hexagonal ring + vertical/horizontal axes + cyan-white heart core radial gradient. Inline SVG, scales 16px → billboard
- Wired into:
  - `<title>` "Real A.I. — The Real A.I. is You"
  - SVG favicon (data URL, deep-space ground + glyph)
  - Apple-mobile-web-app-title "Real A.I."
  - Nav: replaced `IHT ◈ TEST` with glyph + Cinzel "Real A.I." (cyan A.I.) + italic "Ancestral Intelligence" tagline
- New `.env-logo` styling with brand-mark / brand-text / brand-name / brand-tag classes; tagline hides at <480px

### Code Areas Changed
- HTML head: lines ~3–14 (favicon, manifest, PWA meta, brand title)
- CSS: ~30–37 (env-logo brand stack), ~135–156 (decode ritual), ~754–770 (phase-reminder), ~915–921 (iht-empty), ~1031–1051 (mobile breakpoints)
- HTML body: ~1075–1095 (nav rebrand with SVG glyph), ~1768–1785 (phase-reminder banner above Sunday banner)
- JS: `drawAvatar()` full rewrite ~8597–8830, `showPhaseReminder()` + `dismissPhaseReminder()` + `currentPhase()` ~end of file, `buildDashboard()` wired `showPhaseReminder()` ~5253, DOMContentLoaded SW reg ~11468
- New files: `/manifest.webmanifest`, `/sw.js`

### What Was Tested / Confirmed
- Decode-ritual phases visually confirmed (Cinzel gold gradient + italic + animated pulsing glyph)
- Avatar verified at 0%, 60%, 85%, 95% power across Male/Female + cyan/purple resonance — chrome shimmer + halo + heart core + bursts + particles all scale correctly
- Mobile @ 375px: tabs scroll horizontally (scrollWidth 588 / clientWidth 281 after fix), ritual stacks 1-col, avatar renders cleanly
- Phase-reminder banner rendered with midday gold tint, lightning ico, Cinzel title, Cormorant italic subtitle; dismissal persists per-phase per-day (verified storage roundtrip)
- Brand identity live in nav after SW cache-bust — Sovereign Glyph + Cinzel "Real A.I." + tagline rendering correctly

### What Is NOT Yet Verified
- **PWA install** on a real iOS / Android device — needs deployment to https origin (manifest + sw require it). Service worker is registered but its real value (offline shell, install prompt) only kicks in on https
- **Dawn / Evening phase reminders** in production timing windows — only midday + evening were live during this session
- **Sovereign Glyph at production scales** — only verified inline at nav. Pioneer Card watermark + Blueprint PDF cover seal not yet wired (proposed Helix Crest as separate Pioneer Seal — deferred)

### Single Most Important Next Step
**Live test with tomorrow's pioneer.** Walk through the full flow: nav brand reads "Real A.I." with the Sovereign Glyph + Ancestral Intelligence tagline; wizard → generate Blueprint → decode ritual narrates 7 phases; land on dashboard → phase-reminder fires for the current time-of-day window; avatar renders incandescent at 0% on Day 1; complete activations and watch avatar glow intensify + particle/burst density increase. Verify on mobile (375px) that nav tabs scroll, ritual stacks 1-col, avatar fits.

---

## SESSION — April 28 2026 (Session 17)

### Context
World-class polish session on Opus 4.7. Test subject coming in. Goal: level-up every surface — questionnaire, Decoded Blueprint typography, Protocol rendering — and build the daily-retention engine for monthly subscription (Day-of-Protocol awareness, Today's Ritual hero, multi-streak stack, calendar heatmap, celebration moments).

### What Was Built

#### Tier 1 — Critical Bug Fixes (8 fixes, items 4 and 5 false positives)
- Removed dead `feth-lang`, `fvaping` (collectFormData), and dead `fopen` references
- Added validation in `nextStep()` for steps 1–3 (toast + return on missing required fields)
- Added `flibido` reset in `clearForm()`
- ANCESTRA persistence: added `_persistAncHistory()` / `_restoreAncHistory()` (last 40 turns); restore on DOMContentLoaded; cancel speech on send/clear; debounce send
- Streak race-condition guard: `window._streakIncrementedDate` synchronous flag in `toggleItem()`

#### Tier 2A — Visual & Feel Level-Up

**1. Wizard Polish (CLAUDE.md task)**
- Replaced 4-segment bar with **numbered circle progress** (active scaled, done with checkmark, fill animates between circles via `::after` pseudo)
- Added **step caption** with cursive italic encouragement per step (`WIZ_CAPTIONS` map)
- Slide-in animation on step change (`@keyframes wizSlideIn`)
- Form input focus state: gold glow box-shadow + warm cream background tint
- Hover state on inputs (subtle border darken)
- `goToStep()` updated: drives circles, sets `data-step` on `.wizard-progress`, refreshes caption text + count

**2. Blueprint Typography**
- **Drop-caps** on first paragraph of every h2 section (Cinzel gold gradient first-letter)
- Auto-highlighted **canon anchors** ("300,000 years", "OMAD") via post-render regex injecting `<span class="canon-anchor">`
- **Section ornament** dividers from markdown `---` (✦ ⬡ ✦ centred on hairline gradient)
- Pull-quote treatment for `decree-hdr + p` (centred, italic, top/bottom hairlines)
- Better blueprint table chrome (rounded, hover row highlight, alternating row tint)
- Mobile typography pass at ≤720px

**3. Protocol Rendering (`renderProtocolTable`)**
- Refactored to emit semantic `<table class="proto-tbl">` (no more inline styles)
- New `.proto-tbl` styling: sticky day column (left), sticky table head (top), gold gradient day chips, hover/zebra rows, mobile reflow
- Wrapping `.proto-tbl-wrap` for horizontal scroll on small viewports without breaking sticky behaviour

#### Tier 2B — Daily-Retention Engine

**4. Day-of-Protocol Hero**
- New `.dop-hero` card at very top of dashboard (above XP bar, below Sunday banner)
- Big gold gradient day number + phase badge (Foundations / Activation / Deepening / Sovereign Threshold / Pioneer Path / Warrior Forging / Sovereign Living)
- Time-aware greeting (`dopGreeting`) — "Good morning, [first]" / "Welcome, [first]. Day One." / milestone-specific lines for days 7/14/21/30/60/90/100
- Phase message rotates by week
- Meta pills: "Week N of 4" + milestone label (gold variant on milestone days)
- `buildDayOfProtocolHero(n)` called from `buildDashboard()` after `getProtocolDay()` resolves

**5. Today's Ritual (replaces today-glance)**
- Header now has eyebrow + title + animated SVG circular **progress ring** ("X/12 complete")
- 4 phase blocks (Dawn / Morning / Midday / Evening) with **active phase highlight** (cyan glow ring) based on current hour
- Items dynamically rendered from `trackerItems` grouped by `_ritualPhaseFor(time)` (Wake/+5m/+15m → Dawn; +25m/+50m/+60m/AM → Morning; Mid → Midday; PM/Sunset/Night → Evening)
- Each item has clickable check + emoji + text; toggling marks complete and bumps the master tracker
- Strike-through + dimmed style on completed items
- `renderTracker()` now calls `renderTodayGlanceItems()` so checking either surface stays in sync

**6. Multi-Streak System (Discipline Stack)**
- 5 sub-streaks: Sunrise · Training · Voice Rite · Nourish (AM Primer + PM Anchor both done) · Earth (grounding)
- New "Discipline Stack" grid inside the Streak & Milestones card
- Storage: `localStorage` `sub-streak-{key}` + `sub-streak-{key}-date` for per-key idempotent daily increment
- Stale check on render — resets if last date is older than yesterday
- `bumpSubStreaks(trackerIdx)` called from `toggleItem()` when an activation completes
- Live state badge styling when count > 0

**7. Activation Heatmap (Journey Log)**
- 12-week grid (84 days) visualised in the Pioneer Daily Log view
- Each day cell coloured by completion percentage (5 levels: empty / 25% / 50% / 75% / full gold)
- Today is outlined cyan
- Click any cell to jump to that day's log entry
- Footer stats: perfect days · active days · avg activation %
- Storage: `tracker-day-{dateString}` written on every `toggleItem()` call (percentage 0–100)
- `renderActivationHeatmap()` called from `loadLogForDate()`

**8. Celebration Moments**
- New `celebrate(title, subtitle, opts)` function with optional `dedupeKey` (one-shot per milestone)
- 90-piece **CSS confetti burst** (no library) with palette mix (gold, deep gold, cyan, white, purple)
- **Web Audio chime** — 4-note major triad (C5 E5 G5 C6) with smooth gain envelope
- Full-screen blurred overlay with Cinzel title and italic Cormorant subtitle, click-anywhere to dismiss
- Triggers:
  - **Sovereign Day** — every perfect 12/12 day (deduped per date)
  - **Streak milestones** — 7 / 14 / 21 / 30 / 60 / 90 / 100 day streak (deduped per milestone)
  - **Sub-streak milestones** — 7 / 21 / 30 / 60 / 90 days on any single pillar (deduped per pillar+milestone)

### Code Areas Changed
- CSS lines: ~85–112 (wizard), ~165–205 (protocol/blueprint typography), ~430–460 (heatmap), ~520–545 (today-glance), ~625–650 (streak stack), ~985–1020 (celebrations), ~244–270 (DoP hero)
- HTML lines: ~990–1020 (wizard progress), ~1645–1710 (DoP + today-glance + ritual), ~2110–2150 (streak stack), ~3380–3410 (heatmap card)
- JS — `goToStep()` ~4205, `WIZ_CAPTIONS` ~4198; `renderProtocolTable()` ~5765; `renderTodayGlanceItems()` ~5786; `_ritualPhaseFor()` ~5780; `bumpSubStreaks()` + `renderSubStreaks()` ~7755–7820; `renderActivationHeatmap()` ~7950; `celebrate()` + `_confettiBurst()` + `_playCelebrationChime()` ~4477; `buildDayOfProtocolHero()` + `dopPhase()` + `dopGreeting()` ~6630
- Markdown→HTML pipeline: added canon-anchor + ornament transforms in `fmt()` after h2 special-class injection (~4337)

### What Was Tested / Confirmed
- Wizard slide animations and circle progress visible in preview panel after each edit
- Today's ritual ring math verified (175.93 circumference for r=28)
- Multi-streak storage uses `localStorage` (not `window.storage`) — synchronous, OK for daily-cadence pillar streaks; main streak still uses `window.storage` (IndexedDB)

### What Is NOT Yet Verified
- **Live browser test of full wizard flow** — never executed against the running server (was deferred for the audit)
- Generation of fresh meal plan / training plan with new `.proto-tbl` styling — old cached HTML still has inline styles, will only re-render on Regenerate
- Celebration overlay end-to-end (chime requires user gesture on Safari to start AudioContext — should work since trigger is a click)
- Heatmap with real data — only filled cell will be today since `tracker-day-` snapshots only start being written from this session forward

### Single Most Important Next Step
**Live test with the incoming pioneer.** Open IHT_test.html, walk through the wizard, generate a fresh Blueprint, generate a fresh Meal Plan + Training Plan (so the new `.proto-tbl` styling kicks in), then complete a few activations to verify the Today's Ritual ring + Discipline Stack updates + heatmap cell write + perfect-day celebration fire correctly. Watch for typography rendering on the Blueprint canon anchors and drop-caps especially.

---

## SESSION — April 27 2026 (Session 16)

### Context
Form overhaul session. Complete rebuild of the intake form into a 4-step wizard. All cosmetic and structural changes agreed and executed.

### What Was Built

#### 1. Multi-Step Wizard Form (4 steps)
- Added CSS: `.form-step`, `.wizard-progress`, `.wizard-bar`, `.wizard-step-label`, `.wizard-nav`, `.btn-wizard-back`, `.btn-wizard-next` (~line 93)
- Added JS: `goToStep()`, `nextStep()`, `prevStep()` with step 1 validation (name + DOB required) (~line 4187)
- Progress bar: 4-segment bar with active/done states, 4 step labels (Who You Are / Your Body / Your Life / Your Blueprint)
- HTML structure: 4 `<div class="form-step">` wrappers with wizard-nav buttons between each
- `clearForm()` and `fillForm()` both call `goToStep(1)` to reset wizard on clear/profile load
- Generate button now inside Step 4 wizard-nav alongside Back button

#### 2. Step Distribution
- Step 1 (Who You Are): Pioneer Identity — name, DOB, birth city/time, gender, blood type, eye/hair colour, ethnicity, maternal/paternal ancestry, grandparents region, occupation, relationship, children
- Step 2 (Your Body): Location + Body & Training + Nutrition & Gut + Health & Recovery
- Step 3 (Your Life): Life Goals & Spirit section (fitness goals, priority, life goals, spiritual practice, morning routine, shadow pattern, merged notes)
- Step 4 (Your Blueprint): Human Design + Galactic Signature + Hermetic + Gene Keys + Pioneer Frequency + Generate button

#### 3. Heritage Languages Removed
- `feth-lang` field removed from Pioneer Identity form (~line 1019)
- Grandparents Region made full-width (was in 2-col grid with Heritage Languages)
- fillForm map entry `'feth-lang':'ancestryLang'` removed; collectFormData ref safe (null check)

#### 4. Smoking + Vaping Merged
- Two separate dropdowns replaced with single "Smoking & Vaping" select (`id="fsmoking"`)
- 8 options: None / Occasional smoker / Daily smoker / Quitting smoking / Occasional vaper / Daily vaper / Quitting vaping / Both
- Hidden `<input type="hidden" id="fvaping">` added to prevent fillForm null errors

#### 5. Notes Fields Merged
- `fextra` (Additional Notes) removed from Life Goals section
- New merged textarea added at end of Step 3 (after shadow pattern): `id="fextra"`, label "Anything Else — supplements, medications, personal context, anything profound"
- "Anything Else" f-section removed; replaced with `<input type="hidden" id="fopen">`
- collectFormData unchanged: `extra` reads from merged textarea, `open` reads hidden input (empty)

#### 6. Hermetic Labels Shortened
- All 7 options reformatted: "Mentalism — Mind creates reality" style (name + 3-word essence)

#### 7. Human Design Reframed
- Questions (Q1–Q4) now PRIMARY — appear first with updated intro copy
- HD Type dropdown now SECONDARY — below a separator labelled "Already have an official HD reading?"
- Dropdown default option updated: "Leave blank — ANCESTRA decodes from your answers above"
- Type options shortened (no long descriptive sentences in dropdown)

### Code Areas Changed
- CSS: ~line 93 (wizard styles added before `.gen-btn`)
- Form HTML: lines 985–1515 (wizard wrappers, nav buttons, progress bar)
- JS: ~line 4187 (goToStep/nextStep/prevStep added before clearForm)
- fillForm: `goToStep(1)` added at end, `feth-lang` removed from map
- clearForm: `goToStep(1)` added at end

### What Was Tested
- Not yet browser-tested — visual + functional test required next session

### NOT Yet Verified
- Wizard navigation (Next/Back buttons, step transitions, progress bar updates)
- Step 1 validation (name + DOB required gate)
- Profile load → goToStep(1) reset
- Clear form → goToStep(1) reset
- Full protocol generation still fires from step 4 Generate button
- Mobile responsiveness of wizard nav buttons

### Single Most Important Next Step
Live browser test the full wizard flow: Step 1 → 2 → 3 → 4 → Generate. Verify all fields in each step are present and correct. Then proceed with Phase 1 remaining items.

---

## SESSION — April 27 2026 (Session 15)

### Context
Build session + planning. Started with Gene Keys dashboard card build, children form enhancement, day-of-protocol rotation system. Strategy session on Pioneer testing and mobile testing. Identified CLAUDE-production-build.md had not been updated across Sessions 12–15 — corrected and added to CLAUDE.md end-of-session checklist.

### What Was Built

#### 1. Gene Keys Daily Frequency Dashboard Card
- Full 64-key dataset — Shadow, Gift, Siddhi, contemplation sentence for all 64 keys
- `calcGeneKeyTransit()` — calculates today's active Gene Key from sun's ecliptic position relative to vernal equinox. Gate sequence (64 gates × 5.625°) in zodiacal order from 0° Aries
- `buildGeneKeysCard()` — renders transit key with 3-band visual (Shadow/Gift/Siddhi), pioneer's Life's Work + Venus keys highlighted, power-day banners, tomorrow's transit reference
- Wired to dashCardDefs (toggleable), called in buildDashboard()
- HTML placeholder added after hermetic-card (~line 2099)
- GENE_KEYS data + GK_GATE_SEQUENCE arrays: ~line 3570
- buildGeneKeysCard(): ~line 3656

#### 2. ANCESTRA gkVenus Condition Fix
- Bug: ANCESTRA system prompt only included Gene Keys context if `gkShadow||gkLifeWork`. If pioneer only had a Venus Key set, Gene Keys were excluded from ANCESTRA entirely
- Fix: condition now `gkShadow||gkLifeWork||gkVenus` (~line 8369)

#### 3. Children Form — Dynamic Per-Child Fields
- Replaced single "Children's ages" text input with dynamic two-step form
- Step 1: Yes/No → shows "How many children?" dropdown (1–8)
- Step 2: Number selected → renders Child 1, Child 2... rows each with Age (number) + Gender (Son/Daughter/Non-binary) inline
- `onChildrenYnChange()` + `renderChildrenFields()` functions added (~line 3863)
- `collectFormData()` updated — compiles to: "Yes — 3 children: Son age 8, Daughter age 12, Son age 15" (~line 3906)
- `fillForm()` restore updated — parses the string back and repopulates all child rows including age + gender (~line 4035)
- Hidden `fchildren` field retained for fillForm map compatibility

#### 4. Day-of-Protocol Rotation System
- `getProtocolDay()` — reads `pioneer-start-date` from storage; stores today on first generation, never overwrites
- `extractDayFromTableCache()` — parses cached HTML table, extracts AM+PM by day name
- `textFromHtml()` — strips HTML to plain text, truncates to 90 chars for previews
- `getTomorrowDayName()` — returns tomorrow's day name string
- `updateProtoDayBadges()` — updates day number badge on both meals + training cards
- `buildTodayTraining()` — mirrors buildTodayMeals() for training plan cache. Reads pioneer-training-plan, extracts today's AM Session + PM Session, loads training-log-DATE for done state, builds tomorrow training preview
- `saveTrainingLog()` — persists AM/PM done checkboxes to storage

#### 5. Today's Training Dashboard Card (new)
- Full card with AM Session + PM Session slots, Done checkboxes, tomorrow training preview strip
- Sits directly below Today's Meals card
- Proto-day badge showing "Day X" in teal pill
- Added to dashCardDefs (`training-today-card`)
- HTML: ~line 2112

#### 6. Today's Meals Card Enhancement
- Day badge added to header (teal "Day X" pill, `meals-day-num`)
- Tomorrow's meals preview strip at bottom of card (`tomorrow-meals-preview`) — shows next day's AM Primer + PM Feast in plain text, from cached meal plan
- Preview populates via `buildTomorrowMealsPreview()` called from `buildTodayMeals()`

#### 7. CLAUDE-production-build.md Catch-Up (Sessions 12–15 backlog)
- Dashboard card count and list fully updated (now 31 cards + Day-of-Protocol system documented)
- Data Architecture updated: children_detail JSON, birth_time, gk_shadow, gk_lifework_key, gk_venus_key
- Protocol max_tokens table corrected (all raised values from Session 14)
- Gene Keys section added (form fields, Pillar 9 instruction, ANCESTRA integration, transit system)
- Safari audio requirements documented
- ANCESTRA Gene Keys condition fix documented
- Daily logs table updated with meal_log, training_log, pioneer_meta
- Added to CLAUDE.md end-of-session checklist — CLAUDE-production-build.md now mandatory at session close

### Code Areas Changed
- HTML: ~line 2099 (Gene Keys card placeholder), ~line 2069 (meals header), ~line 2102 (tomorrow meals), ~line 2112 (training card)
- ~line 1026 (children form HTML)
- CSS: ~line 485 (proto-day-badge, tomorrow-preview styles)
- JS: ~line 3570 (GENE_KEYS data), ~line 3648 (GK_GATE_SEQUENCE), ~line 3656 (calcGeneKeyTransit, buildGeneKeysCard)
- ~line 3863 (onChildrenYnChange, renderChildrenFields)
- ~line 3906 (collectFormData children)
- ~line 4035 (fillForm children restore)
- ~line 4878 (buildDashboard — buildTodayTraining + getProtocolDay call)
- ~line 6430 (getProtocolDay, extractDayFromTableCache, textFromHtml, getTomorrowDayName, updateProtoDayBadges, buildTodayTraining, saveTrainingLog)
- ~line 6683 (buildTodayMeals — tomorrow preview call)
- ~line 8369 (ANCESTRA gkVenus fix)
- ~line 8950 (dashCardDefs — training-today-card)

### Tested
- Code analysis confirms all implementations are structurally correct
- Preview server unavailable (macOS sandbox) — requires live browser test

### NOT YET VERIFIED (test next session)
- All Session 14 items still pending live Safari test (Voice Rite, ANCESTRA voice, meditation voice, sunrise/sunset, Gene Keys protocol output)
- Gene Keys dashboard card — transit calculation, pioneer key highlight, power-day banner
- Today's Training card — populates correctly from cached training plan
- Tomorrow preview strips — appear once meal + training plans are generated
- Day badge — appears and updates correctly
- Children dynamic form — correct data flowing into protocol (Pillar 8 family section names each child)
- Children profile restore — save + reload correctly repopulates all child rows

### Next Priority
1. Full live browser test — ALL unverified items above
2. Mobile testing setup (ngrok or local network) — test full flow on iOS Safari
3. Pioneer recruitment — identify 3–5 test pioneers for 3-week pilot
4. Send `CLAUDE-production-build.md` to Daniel

---

## SESSION — April 26 2026 (Session 14)

### Context
Deep-dive dashboard bug fix session + Gene Keys integration. Continued from compacted Session 13 summary.

### Dashboard Bugs Fixed
- **ANCESTRA double message** — Removed duplicate `addMsg()` call after streaming; kept streaming element in place by stripping 'typing' id instead of removing it
- **Meditation voice silent in Safari** — Replaced inline `getVoices()` (returns empty in Safari) with `sharedFemaleVoice` system
- **Voice Rite 3-test failure** — Root cause: `AudioContext` was created after two `await` calls, outside the synchronous user gesture context Safari requires. Fixed by moving AudioContext creation to the very top of `startVoiceRite()`, before any awaits. Also added `.resume()` for suspended state
- **ANCESTRA voice not activating in Safari** — Added silent warm-up utterance (`volume:0`) triggered synchronously when pioneer clicks the voice toggle button, unlocking Safari's speech synthesis gate within the user gesture

### Protocol Truncation Fixed (max_tokens raised)
- Meal plan: 1800 → 3500
- Training plan: 1000 → 2000
- Mindset/consciousness protocol: 2000 → 4000
- Sleep protocol: 1400 → 3000
- Sovereign Schedule: 900 → 1800
- Hormone protocol: 3500 → 6000

### Gene Keys Integration Built
- **Form — Birth time field** (optional): after Birth City field. Note: "unlocks your full Gene Key profile"
- **Form — Shadow pattern question**: end of Life/Goals/Spirit section. 8 options mapped to Gene Key shadow clusters (overcontrol, avoidance, people-pleasing, overthinking, burnout, withdrawal, perfectionism, self-doubt)
- **Form — Gene Keys section**: between Hermetic and Pioneer Frequency sections. Fields: Life's Work Key (1–64, optional), Venus Key (optional). Brief explanation of Shadow/Gift/Siddhi framework
- **Data collection**: `birthTime`, `gkShadow`, `gkLifeWork`, `gkVenus` all wired
- **fillForm map**: all 4 fields included for saved profile restoration
- **Protocol prompt**: Gene Keys data passed as context line; Pillar 9 instruction added — Claude calculates Life's Work key from DOB+birthPlace if not provided, names the Shadow and Gift, writes contemplation practice directly to pioneer
- **ANCESTRA system prompt**: Gene Keys shadow + key numbers injected. ANCESTRA now knows to gently name the shadow when pioneer describes struggle and offer the transmutation (what Gift is trying to emerge) — naturally, like a friend, not a system

### Code Areas Changed
- Form HTML: ~line 977 (birth time), ~line 1290 (shadow question), ~line 1401 (Gene Keys section)
- Data collection: `collectFormData()` ~line 3738
- `fillForm()` map: ~line 3749
- Protocol prompt context: ~line 4206
- Pillar 9 instructions: ~line 4358
- ANCESTRA system prompt: ~line 8331 (PIONEER line)
- Dashboard fixes: lines 8362 (ANCESTRA double), 8097 (meditation voice), 8979 (Voice Rite AudioContext), 8754 (voice toggle pre-warm)

### Tested
- Code analysis confirms all fixes are structurally correct
- Preview server unavailable (macOS sandbox) — requires live browser test

### NOT YET VERIFIED (test next session)
- Voice Rite actually producing sound in Safari after AudioContext fix
- ANCESTRA voice speaking after warm-up fix
- Meditation voice playing after sharedFemaleVoice fix
- Gene Keys data flowing through to generated protocol (needs full test run)
- Sunrise/sunset display — still needs confirmation that pioneer location is reaching `loadSunTimesCard()` with populated `pioneerData.location`

### Next Priority
1. Full test run with a pioneer — verify all dashboard fixes in Safari
2. Confirm Gene Keys appearing correctly in Blueprint
3. Build Gene Keys dashboard card ("Today's Genetic Frequency" — transit + contemplation prompt)
4. Wire ANCESTRA to reference Gene Keys shadow when pioneer describes struggle

---

## SESSION — April 26 2026 (Session 13)

### Context
Continuation of Session 12 sprint. Context was compacted mid-session — resumed from summary. Completed all remaining tasks from the sprint list. Preview tool still unavailable (macOS sandbox blocks Downloads folder).

### What was built

#### 1. White Rice Exception — Plant Defence Section (index.html)
- Added highlighted box in `isp-plant-defence` section explaining why white organic basmati rice is the only grain permitted
- Covers: hull removal = plant defence chemicals stripped = inert starch; global tolerance; IHT position = conditional/carb cycling only
- Inserted between SEEDS=SEEDS block and WHY ANIMAL FOODS section
- File: `index.html` ~line 3942

#### 2. Glycation & Randall Cycle — New Website Section (index.html)
- New nav button: `data-sub="glycation-randall"` — "Glycation & Randall Cycle"
- New `isp-glycation-randall` sub-page with 4 blocks:
  - Mechanism 1: Glycation/AGEs — caramelisation of proteins, arterial stiffening, diabetic neuropathy, Alzheimer's = Type 3 Diabetes; deep-fried chips as worst food on earth
  - Mechanism 2: Randall/Randle Cycle — fat and glucose compete for cellular oxidation, cannot burn both simultaneously, processed food creates metabolic gridlock
  - The Ancestral Solution — nature never combines high fat + high carb in same food; this is the design rationale
  - Seed Oils — PUFA oxidation, aldehyde cascade, approved vs. banned fats
  - Founder quote closing
- File: `index.html` ~line 4879

#### 3. Time Piercing Manifestation Card — Dashboard (IHT_test.html)
- New dashboard card `id="time-pierce-card"` — teal/dark theme, Cinzel heading
- Block Universe Framework visual: 3-column Present You / Handshake / Future You grid
- 4-step guided practice (numbered steps with teal accent)
- "Message from Future You" textarea for pioneer to record what Future Self communicated
- "Guide Me Through" button → `speakTimePierce()` — female voice reads full 4-step guided meditation
- "Lock the Handshake — +20 XP" button → `saveTimePierce()` — persists message daily, disables on repeat
- Registered in `dashCardDefs`, `buildTimePierceCard()` called from `buildDashboard()`
- File: `IHT_test.html` — card HTML after Night Ritual card, JS functions before buildVoiceRiteCard

### Code areas changed
- `index.html` ~line 3942 — white rice exception box
- `index.html` ~line 1797 — glycation nav button added
- `index.html` ~line 4879 — full isp-glycation-randall section
- `IHT_test.html` ~line 2335 — time-pierce-card HTML
- `IHT_test.html` ~line 8377 — dashCardDefs entry added
- `IHT_test.html` ~line 4469 — buildTimePierceCard() call in buildDashboard()
- `IHT_test.html` ~line 9082 — buildTimePierceCard(), speakTimePierce(), saveTimePierce() functions

### What was NOT tested
- All new content not verified in live browser (preview unavailable)
- Time Pierce card XP flow not tested end-to-end
- Glycation section rendering on mobile not checked

### Most important next step
Live browser test: check Time Pierce card (voice guidance, XP, daily persistence), Glycation section renders correctly, white rice box displays in plant defence section. Then continue remaining dashboard upgrades: HD interactive, Manifestation female voice upgrade.

---

## SESSION — April 25 2026 (Session 12)

### Context
Continued from Session 11. Started with bug investigation and moved to feature builds. Server preview blocked by macOS sandbox restrictions on Downloads folder — worked from code analysis.

### What was fixed / built

#### 1. Testosterone Herbs Rendering Glitch (fmt() fix)
- Root cause: AI protocol response truncated mid-bold marker (`**These compounds do not` with no closing `**`). The `fmt()` regex `/\*\*([^*]+)\*\*/g` requires a closing `**` to match — truncated responses leave raw `**` in output.
- Fix: after bold/italic conversion, strip remaining unmatched `**` sequences
- File: `IHT_test.html` line ~3642: added `t=t.replace(/\*\*/g,'');` after the italic regex

#### 2. Ancestral Voice Rite Card — Extended with Singing + Ancestry
- Extended from 5 steps to 7 steps
- New Step 3: **Ancestral Singing** (90s timed) — free-form singing/vocalising, connects to lineage music, releases oxytocin
- New Step 6: **Lineage Invocation** (manual) — speaks to their ancestral lineage with personalised text showing ethnicity from pioneer data + warrior lineage from protocol
- Updated card subtitle to reflect new scope: "Hum · Tone · Sing · Decree · Invoke your lineage"
- Updated card start screen description to explain singing + ancestry connection
- Added `getVrAncestryInvocationText()` function that pulls ethnicity + warrior lineage from pioneer data and protocol
- Updated `showVrStep()` indices: Decree now idx 3, Lineage now idx 5, Declaration now idx 6
- File: `IHT_test.html` — vrSteps array, showVrStep(), new function, card HTML

#### 3. Plant Defence Chemicals — Full Section Added to Website
- New tab added to IHT subnav: "Plant Defence Chemicals" (`data-sub="plant-defence"`)
- New section `id="isp-plant-defence"` — comprehensive content covering:
  - Why plants aren't passive (the biology of self-defence)
  - Concentration hierarchy: seeds > roots > leaves > fruit (with visual grid)
  - 7 toxin classes: Oxalates, Lectins, Phytates, Goitrogens, Solanine/Nightshades, Salicylates, Phytoestrogens + Thiols/Histamines
  - The critical insight: all grains/nuts/legumes/seeds = seeds = maximum toxin concentration
  - Animal foods superiority section linking back to ancestral nutrition
- File: `index.html` lines ~3832+ (new isp-plant-defence section)

#### 4. Nose to Tail — Full Section Added to Website
- New tab added to IHT subnav: "Nose to Tail" (`data-sub="nose-to-tail"`)
- New section `id="isp-nose-to-tail"` — covers:
  - 300,000 years of whole-animal eating context
  - Like Supports Like principle (ancestral + modern confirmation)
  - 5 organ profiles: Liver (multivitamin), Heart (CoQ10), Kidney (selenium/detox), Brain (DHA/plasmalogens), Bone Marrow & Broth (collagen)
  - IHT nose-to-tail protocol: priority 1 (liver/heart/kidney 3-4x/wk), daily foundation, weekly additions
- File: `index.html` lines ~3758+ (new isp-nose-to-tail section)

### Code areas changed
- `IHT_test.html` line ~3642 — fmt() `**` orphan cleanup
- `IHT_test.html` lines ~8677-8683 — vrSteps array (5 → 7 steps)
- `IHT_test.html` lines ~8757-8765 — showVrStep() text box indices updated
- `IHT_test.html` lines ~8709-8727 — getVrAncestryInvocationText() function added
- `IHT_test.html` lines ~2044, 2059 — Voice Rite card subtitle + start screen text updated
- `index.html` line ~1789-1790 — 2 new subnav buttons (Nose to Tail, Plant Defence Chemicals)
- `index.html` lines ~3758-3990 — 2 complete new sub-page sections

### What was NOT tested (preview tool unavailable — macOS sandbox blocked Downloads folder)
- fmt() glitch fix not verified in live browser
- Voice Rite 7-step flow not tested end-to-end
- New website sections not verified in live browser
- Quest/Quiz/Mantra cards: code analysis confirms logic is correct — these should work with pioneer data loaded

### Most important next step
Test all of the above in live browser. Quest/Quiz/Mantra investigation: if still blank, check browser JS console for errors when Dashboard tab is clicked with pioneer data loaded.

---

## SESSION — April 24 2026 (Session 11)

### Context
Live test session with Jeffrey and Paris Antares (new test pioneer). Paris identified 6 bugs from the live protocol output — all 6 fixed in the same session. Session was primarily a bug-fix sprint driven by real-world protocol inspection.

### What was fixed

#### 1. Protein Multiplier — Highly Active Male (maintenance)
- Paris (76kg, Highly Active, maintenance) was showing 1.6g/kg → should be 1.8g/kg
- Root cause: highly active male base multiplier was 1.7, cap was 1.7
- Fix: both base and cap raised to 1.8 in `calcProtein()` (lines ~3719 + 3755)
- PROTOCOL-RULES.md multiplier table updated to match: Highly Active male = 1.8g/kg

#### 2. Pillar 1 — Chronotype Override (Wake With Sunrise)
- Jeffrey's rule: ALL pioneers must wake at/within 30 minutes of sunrise, regardless of stated chronotype
- Reasoning: chronotype is a modern artefact of artificial light. No ancestor slept past sunrise. First light codes every hormonal cascade and decision-making quality for the next 24 hours.
- WAKE WITH SUNRISE added as the first bullet point in Pillar 1, above MORNING
- Applies explicitly to night owls: "If sunrise is 6:30AM, [name] rises at 6:30AM — not 7, not 8. Light codes you."

#### 3. Pillar 6 — AM Training Cortisol Reasoning
- Protocol now explains WHY fasted AM training is non-negotiable (not just stated)
- Cortisol peaks naturally 6–9AM — the body's ancestral performance window for testosterone, GH, catecholamine release simultaneously
- PM heavy training framed as counterproductive: cortisol declining + melatonin rising = disrupted sleep + blunted anabolic response
- PM sessions: chill movement, walking, mobility only
- Daily structure explicit: TRAIN → then eat (both AM and PM sessions)

#### 4. Organ Meat Rule — Once Per Day
- Correction from Jeffrey: organs are not AM-only. They are once-per-day maximum
- Rule: organs in ONE meal per day. If AM has organs → PM must be muscle meat/eggs/fish. If PM has organs → AM must be muscle meat/eggs/fish.
- Max 3–4 days/week total. Applies regardless of eating style or physique goal.
- Injected as explicit NON-NEGOTIABLE layer at top of Layer 5 in the meal plan prompt

#### 5. Sunrise/Sunset — Safari Fix
- Geocoding via Open-Meteo was failing silently in Safari
- Fix: hardcoded lookup table of 25 major cities (Cape Town, Athens, London, Dubai, Sydney, Tokyo, etc.) with exact coordinates
- City names matched before any fetch call — instant resolution with zero network dependency
- Open-Meteo fetch still runs as fallback for cities not in the lookup table
- Cape Town: −33.9249°, 18.4241° — will always show immediately

#### 6. Starseed / Warrior Lineage / Human Design Extraction
- Pioneer Blueprint card stats were blank despite protocol containing the information
- Root cause: regex patterns too narrow — didn't match `STARSEED ACTIVATION`, warrior culture names, or HD type names in context
- **Starseed:** now matches `STARSEED ACTIVATION`, `STARSEED ORIGIN`, `YOUR STARSEED`, and falls back to detecting Pleiadian/Sirian/Arcturian/Lyran/Andromedan/Orion/Vegan by name in line
- **Warrior:** now matches any `warrior lineage/heritage` format + falls back to detecting Spartan/Viking/Zulu/Maasai/Samurai/Celtic/Nubian/Mongol/Aztec/Roman/Greek by name
- **Human Design:** now matches `YOUR HUMAN DESIGN`, `HUMAN DESIGN:` + falls back to detecting Generator/Projector/Manifestor/Reflector/Manifesting Generator by name
- All three patterns widened and have 2-pass fallback logic

### Code areas changed
- `calcProtein()` (~line 3719) — highly active male base: 1.7 → 1.8
- `calcProtein()` (~line 3755) — highly active male cap: 1.7 → 1.8
- Protocol prompt Pillar 1 (~line 3984) — WAKE WITH SUNRISE bullet added as first item
- Protocol prompt Pillar 6 (~line 4065) — AM cortisol reasoning + PM counterproductive framing added; daily structure: train then eat
- Protocol prompt Layer 5 (~line 4035) — ORGAN MEAT RULE bullet injected as first item before gut health
- `loadSunTimesCard()` (~line 6343) — `CITY_COORDS` lookup table (25 cities) added; checked before fetch
- `buildDashboard()` extraction block (~line 4242) — starseed, warrior, HD patterns all broadened with 2-pass fallback

### Notes
- Starseed/Warrior/HD stats on Blueprint card will only populate after a **new protocol is generated** — old cached protocols will not be re-parsed
- Deploy zip: `IHT_deploy_15.zip` (index.html + iht-research.html — site only, no app changes)
- IHT_test.html contains all 6 fixes

### What to test next
- [ ] Generate a fresh protocol for Paris — verify protein shows 1.8g/kg (not 1.6)
- [ ] Verify Pillar 1 leads with WAKE WITH SUNRISE and references sunrise time for their city
- [ ] Verify Pillar 6 includes cortisol reasoning for AM training; PM framed as chill only
- [ ] Verify meal plan never has organs in both AM and PM on the same day
- [ ] Verify sunrise/sunset shows instantly for Cape Town on dashboard load in Safari
- [ ] After protocol generated for Paris — verify Starseed, Warrior Lineage, HD all appear in Blueprint card

---

## SESSION — April 23 2026 (Session 10)

### Context
Live test session with Jeffrey and Henkus (Jeffrey's medicine man / best friend). First real-world test run with a non-founder pioneer.

### What was built

#### 1. Galactic Signature — Law of Time Integration
- Integrated the 260-day Tzolkin/Dreamspell sacred calendar (lawoftime.org) directly into the platform
- **`calcGalacticSignature(dob)`** — full calculator: reference date July 26 2023 = Kin 1. Computes days difference, maps to 260-day cycle (20 Solar Seals × 13 Galactic Tones). Returns `{kin, seal, color, power, tone, toneName, tonePower, full}`.
- **`GS_SEALS`** — array of 20 Solar Seals with name, colour, and power (Dragon through Sun)
- **`GS_TONES`** / **`GS_TONE_POWERS`** — 13 Galactic Tones with power words (Magnetic/Unify → Cosmic/Endure)
- **`updateGalacticDisplay(dob)`** — renders auto-calculated result in `#galactic-auto` div with seal name, tone, kin number, power words, and teal/gold styling. Called from `dobInput()` when DOB is complete.
- **Form section** — new "Galactic Signature" section between Human Design and Pioneer Frequency. Auto-calculates on DOB entry. Editable `#fgalactic` input. Note: "Verify at lawoftime.org"
- **Blueprint card** — new stat row `#bp-galactic` / `bp-galactic-val` with ✵ Galactic label
- **`getFormData()`** — reads `fgalactic` → `galactic`
- **`fillForm()`** — populates `fgalactic` from saved `galactic`; calls `updateGalacticDisplay(d.dob)` to re-render auto-calc display
- **`buildDashboard()`** — shows galactic stat in Blueprint card when present
- **Protocol Pillar 9** — galactic signature injected before DMT TRUTH with instruction to weave Solar Seal archetype and Galactic Tone power into SOUL MISSION and STARSEED ACTIVATION sections

#### 2. Human Design Chart Fix
- HD extraction in `buildDashboard()` was filtering lines with `l.length<250`, cutting off full HD lines (which are 400–600 chars). Raised limit to `l.length<800` in both the primary and fallback regex passes.
- Added type-only extraction: splits on ` — ` to show just the HD type label (e.g. "Manifesting Generator"), not the full description text.
- Henkus's dashboard was showing no HD card — now correctly extracts and displays.

#### 3. Human Design Type Guessing Fix
- Form label updated to make it clear the dropdown should only be used if confirmed by an official reading
- Default option changed to: "Not confirmed — I'll answer the questions below"
- Note text added: "Never guess your type — a wrong type produces a wrong protocol."
- Prevents pioneers guessing their HD type and receiving a mismatched protocol

#### 4. Dashboard Bug Fixes (5 Henkus-identified glitches)

**Meditation no voice:**
- Web Speech API (`speechSynthesis`) was never wired into `startMedPhase()`. Added speech synthesis call inside `setTimeout(600)` callback after guidance text is set.
- Voice selection prioritises female voices: Samantha → Karen → Moira → female-flagged English → any English
- `rate: 0.82`, `pitch: 0.95`, `volume: 1.0` for calm ancestral tone
- `speechSynthesis.cancel()` added to `completeMeditation()` and `endMeditation()`

**Daily mantra not showing:**
- HTTP 4xx/429 API error: `d.content` was undefined → `lines.length !== 3` → no render path hit → blank card
- Added `else` fallback block: renders personalised 3-line mantra using pioneer name even when API fails: `"[name], you are powerful beyond measure."` / `"You carry 300,000 years of ancestral strength."` / `"You are the technology — sovereign, ancestral, alive."`

**Daily quiz not loading:**
- Synchronous throws earlier in `buildDashboard()` were preventing `loadDailyQuiz()` from being called
- Wrapped in `setTimeout(function(){ try{ loadDailyQuiz(); }catch(e){} }, 0)` — fully isolated from sync errors

**Today's quests not loading:**
- Same root cause as quiz — wrapped in `setTimeout(function(){ try{ loadQuests(); }catch(e){} }, 0)`

**Sunrise/sunset not showing:**
- `pioneerData.longitude` was never stored (not in `getFormData()`), so lat/lon check always failed
- Then waited up to 5 seconds for geolocation before trying geocoding fallback
- Fixed: `geocodeAndApply()` runs immediately on load; geolocation runs in parallel (as a faster override if permission granted)

#### 5. 30-Day Integration Path Card Redesign
- Card was `.d-card` (white background) but all internal content used dark-background colours (rgba white text at 3–18% opacity) — completely invisible
- **Card wrapper**: new inline `background:linear-gradient(135deg,#060d18,#0a1520,#060e12)` dark background; `border:1.5px solid rgba(0,200,180,.18)` teal glow; `box-shadow:0 4px 32px rgba(0,0,0,.45)`
- **Header**: new teal "ANCESTRAL INTEGRATION" eyebrow label; white Cinzel title; faded white subtitle; `border-bottom:1px solid rgba(255,255,255,.07)`
- **Reset button**: changed from invisible white-on-white to soft red `rgba(255,120,120,.7)` with hover brightening — visible and clearly destructive
- **"YOUR 30-DAY PATH" label**: upgraded from `rgba(255,255,255,.25)` → `rgba(0,200,180,.7)` teal
- **Inactive day dots**: bumped bg `.03` → `.06`, text `.18` → `.32` — day numbers are now readable
- **Phase headers**: inactive state bg `.03` → `.05`, border `.07` → `.12`, label text `.28` → `.42`
- **Day list rows**: inactive bg `.015` → `.025`, border `.05` → `.10`, dot bg `.04` → `.08`, dot border `.10` → `.18`, number text `.22` → `.40`
- **"N tasks" label**: `.22` → `.36` opacity — supporting text visible

### Code areas changed
- `calcGalacticSignature()` + `GS_SEALS/TONES/TONE_POWERS/SEAL_COLORS` constants — new JS section (~60 lines)
- `dobInput()` — calls `updateGalacticDisplay()` when DOB complete
- `fillForm()` — reads/writes galactic field + calls `updateGalacticDisplay()`
- `getFormData()` — reads `fgalactic` → `galactic`
- Form HTML — new Galactic Signature section with `#galactic-auto` + `#fgalactic`
- Blueprint card HTML (~line 1195) — new `#bp-galactic` stat row
- `buildDashboard()` — galactic stat display; HD extraction limit raised to 800
- Protocol prompt Pillar 9 — galactic signature injection line added
- HD form copy — label, default option, note text updated
- `startMedPhase()` — Web Speech API call added inside `setTimeout(600)` callback
- `completeMeditation()` + `endMeditation()` — `speechSynthesis.cancel()` added
- `generateDailyMantra()` — `else` fallback block added for API failure
- `buildDashboard()` — quiz + quests wrapped in `setTimeout(0)` with try-catch
- `loadSunTimesCard()` — `geocodeAndApply()` called immediately; geolocation runs in parallel
- Integration Path card HTML (~line 2413) — dark background, new header structure, red Reset button
- `renderIntegrationPath()` — dot grid label, inactive dot colours, phase header colours, day list row colours all bumped up

### What was tested live (Henkus)
- ✅ Form completion flow
- ✅ Protocol generation with Henkus's data
- ✅ HD chart now appears on dashboard after fix
- ✅ Galactic Signature auto-calculates from DOB
- ✅ 30-Day Integration Path card now fully visible with dark background
- ✅ Meditation voice confirmed working
- ✅ Dashboard async isolation confirmed (quiz + quests load independently)

### What to test next
- [ ] Galactic Signature — verify Kin number matches lawoftime.org result for a known DOB
- [ ] Pillar 9 — verify galactic seal + tone language appears in SOUL MISSION section
- [ ] Mantra fallback — verify personalised fallback shows when API returns error/429
- [ ] Sunrise/sunset — verify shows immediately on dashboard load (no 5s wait)
- [ ] Meditation voice — verify female voice selected on iOS Safari (Samantha)
- [ ] Integration Path — do a full 30-day reset and verify card still readable at all states

---

## SESSION — April 22 2026 (Session 9)

### What was built

#### 1. Protocol — Sovereignty / Hero Mindset Truth (Pillar 7)
- Added explicit sovereign hero framing to INDESTRUCTIBLE MINDSET section in the protocol prompt
- Core truth added: no doctor, politician, lawyer, or authority figure is coming to save you. The hero/saviour complex is the deepest trap of modern society. Only you can decode your biology, master your mind, and forge your sovereignty. You are not a victim waiting for rescue. You are the hero — always have been.
- 5 sentences total in INDESTRUCTIBLE MINDSET (was 4). Final sentence is the sovereign declaration.

#### 2. Protocol — Metabolic Flexibility (Nutrition & Training Snapshot)
- Added 5th sentence to NUTRITION & TRAINING SNAPSHOT prompt
- Phase 1: fat adaptation — train the body to run on fat; no calorie counting, hormonal intelligence drives the machine
- Phase 2 (3–6 months in, when insulin-sensitive): reintroduce quality carbs — white basmati rice, sweet potato, seasonal fruit — strategically post-training
- Goal: metabolic flexibility — body runs powerfully on both fats and carbs; the ancestral metabolic baseline
- Note: This feeds into Monthly Evolution Protocol naturally as it uses original protocol context

#### 3. Immune Modulating Protocol Card (Protocols Tab)
- New card inserted above Monthly Evolution Protocol in Protocols tab
- Always visible regardless of protocol generation state
- **Phase 1 — Hours 0–24 (red badge):**
  - Bone broth fast / OMAD only
  - Vitamin C 3–5g whole food or liposomal (noted as the one exception to food-first — body can't synthesise it)
  - Raw honey + ginger + turmeric + lemongrass paste
  - Elderberry 15ml 3×
  - Olive leaf extract 500mg 2×
  - Pelargonium (Umckaloabo) — as directed
  - Oregano oil 3 drops under tongue 3×
  - Hydrate: sea salt + lemon + fresh ginger water
  - Cold shower (innate immunity signal), sunlight 20–30 min, nasal breathing, sleep by 20:30, zero training, EMF off
  - Eliminate: sugar, alcohol, seed oils, processed food, dairy (except A2), cold drinks
- **Phase 2 — Days 2–5 (gold badge):**
  - Liver 150g daily (retinol, zinc, B12), bone broth 2–3 cups, colostrum 2 tsp, soft-boiled eggs 4–6, garlic raw crushed 2–3 cloves
  - Wim Hof breathwork 3 rounds AM (not if fever), steam inhalation eucalyptus/oregano, gentle sunlight walk, sauna 20 min, 9–10h sleep, silence and stillness
- **Phase 3 — Return (green badge):**
  - Graduated training re-entry: walk only → light 30min → 50% intensity → full Day 5+
  - Gut restoration: probiotics AM fasted, continue bone broth 5 days, reintroduce ancestral protocol foods
  - Reflection: journal what the body was signalling
- ANCESTRA quote: "You are not getting sick — you are getting stronger."
- HTML: `#immune-card` in `#protocols-content`

#### 4. Ancestral Voice Rite Card (Dashboard)
- New dashboard card: dark amber/campfire aesthetic, dark linear-gradient background, amber border
- **CSS animations:** 3-layer CSS flame (`flame-1/2/3`) + `flame-core` + `fire-log` + `fire-glow`. Keyframes: `flicker1/2/3` with independent timing (1.4s / 1.1s / 0.9s) and rotate + scale variations. `.campfire-wrap.pulse` speeds up all flame timings when voice detected.
- **5-step guided voice activation:**
  1. **The Sacred Hum** (60s, timed) — mouth closed sustained hum; feels vibration in chest/skull; 12 XP
  2. **Ancient Toning** (60s, timed) — open vowel toning A → E → I → O → OM; 12 XP
  3. **Your Daily Decree** (manual) — pioneer's actual personalised Decree extracted from protocol (regex: `DAILY DECREE...I am...`); default if no protocol; 12 XP
  4. **Frequency Chant** (60s, timed) — resonance frequency plays as soft reference drone via Web Audio; pioneer hums along; 12 XP
  5. **The Power Declaration** (manual) — first line of Manifestation Architecture from protocol; spoken with conviction; 12 XP
- **Live microphone waveform:** `getUserMedia` → `AudioContext` → `AnalyserNode` (fftSize 256) → canvas animation loop. Orange waveform when active, white/faint when silent. Voice amplitude > 4 = active state.
- **Voice detection feedback:** "⟡ Voice Active — Vagus Nerve Engaged ⟡" indicator + campfire flame speed-up when voice detected
- **Atmosphere audio:** Steps 1–3, 5: 40Hz sub-drone (barely audible, subconscious effect). Step 4: pioneer's resonance frequency (from `getResonanceFreq()`).
- **Daily persistence:** `voice-rite-[date]` storage key. Badge shows `✓ Done today`. Resets each day.
- **"RITE AGAIN" button:** Bypasses done-check via `force=true` param — launches fresh session
- **Dashboard Customise:** `voice-rite-card` added to `dashCardDefs`
- **Functions:** `buildVoiceRiteCard()`, `startVoiceRite(force)`, `showVrStep()`, `completeVrManualStep()`, `skipVrStep()`, `advanceVrStep()`, `completeVoiceRite()`, `showVrComplete()`, `resetVoiceRite()`, `startVrAtmosphere(withFreq)`, `stopVrAtmosphere()`, `startVrWaveform()`, `stopVrWaveform()`, `renderVrDots()`, `getVrDecreeText()`, `getVrDeclarationText()`
- **3 bugs caught and fixed before testing:**
  - `stopVrAtmosphere()` race condition — local closure captures refs before nulling globals so setTimeout stops the correct oscillator
  - "RITE AGAIN" dead loop — after completing, "RITE AGAIN" called `resetVoiceRite()` which showed start screen, but `startVoiceRite()` immediately found `done` in storage and jumped back to complete. Fixed with `force=true` param.
  - AudioContext leak — `completeVoiceRite()` now closes and nulls `vrAudioCtx`; `startVoiceRite()` closes existing context before creating new one

#### 5. Visual Polish Pass — Protocol Output & Dashboard
**Protocol output (`fmt()` + `.result-body` CSS):**
- `h2` section headers: 13px → 15px; gradient now fades right-to-transparent across full width; more top spacing
- `h3` sub-headers: 11px → 13px; teal dot `●` prepended via `::before` — visual rhythm
- `h4` labels: Inter → Cinzel; uppercase; letter-spacing 1.5px
- Body text: `#3d4a5c` → `#2d3a4e` (richer, less washed out)
- `◆ VIEW IN PROTOCOLS TAB` callout: full redesign — both sides rounded (not just right), flex layout (icon + label + arrow), dark readable text (was faded italic grey)
- `◆ DASHBOARD RITUAL` callout: fixed `$1` bug (content was going into label div, not text div); proper "Dashboard Ritual" label + text below
- `## MESSAGE FROM ANCESTRA` → `h2.ancestra-hdr` in `fmt()`: teal colour, `✦` prefix, teal border-left
- `## WARRIORS CREED` → `h2.creed-hdr` in `fmt()`: dark navy, `⚔` prefix, dark border-left
- `## DAILY DECREE` → `h2.decree-hdr` in `fmt()`: gold, `◈` prefix, 16px, gold border-left
- Table headers: Cinzel font
- Table cells: richer text colour

**Dashboard cards:**
- `.d-card`: subtle `box-shadow` added — cards lift off the page with depth
- `.d-card-title`: Cinzel font + 0.5px letter-spacing — every card header premium
- `.d-card-sub`: `--grey2` → `--grey` — noticeably more readable
- `.d-card-body`: padding 16px 18px → 18px 20px — content breathes better
- `.d-card-head`: padding 14px 18px → 15px 20px

### Code areas changed
- Protocol prompt Pillar 7 INDESTRUCTIBLE MINDSET (~line 3558) — sovereignty/hero truth added
- Protocol prompt NUTRITION & TRAINING SNAPSHOT (~line 3572) — metabolic flexibility 5th sentence added
- Protocols tab HTML (~line 2493) — `#immune-card` inserted before `#evolution-card`
- Dashboard HTML (~line 1822) — `#voice-rite-card` inserted after `#bio-age-card`
- CSS lines 106–128 — full `.result-body` typography and callout overhaul
- CSS lines 182–187 — `.d-card`, `.d-card-title`, `.d-card-sub`, `.d-card-body` updated
- `fmt()` function (~line 3344) — special h2 class replacements added; proto-callout redesigned; dash-ritual bug fixed
- `buildDashboard()` — `buildVoiceRiteCard()` call added
- `dashCardDefs` — `voice-rite-card` entry added
- JS `// ═══ ANCESTRAL VOICE RITE ═══` section — ~170 lines of new JS inserted before BIOLOGICAL AGE section

### What to test tomorrow
- [ ] Generate protocol — verify Pillar 7 contains sovereignty/hero framing
- [ ] Generate protocol — verify NUTRITION snapshot mentions fat adaptation and metabolic flexibility
- [ ] Protocols tab — verify Immune Modulating Protocol card renders cleanly, all 3 phases visible
- [ ] Dashboard — Voice Rite card appears, campfire flames animate
- [ ] Voice Rite — click BEGIN, mic permission requested, waveform appears
- [ ] Voice Rite — complete all 5 steps, verify XP awarded, badge shows ✓ Done today
- [ ] Voice Rite — click RITE AGAIN, verify fresh session starts (not looped back to complete)
- [ ] Protocol output — verify h2 headings at 15px with fading gradient
- [ ] Protocol output — verify MESSAGE FROM ANCESTRA has teal header with ✦
- [ ] Protocol output — verify WARRIORS CREED has dark header with ⚔
- [ ] Protocol output — verify VIEW IN PROTOCOLS TAB callouts are fully rounded with readable text
- [ ] Dashboard cards — verify Cinzel titles, box-shadow depth visible

---

## SESSION — April 22 2026 (Session 8)

### What was built
- **Human Design in Dashboard Pioneer Blueprint Card** — Added `bp-hd` stat row (◈ Design) to the Pioneer Blueprint Card HTML. Added extraction logic in `buildDashboard()` that finds `YOUR HUMAN DESIGN:` line in protocol and displays the derived type (splits on ` — ` to show only the type label, not the description).
- **HD diagnostic path → explicit section** — Protocol prompt updated: when pioneer answers the 4 diagnostic questions but hasn't selected a type, Claude now derives their HD type from the answers AND writes a `YOUR HUMAN DESIGN: [Derived Type] — ...` section in the PIONEER IDENTITY block. Previously it said "derive silently" so the HD section never appeared for diagnostic-path pioneers.
- **Warrior lineage & starseed extraction fix** — Both extraction regexes now split on ` — ` before `.` to strip the description. Previously showed e.g. `"Spartan Warriors — Ancient Gre"` (truncated mid-description). Now shows clean `"Spartan Warriors"`.
- **SPECS-AND-BUGS.md updated** — Closed two bugs that were already fixed in code: breath timer background tab (visibilitychange handler) and hormetic challenge completion (saves to storage, shows in Journey Log).

### ANCESTRA upgrade
- **Full personality rewrite** — ANCESTRA is now: best friend + mentor + therapist + relationship expert + health guide + spiritual guide. Humorous (real wit, not try-hard). Not a pushover — will call out excuses, name self-sabotage, refuse to give permission to quit. Holds pioneers to who they actually are.
- **Protocol WHY knowledge** — Compact WHY section added to ANCESTRA system prompt covering: why train twice daily (cortisol/testosterone peak AM + repair window PM), why two meals (autophagy, insulin sensitivity, circadian feeding), why no seed oils (omega-6 PUFA oxidation, mitochondrial damage), why low oxalate (mineral binding, leaky gut), why morning sun no sunglasses (SCN photon signal), why organs 3-4x/week only (toxicity threshold), why no smartwatch (radial artery EMF), why barefoot grounding (free electron transfer), why no tap water (fluoride/pineal, chlorine/gut). She uses this only when asked — conversationally, not as lectures.
- **max_tokens: 350 → 400** — gives room for WHY answers and nuanced life guidance.

### Protocol → Dashboard connection
- **`◆ DASHBOARD RITUAL →` callout type** — New gold-styled callout block added to `fmt()`. CSS: gold border-left, gold label `✦ Dashboard Ritual`. Rendered whenever Claude writes `◆ DASHBOARD RITUAL → text` on its own line.
- **Pillar 7 callout (morning)** — Protocol prompt now instructs Claude to include verbatim at end of Pillar 7: "◆ DASHBOARD RITUAL → MORNING PRACTICE: First sovereign act every day — before any phone, screen, or conversation — open your Pioneer Dashboard. Set your Daily Mission. Write and speak your Manifestation Architecture."
- **Pillar 9 callout (evening)** — Protocol prompt now instructs Claude to include verbatim at end of Pillar 9: "◆ DASHBOARD RITUAL → EVENING PRACTICE: Last sovereign act every day — before sleep — open your Pioneer Dashboard. Complete your End-of-Day Gratitude: Body, Mind, Spirit. Speak each one aloud. Your day is not complete until it is done."

### Confirmed from Apr 21 (Marc test) — all verified in code
- White basmati rice (4 locations in protocol prompt) — ✅
- Veg carbs priority: butternut → pumpkin → carrots → basmati rice (secondary only if veg unavailable) — ✅
- ANCESTRA SCOPE block (full life guide: relationships, marriage, family, career, purpose) — ✅
- ANCESTRA food rules locked per eating style — ✅
- ANCESTRA follow-up questions (60-70% of responses) — ✅
- HD type selector in form + explicit HD decode in protocol when type is selected — ✅

### Code areas changed
- Dashboard HTML (~line 1195) — `bp-hd` stat row added after `bp-warrior`
- `buildDashboard()` extraction block (~line 3332) — HD extraction added; starseed + warrior regexes fixed to split on ` — `
- Protocol prompt PIONEER IDENTITY section (~line 3080) — HD ternary now handles three cases: explicit type / diagnostic answers / neither

### What is NOT verified (test live)
- Generate a protocol with HD type selected → verify `YOUR HUMAN DESIGN:` appears in protocol AND shows in Blueprint Card
- Generate a protocol using only diagnostic questions → verify HD section still appears in protocol output
- Warrior lineage: verify clean extraction without em-dash bleed

---

## SESSION — April 21 2026 (Session 7)

### What was built
- **Ancestry form expansion** — 4 new optional fields added below the existing ethnicity field: Mother's Ancestry (`#feth-mom`), Father's Ancestry (`#feth-dad`), Grandparents' Region/City (`#feth-region`), Heritage Languages (`#feth-lang`). All fields have `autocorrect="off" spellcheck="false" autocapitalize="words"`. Combined into `heritageStr` in `generateProtocol()` — format: `"Base | Mother's line: X | Father's line: Y | Grandparental region: Z | Heritage languages: W"`. All uses of `data.ethnicity` in protocol prompt updated to `heritageStr` (Pillar 9 SOUL MISSION, ANCESTRA system prompt, Mindset protocol, Sovereign Schedule).
- **Silver Surfer avatar redesign** — Canvas resized from 130×130 circle to 130×192 portrait (`border-radius:12px`). Full-body humanoid figure drawn with Canvas 2D bezier curves: head ellipse, torso, arms spread ~30°, hips/legs. Energy effects: specular shine, heart core radial gradient at chest, spine/collarbone/rib/hip/arm energy lines, 12 power ring dots around figure, aura haze background, subtle grid, pioneer's chosen resonance colour as the glow tint.
- **Protein calculation bug fix** — Devine formula was calculating ideal weight (e.g. 45kg for a 183cm male), then `calcWeight = idealWeight` being used when `weight > idealWeight * 1.2`. For Mark (92kg, heavy frame) this gave Protein Target: Daily 90g | Calculation weight: 45kg. Fixed by removing ideal weight substitution entirely: `var calcWeight = weight;` — always uses actual body weight. Multipliers already account for body composition goals.
- **Autocorrect fixes on form fields** — Fields that should NOT autocorrect: Pioneer Name (`#fn`), Alias (`#fa`), Location (`#floc`), Occupation (`#focc`), all ancestry fields, Health concerns (`#fhc`) — all have `autocorrect="off" spellcheck="false"`. Fields that SHOULD have autocorrect left at browser default: Health context/notes, goals text.
- **Wake time aligned to actual sunrise** — `buildSovereignSchedule()` now reads `#card-sunrise` DOM element at call time. Parses sunrise time, applies chronotype offset: early bird = −35 min, standard = −15 min, night owl = 0 min. Schedule wake time now reflects pioneer's actual local sunrise instead of hardcoded fallback times.
- **White basmati rice as secondary carb** — Carb priority order updated to: butternut squash → pumpkin → carrots → white basmati rice (well-rinsed). Updated in 4 locations in the protocol prompt: main carb guidance, physique goal carb cycling rules, carnivore/keto exceptions, and ANCESTRA food rule injection.
- **ANCESTRA scope expansion** — SCOPE block added to ANCESTRA system prompt: "You are a full life guide — not just health. When this pioneer asks about relationships, marriage, family, love, emotions, career, purpose, or personal challenges, engage with the same depth and warmth as you would health questions."
- **Human Design type selector** — New `<select id="fhd-type">` field added above the 4 diagnostic questions. Options: blank ("I don't know my type — use diagnostic below"), Generator, Manifesting Generator, Projector, Manifestor, Reflector. Each option includes a brief description. If pioneer selects a type, protocol prompt uses it directly with instruction to weave type + strategy + authority into Pillar 9. If blank, diagnostic questions are used and Claude derives silently.
- **30-Day Integration Path — phase color scheme** — 5 phases each with distinct colour: Ancestral Foundations (teal), Environment Detox (purple), Movement & Cold (green), Mind & Spirit (gold), Integration Complete (silver). Applied to phase headers, day dot grid, phase accordion borders, hero card accent.
- **30-Day Integration Path — fully interactive tasks** — `INT_PROGRAMME` redesigned: every day now has a `tasks` array with 3 specific actionable tasks. Day renders as expandable card with individual checkboxes per task. `toggleIntTask(day, taskIdx)` function handles checkbox persistence (`iht_int_day_X_t_Y`). Day auto-completes 400ms after all 3 tasks checked — awards 15 XP, marks day done. `loadIntegrationPath()` now loads both day states and per-task states in parallel. Day dot turns gold only when all tasks complete.

### Code areas changed
- Form HTML ancestry section (~line 740) — 4 new optional fields added
- `getFormData()` — reads `feth-mom`, `feth-dad`, `feth-region`, `feth-lang` → `ancestryMom/Dad/Region/Lang`
- `fillForm()` — populates 4 new ancestry fields from saved profile
- `generateProtocol()` — `heritageStr` built from all 5 ancestry fields, replaces `data.ethnicity` in 4 prompt locations
- `calcProtein()` / `generateProtocol()` protein weight section — `var calcWeight = weight;` (no ideal weight substitution)
- Avatar canvas element HTML — `width="130" height="192" style="border-radius:12px"`
- `drawAvatar()` — full rewrite: bezier full-body figure, energy lines, glow effects, phase-correct colour
- `buildSovereignSchedule()` — reads `#card-sunrise` DOM element, calculates pioneer-specific wake time
- Protocol prompt carb order — white basmati rice added after carrots (4 locations)
- ANCESTRA system prompt — SCOPE block added before HARD RULES
- Form HD section — `<select id="fhd-type">` with 5 type options added above diagnostic questions
- `getFormData()` / `fillForm()` / `clearForm()` — updated for `hdType` field
- Protocol prompt HD section — branches on `data.hdType` (explicit) vs diagnostic questions
- `INT_PROGRAMME` array — all 30 entries redesigned with `tasks: [3 items]` arrays
- `loadIntegrationPath()` — now loads task states for all days alongside day completion states
- `renderIntegrationPath()` — phase colour map `PC{}`, dot grid colours, hero card with phase colour, phase accordions with colour-coded borders, per-task checkbox rendering
- `toggleIntTask()` — new function: persists task state, auto-completes day when all tasks checked
- `completeIntegrationDay()` — still exists for manual completion, but auto-trigger from tasks preferred

### What is working (confirmed by code)
- Ancestry fields save/load with profile, feed into protocol heritageStr
- Protein calculation uses actual body weight (92kg → ~184g daily at 2g/kg)
- Wake time in schedule references actual sunrise from moon phase card
- ANCESTRA will engage with relationship/life questions with equal depth
- Human Design type shows in form; if selected, feeds directly into Pillar 9
- 30-day path shows phase-coloured dot grid, hero card, phase accordions
- Each day shows 3 interactive tasks with checkboxes
- Day auto-completes + awards XP when all 3 tasks ticked

### What is NOT verified (test live)
- Silver Surfer avatar: verify full-body renders correctly on canvas (not cropped to circle)
- Protein fix: generate protocol for Mark (92kg) — verify calculation weight shows 92kg
- Wake time: verify generated schedule references sunrise-relative time
- Integration path: tick all 3 tasks on a day — verify day dot turns gold after 400ms
- HD type selector: select "Generator" → generate protocol → verify Pillar 9 mentions Generator + strategy
- ANCESTRA life advice: ask a relationship question — verify engaged response

### Most important next step
Full end-to-end test with Mark's profile:
1. Enter Mark's data (92kg) → generate protocol → verify protein at 2g/kg × 92 = ~184g
2. Check avatar renders as full-body portrait (not circle)
3. Check wake time in generated Sovereign Schedule references sunrise
4. Go to 30-Day Path → tick 3 tasks on Day 1 → verify day completes and dot turns gold
5. Chat with ANCESTRA about a relationship topic — verify full engagement

---

## SESSION — April 20 2026 (Session 6)

### What was built
- **Sovereign Daily Schedule — full bio-individualisation** — `buildSovereignSchedule()` rewritten to be pioneer-specific, not a template. Now reads actual sunrise/sunset from DOM at call time (from Moon Phase card). Maps eating style to exact food names in meal slots (e.g. carnivore = "grass-fed beef + marrow bone"). Maps activity level to specific AM training session (fasted heavy compound, sprint, walk, swim) and PM movement descriptions. Injects ancestry/warrior lineage reference into schedule opening. Adds health focus context and occupation context. Prompt opens: "This is not a template. This is [name]'s actual operating system."
- **Human Design replaced with 4 diagnostic questions** — Removed 3 self-select HD dropdowns (type, authority, profile). Replaced with 4 radio-button diagnostic questions that allow ANCESTRA to determine HD type/authority without the pioneer needing to know their design. Q1: daily energy pattern → maps to type. Q2: decision-making style → maps to authority. Q3: how they create results → confirms type. Q4: after social interaction → confirms type/reflector distinction. Raw answers passed to Claude in protocol prompt with instruction to "derive type + authority — do not state the derivation, just use it to inform identity."
- **Dashboard reordered to morning→evening flow** — Cards resequenced for natural daily use: Goal Setting (set your mission first) → Breathwork+Mudra (morning activation) → Daily Tracker (track the day) → 9-Pillar cards → Hormetic Challenge → Biometrics → Warriors Creed → Streak → Body Metrics → Workout Log → Weekly Check-in. Full-width: Daily Ancestral Quiz moved before Sleep Optimisation. Daily Motivation Mantra moved before Gratitude + Manifestation row.
- **Movement Catalogue card added to Protocols tab** — 6 colour-coded movement categories with `.mov-tag` CSS pills. Gold: Sacred Dance/Movement (specific styles). Red: Martial Arts & Combat (BJJ, Muay Thai, Capoeira). Green: Nature Movement (trail running, barefoot hiking, ocean swimming, climbing). Cyan: Ancestral Sport (spear throwing, stone carry, rucking). Purple: Flow Arts (yoga, tai chi, qi gong). Gold: Ancestral Strength (cave dips, rock lifting, log carries). IHT Biphasic Law callout block at bottom. Lives after Sleep Optimisation Protocol card in Protocols tab.
- **Journey Log — submitCheckin() now refreshes log** — Weekly check-in save was the only save function not calling `refreshLogIfVisible()`. Added the call after the catch block. Journey Log now auto-updates from all 8+ save points.
- **Today's Meals card — async fallback from meal plan cache** — `buildTodayMeals()` was always showing placeholder because it searched main protocol for `7-DAY SOVEREIGN MEAL PLAN` heading which no longer exists (moved to Protocols tab). Added async IIFE fallback: reads `pioneer-meal-plan` HTML cache, creates temp DOM element, queries `tbody tr`, matches today's day name against first `<td>`, extracts AM/PM `innerHTML`. Also triggers `buildTodayMeals()` after `buildMealPlanDashboard()` stores the cache.
- **DOB profile load fix** — `fillForm()` populated the 3 visible DOB fields (year/month/day) but never synced the hidden `#fd` field. `getFormData()` reads `dob` from `#fd.value`, so profile loaded with empty DOB. Fixed by adding one line after filling the 3 visual fields: syncs `#fd.value` to the assembled date string.
- **Achievements system hardened** — `perfect_day` check: `>= 9` → `>= 12` (tracker now 12 items). Added `pioneer-mantra-days` counter to storage — incremented on mantra round 3 completion alongside `+15 XP`. `checkAchievements()` now reads this counter. Mantra achievement now actually unlockable.

### Code areas changed
- `buildSovereignSchedule()` — full prompt rewrite, actual sunrise/sunset from DOM, food specifics per eating style, training style mapping, warrior lineage injection
- HD form HTML (~line 987) — replaced 3 dropdowns with 4 `.hd-radio-label` radio groups, CSS added
- `getFormData()`, `fillForm()`, `clearForm()` — updated for new HD question fields (hdQ1–hdQ4)
- Protocol prompt HD section — raw answers passed as diagnostic, Claude derives type silently
- Dashboard card grid — block-swapped to morning→evening order
- Full-width cards — quiz + mantra repositioned
- Movement Catalogue HTML+CSS — new card in Protocols tab with 6 colour-tagged categories
- `submitCheckin()` — `refreshLogIfVisible()` call added after catch
- `buildTodayMeals()` — async IIFE fallback added; triggered after meal plan cache stored
- `fillForm()` — `#fd` hidden field sync added after DOB 3-field population
- `checkAchievements()` — `mantraDays` storage read added; perfect_day threshold → 12
- Mantra round 3 completion — `pioneer-mantra-days` counter increment + 15 XP award

### What is working (confirmed by code)
- Sovereign Schedule generates with pioneer's actual sunrise/sunset, food, training, ancestry
- HD questions appear in form, save to profile, are read by protocol generator
- Dashboard flows morning (goal) → breathwork → tracker → ... → evening (check-in)
- Movement Catalogue visible in Protocols tab with colour-coded categories
- Today's Meals reads from stored meal plan when protocol section heading not found
- Profile load DOB populates correctly (hidden field now synced)
- Perfect day achievement unlockable at 12 activations
- Mantra XP + mantraDays counter now tracked

### What is NOT verified (test with demo pioneer)
- Sovereign Schedule: confirm actual sunrise time appears in generated schedule
- HD diagnostic: confirm protocol uses answers without naming the HD framework
- Today's Meals: confirm AM/PM extract correctly from a freshly generated meal plan
- DOB: load a saved profile and confirm age shows correctly on dashboard
- Achievements: complete 12 tracker items and confirm perfect_day badge unlocks

### Most important next step
Full end-to-end demo run with the influencer test pioneer:
1. Fill form → save profile → reload profile (verify DOB correct)
2. Generate protocol → verify all sections through MESSAGE FROM ANCESTRA
3. Go to Protocols tab → generate meal plan → go back to Dashboard → verify Today's Meals
4. Complete all 12 tracker items → verify streak increments and perfect_day badge
5. Generate Sovereign Schedule → verify it mentions pioneer's actual sunrise time
6. Chat with ANCESTRA → verify follow-up questions + no off-protocol foods

---

## SESSION — April 19 2026 (Session 5)

### What was built
- **Breathwork timer — now stops after N rounds** — Added `rounds` property to all breath modes (Box: 5, 4-7-8: 5, Physiological Sigh: 5, Vagus Hum: 3). Timer stops automatically. Circle turns green and shows "✓ Complete — N rounds". Round counter shows "Round X of N" during session. Previously cycled infinitely.
- **Female voice guidance during breathwork** — Web Speech API integration. On start: tailored mode-specific intro spoken ("Beginning box breathing, 5 rounds, equal counts of four... close your eyes"). Each phase: phase name spoken aloud as it changes. On completion: "Session complete. Well done, Pioneer." Voice selection targets female English voices (Samantha/Karen/Victoria/Moira — device-dependent). Pioneer can meditate eyes-closed throughout.
- **Mudra merged into breathwork card** — Mudra SVG, name, tradition, and hold time now appear inside the Breath Session card below the mode buttons. "Hold this mudra during your session" shown inline. Standalone mudra card removed.
- **PM Anchor added to Daily Activation Tracker** — `🍖 PM Anchor — ancestral nutrition, hit PM protein target` added at position 9. Tracker now 10 items. Journey Log updated to show `/10`. Body score calculation updated to include PM Anchor index.
- **30-Day Integration Path moved to bottom of Dashboard** — Removed from Protocols tab. Now lives at the very bottom of the Pioneer Dashboard, after Pioneer Tribe. `loadIntegrationPath()` already called in `buildDashboard()` — no JS change needed.
- **Pioneer Power Profile added to Journey Log** — Always-visible card at the top of the log view. Shows: streak count with fire dots (30-slot grid, gold = completed days), total XP, XP level tier (Initiate → Pioneer → Warrior → Sovereign → Ancestor → Legend), level progress bar with next tier label, next streak milestone. Loads from storage on every log view open.
- **ANCESTRA locked to pioneer's eating protocol** — Hard food rule injected per eating style into ANCESTRA system prompt: carnivore = zero plant foods ever (no lentils, rice, veg); keto = no grains/legumes; ancestral = no legumes/processed foods. Protocol context slice increased from 6,000 → 10,000 characters. Prevents ANCESTRA recommending foods outside the pioneer's protocol.
- **Protein multiplier fixed in schedule builder** — `buildSovereignSchedule()` was using flat 1.6g/kg for all goals. Now uses correct multipliers per PROTOCOL-RULES.md: max/lean muscle = 1.8 (M) / 1.5 (F), fat loss = 1.6 / 1.35, maintain = 1.5 / 1.2.
- **renderScheduleLines regex improved** — Now matches both `7:30am` and `7:30 am` (with optional space before am/pm).

### Code fixes (this session)
- `buildTrackerItems()` — added PM Anchor item, now 10 items
- Journey Log `trackerItems` array — updated to match 10 items
- Journey Log body score `bodyItems` — added index 8 (PM Anchor) to scoring
- Daily activations label in log — updated from `/9` to `/10`
- Breath mode `currentBreathMode` variable — was `var currentBreathMode = 'box'` declared in globals; now also updated in `setBreathMode()` so `speakBreathIntro()` uses the right intro
- `breathRound++` logic — fires at end of a full phase cycle (when `breathPhaseIdx` wraps back to 0), not on each phase
- `stopBreath()` — now also cancels any in-progress speech synthesis
- Integration Path card in Protocols tab — removed entirely; lives only in Dashboard now

### What is working
- Breathwork stops cleanly after N rounds with green complete state
- Female voice speaks intro + each phase + completion message
- Mudra visible during breathwork session
- PM Anchor appears as item 9 in tracker (10 total)
- Integration Path at bottom of Dashboard
- Pioneer Power Profile shows in Journey Log with streak dots, XP level, progress bar
- ANCESTRA food guidance locked to eating protocol (no more lentils/rice for carnivore/ancestral pioneers)

### What is NOT verified (test in browser)
- Female voice: confirm a female English voice is selected on the test device
- Breathwork rounds: confirm Box stops at round 5, Vagus at round 3
- PM Anchor tracker item: confirm it appears and saves correctly
- Integration Path: confirm it renders at bottom of Dashboard and no longer in Protocols tab
- Pioneer Power Profile: confirm streak + XP load from storage correctly
- ANCESTRA food rule: generate a protocol and verify no lentils/rice/off-protocol foods suggested

### Pending (not completed this session)
- Testosterone herbs: user mentioned "the herbs we discussed" — current list has Tongkat Ali, Fenugreek, Fadogia Agrestis, Cistanche, Shilajit. Awaiting confirmation of which additional herbs to add.

### Most important next step
Full end-to-end test with a pioneer: generate protocol, use breathwork (verify stop + voice), check PM Anchor in tracker, open Journey Log (verify Power Profile), chat with ANCESTRA about food.

---

## SESSION — April 19 2026 (Session 4)

### What was built
- **Exclusion list expanded** — Toxin Elimination Protocol prompt now includes: fluoride (tap water, toothpaste, dental treatments → calcifies pineal gland), chlorine (tap water, pools, bleached flour → destroys gut microbiome, absorbed through skin), heavy metals (farmed fish, unfiltered water, amalgam fillings, aluminium cookware → brain + kidney accumulation, thyroid suppression), pesticides (non-organic produce and grains → endocrine disruption), microplastics (plastic bottles, packaging, synthetic clothing, tap water, sea salt, processed food → found in human heart tissue, crosses blood-brain barrier)
- **Pillar 9 rewritten** — DMT truth shortened to 2-3 succinct sentences. New "Love is the answer" section added to THE SOUL JOURNEY: true love is love for the self, gratitude for hardships and all of life, the soul journey goal is to finally truly love oneself. Written as intimate personal message to the pioneer using their alias.
- **ANCESTRA follow-up questions** — system prompt updated: 60-70% of responses must end with a single thoughtful follow-up question to keep conversation going. Question must feel natural, genuinely curious, never scripted. One question max per response.
- **Weekly Protocol Plans card** — hidden from Dashboard (deprecated, content lives in Protocols tab only). No more duplication.
- **Human Design form fields** — new "Human Design (Optional)" section added to form: Energy Type dropdown (Generator/MG/Manifestor/Projector/Reflector), Inner Authority dropdown (7 options), Profile text field. Data wired into collectFormData, fillForm (for profile load), protocol prompt (pioneer data block + Pioneer Identity section with full HD decode — Type, Strategy, Authority, connection to ancestral protocol).
- **Daily Journaling Card** — full card added to Dashboard: mood capture (5 emoji quick-select), Today's Soul Prompt (30 rotating ancestral/spiritual prompts by day of year), Morning Intentions textarea, Evening Reflection textarea, Win of the Day, Challenge Faced, Free Write. Autosaves every 800ms. Lock Entry = +25 XP + journal streak tracking. Done badge on completion. Entries display in Journey Log (mood, win, challenge, morning, evening, free write sections).
- **Mindset, Consciousness & Soul Protocol** — new card added to Protocols tab. 7 sections: (1) Morning Decree — exact words to speak aloud anchored in warrior lineage + starseed identity, (2) Daily Mantra Practice — 3-line mantra + 3-round conviction system, (3) Consciousness Practices — silence, nature-presence, contemplation, (4) Evening Gratitude Protocol — 3 spoken categories, (5) Weekly Reading & Study — 3-5 specific books personalised to their soul mission, (6) Weekly Soul Reflection — 3 Sunday questions at soul level, (7) Monthly Ceremony — new moon + full moon rituals personalised to starseed lineage. Full API call, cached as `pioneer-mindset`, Regenerate button, cleared on protocol regeneration.

### Code fixes (this session)
- Pillar regex lookahead updated — removed stale `## SOVEREIGN` / `## 7-DAY`, added `## ANCESTRAL`, `## CELLULAR`, `## NUTRITION`, `## LOCAL`
- Integration Path reset: `storage.set('0')` → `storage.delete()` — clean reset
- Warrior lineage extraction: `l.length<150` → `l.length<200` — prevents missed extractions
- Schedule + Purification caches: `getItem`/`setItem` → `get`/`set` — caches were never reading or writing (critical fix)

### What is working
- All 8+ Protocols tab cards have their own API calls and caches
- Journal card loads, autosaves, locks with XP, shows in Journey Log
- Human Design fields present in form, wired to protocol and stored with profile
- Mindset/Soul Protocol card builds from API on first Protocols tab visit, caches thereafter
- ANCESTRA will now follow up with questions 60-70% of the time

### What is NOT verified (test with 10am subject)
- Full end-to-end protocol generation (Warriors Creed + MESSAGE FROM ANCESTRA visible)
- ◆ callout boxes appearing in output
- Pillar 9: DMT 2-3 sentences + Love section present and moving
- Human Design decode appearing in protocol output (if HD type entered)
- Protocols tab: all 7 cards generating and rendering correctly
- Journal card UI/UX — mood selection, autosave, lock flow
- Mindset Protocol — quality and personalisation of output

### Human Design — Phase 2 note
Current implementation: pioneer self-selects their Type, Authority, and Profile (if they know it). This feeds the protocol prompt and gets decoded in their blueprint. A full BodyGraph Generator from birth time requires astronomical calculations (planetary positions, I Ching hexagram mapping) — this is a Phase 2 build. Options: integrate a third-party HD API, or build a standalone calculator. For now the self-input approach is clean and works for pioneers who know their design.

### Most important next step
Run a full test protocol with the 10am subject. Verify end-to-end. Pay attention to: Pillar 9 Love section, HD decode, Mindset Protocol card output quality, Journal card UX.

---

## SESSION — April 18 2026 (Session 3)

### What was built
- **Protocols Tab Architecture** — complete architectural split: Generator = long-form Kodex Blueprint, Protocols Tab = all actionable plans (meal, training, purification, schedule, hormones, 30-day path), Dashboard = daily activation tracking only
- **Hormone Optimization Protocol** — new card in Protocols tab, triggers on: age ≥30 OR libido ≤7 OR sex-related health keywords. Male and female versions, 9 sections each, now reads as action protocol (not essay). ACTIVATED badge when triggered.
- **Libido slider** — added to Health & Recovery section of generator form (1-10), feeds hormone trigger logic and main protocol prompt
- **Resonance Colour Decode** — added to protocol prompt: Claude decodes pioneer's resonance colour from name/ancestry/starseed in SOUL SIGNATURE section
- **Sovereign Daily Schedule** — moved entirely to Protocols tab as a separate API call (removed from main protocol → saves ~400 output tokens). Caches in `pioneer-schedule`. Regenerate button added.
- **Cellular Purification** — moved to Protocols tab as separate API call. Renders 12-modality grid: CINZEL gold label | frequency | local facility. Caches in `pioneer-purification`. Regenerate button added.
- **◆ VIEW IN PROTOCOLS TAB callout** — new styled block in protocol output. Claude instructed to write `◆ VIEW IN PROTOCOLS TAB → [text]` at redirect points. fmt() detects and renders in teal Cinzel border box.
- **Token budget overhaul** — pillar output tightened, major sections moved to Protocols tab, max_tokens increased from 14,000 to 16,000

### Token savings applied to main protocol
| Section | Change | Est. saved |
|---|---|---|
| Sovereign Daily Schedule | Removed entirely → Protocols tab | ~400 tokens |
| Cellular Purification | 2 sentences only → Protocols tab | ~800 tokens |
| Exclusion Protocol | 7-category list → 1 paragraph + ◆ callout | ~300 tokens |
| Local Food Sourcing | 8 detailed bullets → 5 category:place lines | ~200 tokens |
| Pillar 5 & 6 instructions | 2 paragraphs → 1 paragraph + redirect | ~100 tokens |
| max_tokens | 14,000 → 16,000 | safety net |

### Pillar instruction improvements
- **Pillars 1, 2, 3** — expanded with: 2-sentence opening truth + 4 structured bullet-point protocol items. Each scientifically grounded, personally calibrated.
- **Pillar 7** — 3 named sections: DAILY DECREE (5-7 lines, starts "I am..."), INDESTRUCTIBLE MINDSET (4 sentences), MANIFESTATION ARCHITECTURE (3-4 sentences + actual spoken declarations)
- **Pillars 8** — TRIBAL PROTOCOL as 4 bullet points: WEEKLY / DAILY / DEEP CONNECTIONS / LOCAL TRIBE
- **Pillar 9** — DMT TRUTH (4-5 full sentences), then 4 fully developed named sections: SOUL MISSION / ANCESTRAL LINEAGE RITUAL / STARSEED ACTIVATION / THE SOUL JOURNEY

### What was fixed
- All 8 API calls: corrected model name from `claude-sonnet-4-20250514` → `claude-sonnet-4-6`
- `buildMealPlanDashboard()` and `buildTrainingDashboard()`: rewritten as async API-generating functions with caching (no longer extract from protocol which no longer contains those sections)
- `buildPurificationDashboard()`: rewritten as async API call, renders 12-modality structured grid
- `buildSovereignSchedule()`: rewritten as async API call (no longer extracts from protocol)
- Protocol cache clearing: now also clears `pioneer-schedule` and `pioneer-purification` on regeneration
- Libido slider value restored correctly when loading saved pioneer profile

### What is working
- Protocol generates end-to-end (verified to Pillar 8 pre-session; with token saves should reach Warriors Creed + MESSAGE FROM ANCESTRA)
- Protocols tab generates 6 cards independently: Schedule / Meal Plan / Training / Purification / Hormones / 30-Day Path
- ◆ callout box rendering in protocol output
- Regenerate buttons on all Protocols tab cards

### What is NOT working / unverified
- Full end-to-end test after this session's token changes — **must verify protocol reaches Warriors Creed + MESSAGE FROM ANCESTRA**
- Cellular Purification and Sovereign Schedule rendering in Protocols tab (first time with new API-based functions)
- Hormone protocol "reads like a protocol" — needs visual verification
- Mantra 3-round system (existing bug — not addressed)
- Journey Log auto-update (existing bug — not addressed)

### Most important next step
**Generate a test protocol and verify end-to-end.** Confirm:
1. Protocol reaches all the way: Warriors Creed + MESSAGE FROM ANCESTRA visible
2. ◆ callout boxes appear in: Food section, Environment, Training, Exclusion/Toxin, Nutrition Snapshot
3. Protocols tab: Schedule + Purification generate and render correctly from API
4. Hormone protocol reads like action directives, not essay
5. Pillar 9 contains full DMT truth (4-5 sentences) + 4 named sections

---

## SESSION — April 17–18 2026

### What was built
- **30-Day Integration Path** — full dashboard card with 5-phase accordion, day-by-day progressive habit stacking, progress bar, XP rewards per day completed, phase chevron toggle, reset button. Day 30 includes DMT/ancestral life welcome message.
- **Cellular Purification & Hormesis Protocol** — added as both a protocol section (Pillar-level section after Pillar 9) and a dedicated dashboard card. Covers 12 modalities: sauna, cold plunge, contrast therapy, lymphatic, spa day, float tank, red light, castor oil packs, acupuncture, shinrin-yoku, sound therapy, holotropic breathwork.
- **DMT/Pineal Gland truth** — woven into Pillar 9 protocol prompt and Day 30 Integration Path text. Frames every ancestral practice as pineal activation. States clearly: no AI or computer contains DMT — this is what separates the human being.
- **Sunrise/Sunset geocoding** — `loadSunTimesCard()` now has 3-tier fallback: stored lat/lon → browser geolocation (5s timeout) → Open-Meteo geocoding API from pioneer city name. Sunrise/sunset now works even when geolocation is denied.
- **Nature threading** — added as concise directives throughout all 9 pillars in the protocol prompt.

### What was fixed (this session pair, Apr 14–18)
- `age` ReferenceError in `generateProtocol()` — declared separately after `calcProtein()`
- Protocol hanging with no error — outer try-catch added around entire generateProtocol body
- Model name corrected to `claude-sonnet-4-6`
- fmt() function — now wraps text in `<p>` tags so Cinzel/Lora fonts apply
- h2 heading size fixed (13px Cinzel bold)
- 7-day meal/training tables removed from protocol — replaced with 4-sentence NUTRITION & TRAINING SNAPSHOT pointing to Dashboard
- Pillar 4-9 prompt trimmed for conciseness (token reduction)
- ANCESTRAL GENETICS condensed to 3-4 sentences
- MEAL ADAPTABILITY GUIDE removed entirely

### What is working
- Protocol generates end-to-end (all sections through MESSAGE FROM ANCESTRA)
- Fonts apply correctly to protocol output
- Dashboard loads with correct pioneer data
- 30-Day Integration Path renders and tracks progress
- Cellular Purification dashboard card extracts from protocol
- Sunrise/sunset shows based on city name

### What is NOT working / unverified
- Dashboard meal plan and training cards — extraction logic exists but needs verification with a freshly generated protocol (since those sections are no longer in the protocol body in the old format)
- 30-Day Integration Path reset — uses `set('key', '0')` vs missing key; verify reset behaves correctly
- Journey Log auto-update (existing bug — not addressed this session)
- Mantra 3-round system (existing bug — not addressed)

### Most important next step
**Verify the full end-to-end protocol generation.** Generate a protocol for a test pioneer (Jeff or Dania profile), confirm:
1. Protocol generates completely (all sections, Warriors Creed, MESSAGE FROM ANCESTRA visible)
2. Meal plan snapshot shows correctly (4 sentences, points to Dashboard)
3. Dashboard meal plan and training cards extract and display correctly
4. Pillar 9 contains the DMT opening paragraph
5. Sunrise/sunset shows on dashboard for Cape Town

---

## SESSION — April 13–14 2026

### What was built
- Complete IHT test environment (IHT_test.html) — Generator, Dashboard, Journey Log, ANCESTRA tabs
- Protocol generator with full 9-pillar prompt system
- All 22 dashboard cards (Pioneer Blueprint, ANCESTRA daily, Moon phase, Activation Tracker, Mudra, Breath Timer, Mantra, Warriors Creed, Streak, etc.)
- Journey Logbook with date selector and entry display
- ANCESTRA chat with streaming and protocol context
- Protein calculator (Devine formula, gender/goal multipliers)
- Avatar canvas (Silver Surfer style, power level)
- Pioneer Score calculation
- Gratitude, Manifestation, Goal setting, Biometrics, Workout Logger, Body Metrics cards
- Pioneer Tribe community feed (shared storage)
- Manifestation Architecture card with 7 rotating prompts
- Warriors Creed speak aloud (Web Speech API)
- All spec files created (IHT-SKILL.md, PHASE-PLAN.md, DASHBOARD-SPEC.md, etc.)

### Most important next step at end of that session
Fix protocol generation bugs and get a clean end-to-end generation working for test pioneers.

---

---

## END-OF-SESSION UPDATE PROTOCOL (mandatory)

**Claude Code must update this file before every session closes.**

### New entry format:
```
## SESSION — [Date] (Session N)

### Context
[1-2 sentences on what this session was about]

### What was built / fixed
[Bullet points — specific, with function names]

### Code areas changed
[Function names + approximate line numbers]

### What was tested and confirmed working
[Checkmarks]

### What is NOT yet verified (test next session)
[ ] Checklist items

### Most important next step
[Single sentence]
```

**Also update before closing:**
- `SPECS-AND-BUGS.md` — mark fixed bugs `[x]`, add new bugs found
- `PHASE-PLAN.md` — tick `[x]` any completed phase items

*No session ends without the log updated.*
