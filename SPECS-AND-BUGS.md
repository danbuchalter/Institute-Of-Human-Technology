# SPECS & BUGS
## IHT Skills File — Last updated May 20 2026 (Session 35)

---

## CRITICAL — SESSION 35 (May 20 2026)

**S35 — SOVEREIGN MEAL PLAN REBUILD + BLUEPRINT ZONE RESTRUCTURE + COSMIC SIGNATURE CARD.** Three flagship builds:

1. **Eating plan world-class rebuild** — Pillar 4 prompt fully rewritten with grams default + palms in brackets, egg-yolk floor ≥4/day, per-meal protein ±10%, 7-morning architecture (2 egg-anchor · 2 omelette+meat · 1 organ morning · 1 kefir · Sun fast→OMAD), cook-time tags, Cape Town geo-sourcing, structured inline markers `[P:48g] [C:12min] [ORGAN] [CARB] [EGG_ANCHOR]` etc. NEW `.meal-plan-grid` dashboard primitive (day cards instead of markdown table) + NEW Organ Companions section (8 organs: liver · heart · kidney · sweetbreads · brain · tongue · marrow · tripe). The **`**` asterisks bug** that was leaking literal markdown into table cells is FIXED — no more `**MONDAY**` rendering as raw text.

2. **Blueprint zone restructure — "from earthly till the stars, then into the pillars"** — Jeffrey's full audit and redesign of the Blueprint flow. Restructured Pioneer Identity zone (all `**bold-line**` subheads promoted to proper `###` markdown). Added 3 NEW H2 zones: `## THE FOUR PRIMARY ASTROLOGIES OF THE WORLD` (Western · Chinese · Mayan · Vedic — Mayan was previously buried in Pillar 9, Western was completely missing) · `## PERSONALITY & DESIGN ARCHITECTURE` (Temperament + Enneagram · Human Design · Soul Signature) · `## STARSEED ORIGIN` (its own weighted cosmic-cap H2). Cross-tradition elemental convergence detection now spans all FOUR systems (Hippocratic + BaZi + Vedic + Western) instead of three. Pillar 9 cleaned of Tzolkin/Starseed duplication — Starseed Activation reframed as the daily *practice* for the origin decoded in Zone 4. NEW `WESTERN` tropical zodiac engine ([:12378](IHT_test.html:12378)) — Sun sign · element · modality · ruling planet from DOB, Meeus apparent-longitude math accurate to ±0.5° at noon UTC including sign cusps.

3. **NEW Cosmic Signature dashboard card** — 4-quadrant astrology convergence centrepiece (Western · Chinese · Mayan · Vedic). Center medallion showing convergence ratio (`2/4 WATER`, `4/4 DIVERSE`, `—/4 AWAIT`). Cross-tradition lattice lights up gold when dom ≥ 2. Convergence banner + element scorecard chips + one-line cosmic signature. **Interactive**: tap any quadrant → full decode expands below + matching-element quadrants pulse gold for 900ms (the convergence reveal). Tap same to collapse. Dark canvas matching Personality Signature, registered in dashboard customisation (`cosmic-signature-card`), wired into render lifecycle.

4. **DAILY-RETURN RETENTION LAYER** — Jeffrey's directive: *"We want everything to be interactive and have hooks that keep people coming day in and day out. For every new day they come back, everything is updated and there's new messages and meanings."* Two daily layers shipped:
   - **Cosmic Signature daily strip** — under the natal convergence banner. 4 chips showing today's transit per tradition: Western Sun · BaZi day-pillar (changes EVERY day) · Mayan Tzolkin Kin (changes EVERY day) · Vedic Vara/weekday-ruler (7-day cycle). Natal-alignment detection glows the chip gold when today aligns with the pioneer's natal signature (e.g. Western solar return season · BaZi same-element day · Mayan Galactic Return / sameSeal / sameTone · Vedic ruler matches Nakshatra-lord). Tap any chip → personalised reading expands with full 5-relationship BaZi classification (same/feeds/drains/controls/controlled), 4-alignment Mayan classification (kin/seal/tone/none), 2-alignment Western/Vedic classifications.
   - **Personality Signature daily facet** — under the convergence banner's static element teaching. 42 unique daily facets (7 weekdays × 6 elements). Each weekday surfaces a different angle on the pioneer's dominant element. Example for a Fire-dominant pioneer: Sunday="be SEEN · light the room", Monday="IGNITE one cold thing", Wednesday="TRANSFORM what isn't working", Friday="RADIATE warmth into another". Same depth, different lens, every day.

**S35 grand totals:** ~930 lines of new code in IHT_test.html · 1 new compute engine (WESTERN) · 2 new dashboard primitives (meal-plan-grid + cosmic-signature-card) · 1 new Organ Companions companion section · 4 new H2 zones added/restructured in the Blueprint prompt (Pioneer Identity restructured, Four Astrologies NEW, Personality & Design NEW, Starseed Origin NEW) · 2 daily-return retention layers (cs-today-strip + ps-conv-daily with 42-facet rotation) · 1 critical bug fixed (markdown `**` leak in table cells) · 1 renderer regex updated (National Flame) · zero console errors throughout · verified across 12 birth-date scenarios + 4 convergence scenarios + daily-strip alignment detection + 7-day rotation matrix.

### HIGH PRIORITY — S36 priorities

- [ ] **Live API smoke test on TWO axes** — (a) generate Jeffrey's full Blueprint and verify the new 6-zone narrative arc renders cleanly: Pioneer Identity → Four Astrologies (with all 4 sub-blocks · Mayan no longer buried · Numerology visible as `###` subhead) → Personality & Design Architecture → Starseed Origin → 9 Pillars → Closing. Confirm zero duplication (no Tzolkin in Pillar 9, no Starseed decode in Pillar 9). (b) generate the 7-day meal plan and verify all `[P:XXg] [C:XXmin] [ORGAN] [CARB] [EGG_ANCHOR]` inline markers come through cleanly and render as proper chips/badges in the new grid — no `**` asterisks leaking.
- [ ] **Blueprint nav rail label truncation** — auto-builds from H2 elements; truncates at 28 chars + "…". "THE FOUR PRIMARY ASTROLOGIES OF THE WORLD" (41 chars) renders as "THE FOUR PRIMARY ASTROLOGIES O…". May need custom short-label map for nav (e.g. "FOUR ASTROLOGIES" / "PERSONALITY & DESIGN" / "STARSEED ORIGIN"). Cosmetic.
- [ ] **API generation failure (carried from S34)** — Jeffrey's mid-S34 test failed to generate full protocol with ZERO console errors. Have him open DevTools Console + Network BEFORE hitting Generate.
- [ ] **Real-device mobile sweep on iPhone** — Cosmic Signature card 1-column stack under 600px (medallion becomes inline) · meal-plan-grid 1-column under 720px · Organ Companions auto-fill responsiveness · all new Blueprint H2 zones.
- [ ] **Audit all other dashboard cards for daily-return hooks** — S35 added daily layer to Cosmic Signature + Personality Signature. Strategic frame from Jeffrey: *"everything should update daily so there are new messages every day they come back."* Strong candidates to audit next: ANCESTRA quick-picks (currently static — rotate per weekday), Pillar Quiz (rotate question pool), Ancestral Question card (already rotates · verify daily), Cold Plunge ritual (add today's elemental cue), Sun Window (add today's solar return / sun-sign transit context), Today's Vow (verify daily rotation), Path of Ascension (no daily layer needed — tier-based is the right pattern).
- [ ] **Cosmic Signature daily expansion** (next iteration) — current daily strip shows today only. Future: add 7-day forecast strip (peek ahead at upcoming alignments — e.g. "Saturday: Sun enters Gemini · Sirius rises in your sky"). Drives 7-day engagement loop.
- [ ] **Cosmic Weather Today standalone card (Option 3 deferred)** — separate full card unifying ALL daily transits with deeper interpretation than the strip. After pruning existing Chinese Astrology + Cosmic Activation daily cards to avoid duplication.
- [ ] **The 10 S32 prompt-side smoke tests STILL UNVERIFIED (carried)** — Wisdom Convergence opening, Numerology paragraph, Vedic Jyotish paragraph, Personality Architecture with triple elemental convergence (now QUADRUPLE convergence detection available), Eastern Destiny new framing, Ancestral Law cards, canon-anchor first-only, streaming bounce check.
- [ ] **Counter line wording — final lock-in (carried from S34)** — current is "Modern technology was built. The original was born."
- [ ] **Pioneer Card canvas download verification (carried)** — trigger downloadPioneerCard() and inspect PNG.
- [ ] **Completion Certificate canvas threading (carried)** — not threaded yet.
- [ ] **Top nav env-logo REΛL TECH stamp (carried)** — still unchanged.
- [ ] **Audit other dashboard cards for clarity-of-purpose intros (carried)** — Cold Plunge, Sun Window, Pillar Quiz, Cosmic Activation, Time Pierce, Path of Ascension.

### S36 — DEFERRED FROM S35

- [ ] **Custom short-label map for Blueprint nav rail** — "THE FOUR PRIMARY ASTROLOGIES OF THE WORLD" → "FOUR ASTROLOGIES"; "PERSONALITY & DESIGN ARCHITECTURE" → "PERSONALITY & DESIGN"; etc. Inside `buildBlueprintNav()` at [IHT_test.html:10037](IHT_test.html:10037).
- [ ] **Cosmic Signature streak/ritual hook** — if pioneers tap and explore all 4 quadrants → record as a daily exploration ritual (parallel to Personality Signature's speak-the-teaching ritual).
- [ ] **Shopping-list auto-builder** (Phase 2 from S35 meal plan) — once portions are in grams, auto-generate the weekly shopping list. Massive retention/wow lever.
- [ ] **Carry-over from S34**: Streak chip render at streak ≥ 1 for Personality Signature · TTS voice check across macOS Safari, Chrome, iOS Safari · move Personality Architecture form section from step 3 → step 4 · Tier 8+9 SVG visuals in Journey Logbook · Validation hint wiring · ANCESTRA streaming dropcap · Inscribed Transmissions search/filter · Pillar h2 id slugify cleanup.

---

## CRITICAL — SESSION 34 (May 19 2026)

**S34 — REΛL TECH BRAND THREADING + BLUEPRINT FRONTISPIECE + ANCESTRA SYSTEM-PROMPT UPGRADES.** Five surfaces threaded with the new REΛL TECH wordmark as a supplemental brand layer to RealΛI (never a replacement, per Jeffrey's mid-session pivot): Blueprint frontispiece (the new "YOU ARE THE TECHNOLOGY" centrepiece), Threshold doorway (stacked corner), ANCESTRA header (top-right corner), Pioneer Card dashboard (brand stamp above IHT code), canvas Pioneer Card (bottom footer ghost). Reusable `.realtech-mark` CSS component built once and reused everywhere (Cinzel gold REΛL + JetBrains Mono TECH + blinking gold underscore cursor). Late-session ANCESTRA system-prompt upgrades triggered by Jeffrey's review of a real DRANGED business-crisis conversation: metaphor-density cap (4-6 → 2-3 references per response), pillar-grounded somatic prescription weaving (10 min barefoot before hard convo, sun before decision, water + breath before reply, etc.), and dual-truth empathy for the other party in any conflict.

**S34 grand totals:** ~280 lines of new code in IHT_test.html · 1 reusable brand-system primitive · 5 surface placements · 3 system-prompt structural upgrades · 1 in-flight bug caught + fixed (BP_FRONTISPIECE prepend needed `\n\n` for first h2 regex to match) · zero console errors · zero RealΛI references removed (all preserved per supplemental directive).

### HIGH PRIORITY — S35 priorities

- [ ] **API generation failure** — Jeffrey's mid-S34 test failed to generate a full protocol with ZERO console errors logged. Next session: have him open DevTools Console + Network tabs BEFORE hitting Generate, then retry. Likely candidates: API key missing in session, rate limit, streaming chunk parse error, or anthropic-version mismatch.
- [ ] **Live API smoke test on TWO axes (carried)** — (a) generate Jeffrey's full Blueprint and verify the frontispiece sits cleanly above the new BLUEPRINT KODEX framing paragraph; verify the new framing now reads "This is not merely a health protocol. It is not a treatment. It is not a cure. It is a remembrance. This is your BLUEPRINT…"; (b) replay an ANCESTRA emotional/strategic prompt and verify metaphor count drops to 2-3, somatic pillar prescription appears where the moment calls, dual-truth empathy line surfaces, and responses split into 2-3 paragraphs (no walls of text).
- [ ] **The 10 S32 prompt-side smoke tests STILL UNVERIFIED** — Wisdom Convergence opening, Numerology, Vedic Jyotish, Personality Architecture with triple elemental convergence, Eastern Destiny new framing, Ancestral Law cards, canon-anchor first-only, streaming bounce check.
- [ ] **Real-device mobile sweep on iPhone** — frontispiece (turquoise neon punch + REΛL TECH inline + counter line) + threshold-realai stacked LEFT corner + ANCESTRA top-right corner ghost + form panel REΛL TECH sub under IHT eyebrow — all under 400px.
- [ ] **Pioneer Card canvas download verification** — trigger downloadPioneerCard() with real pioneerData and inspect the PNG: original REALΛI · ANCESTRAL INTELLIGENCE top-left + new REΛL TECH bottom-left footer stamp both render correctly.
- [ ] **Completion Certificate canvas threading** — cert is the 30-day completion artifact, not threaded this session.
- [ ] **Top nav env-logo "REALΛI" wordmark** — still unchanged. Future call: add a tiny REΛL TECH_ stamp adjacent or in brand-tag line for full chrome consistency.
- [ ] **Audit other dashboard cards for clarity-of-purpose intros** (carried from S33) — Strong candidates: Cold Plunge, Sun Window, Pillar Quiz, Cosmic Activation, Time Pierce, Path of Ascension.
- [ ] **Counter line wording — final lock-in** — current is "Modern technology was built. The original was born." Jeffrey noted he wasn't 100% sure of this wording yet. Open for refinement next session.

### S35 — DEFERRED FROM S34

- [ ] **Streak chip render at streak ≥ 1** for the Personality Signature ritual (only verified at streak=0).
- [ ] **TTS voice variation** check across macOS Safari, Chrome, iOS Safari for the Personality Signature elemental teaching.
- [ ] **Optional**: move Personality Architecture form section from step 3 → step 4 to group all archetypal/design fields together. (Carried from S32/S33.)
- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior figure. (Carried from S30/S31/S32/S33.)
- [ ] **Validation hint wiring** — `.f-invalid-hint` CSS class added in S31; needs JS wiring. (Carried from S32/S33.)
- [ ] **ANCESTRA streaming dropcap** — `textContent` rewrites make the dropcap jump. (Carried from S31/S32/S33.)
- [ ] **Inscribed Transmissions search/filter** — once a pioneer has 20+ saved, search by keyword or filter by mood. (Carried from S31/S32/S33.)
- [ ] **Pillar h2 id slugify cleanup** — pillar h2 ids include Roman + tagline text producing ugly anchors. Cosmetic only.

---

## CRITICAL — SESSION 33 (May 18 2026)

**S33 — THE MEGA-SHIP SESSION.** Four major builds + one strategic deliverable:
1. **Personality Signature dashboard card** (the four-lens convergence centrepiece — Hippocratic + BaZi + Vedic + Enneagram with elemental convergence detection)
2. **Visual polish pass** — Path of Ascension root-cause CSS bug fix + 9-tier colour journey · Protein Intuition "Why This Card" intro + head visibility fix · Body Awareness Scan full redesign as coherence instrument with Crystal centerpiece
3. **Blueprint nav rail overlap fix** + **Pillar chapter upgrade** — Roman numeral hero + per-pillar tagline + hairline ornament for every pillar header
4. **REΛL TECH brand exploration deliverable** — standalone 38KB preview file with hero manifesto, six wordmark candidates, the REΛL Trinity (ΛI · TECH · DNΛ), three palettes, sub-brand applications, three manifesto lengths, six taglines. Jeffrey's directive: incorporate subtly throughout the platform in S34.

**S33 grand totals:** ~700 lines of new code in IHT_test.html · 38KB new brand-exploration HTML · 1 brand new dashboard card · 3 dashboard cards substantially upgraded · 1 root-cause CSS specificity bug fixed + memory saved · Blueprint nav + pillar headers upgraded · zero console errors throughout.

### S33 extension — visual polish pass (Path of Ascension · Protein Intuition · Body Awareness Scan)

- **Path of Ascension** ([IHT_test.html:406+](IHT_test.html:406)) — root-cause CSS specificity bug fixed (single-class `.ascension-card` was beaten by generic `.d-card{background:white}` defined later). Bumped to `.d-card.ascension-card`, added per-tier colour theming (Sapling sage → Pioneer gold → Forest green → River teal → Jungle emerald → Mountain violet → Cosmos violet → Primordial amber → Eternal cyan-violet shimmer), eco-chip per tier, locked tiers fully visible with lock target `⌖` icon. All 9 tiers now read as aspirational, colourful, distinct.
- **Protein Intuition** ([IHT_test.html:1639+](IHT_test.html:1639) + [IHT_test.html:5532+](IHT_test.html:5532)) — same CSS bug pattern on `.d-card-head` fixed with `background:transparent`. Sharper title ("⊕ Protein Intuition · Your Daily Protein Anchor") + new `.pi-intro` block explaining the card philosophy: *"Our ancestors did not count calories — and neither should you."* + body paragraph on aware-not-draconian protein tracking + closing line *"Aware, not draconian. Rhythm, not arithmetic."*
- **Body Awareness Scan** ([IHT_test.html:2477+](IHT_test.html:2477) + [IHT_test.html:5192+](IHT_test.html:5192) + [IHT_test.html:11427+](IHT_test.html:11427)) — full redesign from dot-tap to coherence instrument. NEW Coherence Crystal centerpiece (3 halos + glowing core, 5 visual states by total/20). 4 element-themed glowing meter bars (gold/violet/rose/emerald) with Roman numeral ticks that light up. Per-channel feel labels (Whisper · Ember · Steady · Surge · Sovereign). Sovereign aurora ring on the whole card when all 4 channels = 5. End-to-end verified: idle/partial/peak all render correctly.

### S33 extension 2 — Blueprint nav rail fix · Pillar chapter upgrade · REΛL TECH brand exploration

- **Blueprint nav rail** ([IHT_test.html:549](IHT_test.html:549) + [IHT_test.html:1864](IHT_test.html:1864)) — root cause: `.bp-section-nav` was `position:absolute` but `.result-panel` was `position:static`, so the nav anchored to `<body>` and ignored the right column. Fixed by adding `position:relative` to `.result-panel`, then pushing `top:80px → 380px` to clear the entire `.pillars-cover` header block. Minimized per Jeffrey's directive (width 180 → 158, padding 14/12 → 11/9, right 18 → 14). Verified: cover bottom at viewport y=435, nav top at y=436 — no overlap.
- **Blueprint pillar headers** ([IHT_test.html:904+](IHT_test.html:904) + [IHT_test.html:9874+](IHT_test.html:9874)) — every pillar now reads as a chapter. New layers: giant Roman numeral hero (I → IX in Playfair Display italic 64px gold-gradient — distinct font from Cinzel) · bigger title (13 → 16px, deeper colour, embossed white shadow on parchment) · per-pillar essence tagline auto-injected from `PILLAR_TAGLINES` map (e.g. *"The sun is your first medicine."* under Pillar I) · `◆ ⬡ ◆` hairline ornament rule below each pillar header as a chapter break. Mobile responsive scaling included.
- **REΛL TECH brand exploration** ([realtech-brand-preview.html](realtech-brand-preview.html)) — 38KB self-contained brand preview at http://localhost:8080/realtech-brand-preview.html. Contains: hero diamond manifesto, THE REΛL TRINITY (ΛI · TECH · DNΛ siblings with shared lambda-for-A stamp + distinct typography per sibling), six wordmark candidates for REΛL TECH (Industrial Stencil · Chiseled Monument · Engine Plate · Diamond Linework · Carved Earth · Brutalist Block), three palettes (Celestial / Earth / Blood), sub-brand application examples (REΛL · ENGINE / DECODER / ANCESTRA / PROTEIN / SIGNATURE / TRIBE), manifesto in 3 lengths (8 / 50 / 150 words), 6 taglines, strategic reasoning section. Jeffrey's directive at end of S33: incorporate subtly throughout the platform in S34 — no production rollout tonight, just the deliverable for review.

### HIGH PRIORITY — S34 priorities

- [ ] **Subtly incorporate REΛL TECH throughout the platform** (Jeffrey's explicit S34 directive: *"minimally incorporate the real tech throughout just in a subtle way for now"*). Likely places: nav strap-line, Pioneer Card attribution, AIP header, ANCESTRA voice signature, footer credit, Blueprint cover. NEEDS wordmark + tagline lock-in from Jeffrey before rollout — he should open [realtech-brand-preview.html](realtech-brand-preview.html) and pick.
- [ ] **Live API smoke test of Jeffrey's full Blueprint** — the dashboard surface is now in strong visual shape across all S33 new + upgraded cards. The 10 S32 prompt-side smoke tests remain unverified in actual generated text (Wisdom Convergence opening, Numerology, Vedic Jyotish, Personality Architecture with triple elemental convergence, Eastern Destiny new framing, Ancestral Law cards, canon-anchor first-only).
- [ ] **Real-device mobile sweep on iPhone** — confirm Personality Signature 2×2 pillar grid + new Path of Ascension per-tier theming + BAS glowing meters + Coherence Crystal + new pillar chapter headers all read correctly under 400px viewport.
- [ ] **Streak chip render at streak ≥ 1** for the Personality Signature ritual (only verified at streak=0 in S33).
- [ ] **TTS voice variation** check across macOS Safari, Chrome, iOS Safari for the Personality Signature elemental teaching.
- [ ] **Audit other dashboard cards for clarity-of-purpose intros** — Protein Intuition got the "Why This Card" treatment. Strong candidates for similar intros: Cold Plunge, Sun Window, Pillar Quiz, Cosmic Activation, Time Pierce, Path of Ascension. Each could benefit from a one-line philosophy anchor near the top.

### S34 — DEFERRED FROM S33

- [ ] **Optional**: move Personality Architecture form section from step 3 → step 4 to group all archetypal/design fields together (HD, Galactic, Gene Keys, Temperament, Enneagram). Reduces step 3 cognitive load. (Carried from S32.)
- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior figure (still empty above tier 7 — carried from S30/S31/S32).
- [ ] **Validation hint wiring** — `.f-invalid-hint` CSS class added in S31; needs JS wiring to show helpful messages under invalid form fields. (Carried from S32.)
- [ ] **ANCESTRA streaming dropcap** — first-letter pseudo applies but with `textContent` rewrites the dropcap jumps as new chars arrive. (Carried from S31/S32.)
- [ ] **Inscribed Transmissions search/filter** — once a pioneer has 20+ saved, search by keyword or filter by mood. (Carried from S31/S32.)
- [ ] **Pillar h2 id slugify cleanup** — pillar h2 ids now include Roman + tagline text, producing ugly auto-generated anchors. Cosmetic only — nav labels are clean. Can refactor `slugify` to skip those spans.

---

## CRITICAL — SESSION 32 (May 17–18 2026)

**S32 WORLD-CLASS AUDIT + WISDOM TRADITIONS CONVERGENCE SHIPPED.** Live-tab testing surfaced 3 real bugs (invisible lambda, leaking nav rail, mashed pillar labels) + 1 root-cause service-worker caching loop — all fixed. Threshold whisper carousel + empty-state triptych transformed from static decoration to interactive form-driven instruments. Full Blueprint renderer audit pass refined 13 element treatments (canon-anchor first-only, ancestral law cards, cinematic pull quote, h3/h4 elevation, modernized tables, dot bullets, integration vow glyph, executive stanza blush, decree centerpiece, creed paragraph, one-liner halos, akashic prayer, regex bug fix). Three new astrology/personality systems added — **Vedic Jyotish engine + Blueprint section**, **Numerology engine + Blueprint section**, **Personality Architecture form section (Hippocratic Temperament + Enneagram with read-and-resonate UX)** with **TRIPLE ELEMENTAL CONVERGENCE detection** when Temperament + BaZi day-master + Vedic Rashi name the same element. Chinese Astrology dashboard card gained Current Year banner ("🐎 YEAR OF THE YANG FIRE HORSE · 2026"). Wisdom Traditions Convergence opening paragraph names all 12 lenses being turned on the pioneer.

**S32 grand totals:** ~2,400 lines of new code, 2 new engines (JYOTISH + NUMERO), 4 new Blueprint sections, 2 new form sections (Temperament + Enneagram read-and-resonate), 1 dashboard upgrade (Animal Resonance → Chinese Astrology · BaZi with Current Year banner), 3 live bugs + 1 SW caching root-cause fixed, 13 renderer treatments refined. Zero console errors.

### HIGH PRIORITY — smoke test S32 deliverables with a live API run

- [ ] **Wisdom Traditions Convergence opening live** — generate Jeffrey's full protocol → verify the opening paragraph names all 12 traditions verbatim (Greek myth, Spartan, Lithuanian Romuva, Western astrology, Vedic Jyotish, Mayan Tzolkin, Chinese BaZi, Numerology, Hippocratic Temperament, Enneagram, HD, Gene Keys, Galactic Dreamspell) and reads as one mythic anchor stanza.
- [ ] **Numerology section live** — verify a compact 3-4 sentence paragraph renders with Jeffrey's Life Path 5 · Destiny 7 · Soul Urge 7 interpreted with mythic specificity (Freedom-fighter · mystic-investigator doubled).
- [ ] **Vedic Jyotish section live** — verify compact 4-5 sentence paragraph with Vrishabha (Taurus, Earth, Venus-ruled) sidereal Sun + Rohini Pada 4 (Moon-ruled, Cart/Banyan) Surya Nakshatra interpreted with ancient/precise tone.
- [ ] **Personality Architecture + ELEMENTAL CONVERGENCE live** — fill Choleric (Fire) + Type 8 Challenger, regenerate → verify the prompt-injected convergence note ("Temperament=Fire matches BaZi day-master=Fire") is explicitly celebrated by the model as multi-tradition validation.
- [ ] **EASTERN DESTINY new framing live** — verify the prompt opens with "Chinese astrology (BaZi · the Four Pillars of Destiny — the most precise system of the Chinese zodiac…)" + the current-year-context line ("We stand now in the Year of the Yang Fire Horse · 2026") + ally/harmony/clash/neutral interpretation between pioneer's Year-pillar (Rooster) and current Horse year.
- [ ] **Ancestral Law cards live** — verify any pillar bulleted as `**ALLCAPS HEADING:**` (e.g. BIPHASIC LAW, TRAINING BEFORE MEALS) renders as elevated ⚔ law cards, NOT as plain bullet items.
- [ ] **Canon-anchor first-only live** — confirm "300,000 years" appears as gold chip ONLY on first mention; subsequent mentions stay plain body text.
- [ ] **Streaming bounce check** — watch the streaming token-by-token reveal during the 10s decode ritual; the early h2s (Pioneer Identity, Pillar 1) should NOT fade-bounce. Final cascade should still play once.
- [ ] **Mobile real-device sweep** on iPhone for the new temperament/enneagram chip grids and empty-state trio ignition.

### S33 — DEFERRED FROM S32

- [ ] **Personality Signature dashboard card (Option B)** — NEW card showing 🔥 Fire/Choleric (Hippocratic) + 🐀 Yang Fire Rat (BaZi day-master) + ♉ Vrishabha/Earth (Vedic) + ⚔ Type 8 Challenger (Enneagram) side by side with **ELEMENTAL CONVERGENCE banner** highlighting matching elements. The convergence centrepiece. Jeffrey approved the design at end of S32 with "we will do that tomorrow."
- [ ] **Optional**: Move Personality Architecture section from step 3 → step 4 to group all archetypal/design fields together (HD, Galactic, Gene Keys, Temperament, Enneagram). Reduces step 3 cognitive load.
- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior figure (still empty above tier 7 — carried from S30/S31).
- [ ] **Validation hint wiring** — `.f-invalid-hint` CSS class added in S31; needs JS wiring to show helpful messages under invalid form fields.
- [ ] **ANCESTRA streaming dropcap** — first-letter pseudo applies but with `textContent` rewrites the dropcap jumps as new chars arrive.
- [ ] **Inscribed Transmissions search/filter** — once a pioneer has 20+ saved, search by keyword or filter by mood.

---

## CRITICAL — SESSION 31 (May 16 2026)

**S31 PROTEIN ENGINE + ANCESTRA REBUILD + POLISH PASS SHIPPED.** Foundational protein engine rewrite (locked-rule bio-individual math, hand method, 2.0/1.7 gender caps on final daily grams). Two new dashboard cards (Protein Intuition · Inscribed Transmissions). ANCESTRA fully reimagined: dropped iMessage bubble for Cormorant transmission text, lineage-aware welcome/quick-picks, tone-aware eyebrow with mood halo, full pioneer context visibility (25+ fields + protein engine + cached protocols + web_search tool), ✦ Inscribe button per message saving to Pioneer Log. Voice wave indicator. Mid-flight mood detection during streaming. Questionnaire deep polish (Cinzel typography + sacred CTA + mobile collapse). Blueprint typography refined (body density + mobile scaling). 

**Jeffrey's locked rules saved to `feedback_protein_rules.md`:**
- Male: 1.5 → 2.0 g/kg | Female: 1.2 → 1.7 g/kg (hard ceiling on FINAL daily grams)
- 45/55 AM/PM split (PM lands at 1.1× per-meal leeway at cap by design)
- Per-meal grams ≤ body weight kg (soft, +10% leeway)
- OMAD = 1.1× body weight (option B chosen)
- "Ballparks not draconian laws" philosophy
- Hand method: 1 palm cooked meat ≈ 28g protein

**S31 grand totals:** ~1,400 lines of new code, 2 new cards, 1 fully rebuilt chatbot, 3 polish passes, zero console errors.

### HIGH PRIORITY — smoke test S31 deliverables with a live API run

- [ ] **Pillar 4 manifesto live** — generate Jeffrey's full protocol → verify (1) opens with "Our ancestors did not count calories" 3-paragraph manifesto, (2) Hand Method legend renders with Palm/Cup/Thumb/4-Tips/Fist, (3) per-meal grammar paragraph appears with his specific 60g/66g numbers, (4) protein calibration anchors line at bottom shows daily/AM/PM/OMAD/multiplier/absorption/mods
- [ ] **ANCESTRA full context live** — generate protocol, ask her food-specific question → verify she references his exact protein targets in palms, his Greek/Lithuanian lineage, his B+ blood type, his specific aversions. Then ask her time-sensitive question → verify web_search fires (max 3 uses per conversation)
- [ ] **Mid-flight mood detection live** — during streaming, watch the eyebrow on ANCESTRA's response. Should flip from "ANCESTRA LISTENS" to actual tone (REMEMBERS/CHALLENGES/etc.) after ~40 chars
- [ ] **Inscribe → Pioneer Log round trip** — pioneer taps ✦ Inscribe on a message → toast confirms → switch to Pioneer Log → verify the inscribed transmission appears with correct tone eyebrow + relative timestamp + Cormorant italic styling
- [ ] **Voice wave on real TTS** — toggle Voice On, ask ANCESTRA something → verify 8 gold bars + "SHE SPEAKS" label appear under her body while audio plays, disappear when she finishes
- [ ] **Protein Intuition phase transition** — manipulate `pi-calibration-start` to a date >14 days ago → verify card switches to "Intuition unlocked" mode, grams fade, mantra changes to "The grams have disappeared..."
- [ ] **Tap-to-mark meals + streak** — generate protocol, tap both AM and PM plates → verify both go green, +12 XP per meal, streak ticks to 1-day chip
- [ ] **Mobile real-device** sweep on iPhone for all S31 surfaces — ANCESTRA dark canvas, Protein Intuition card, Inscribed Transmissions card, wizard collapsed-labels mode

### S32 — DEFERRED FROM S31

- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior figure (carried over from S30; figure still empty above tier 7)
- [ ] **Validation hint wiring** — `.f-invalid-hint` CSS class added; needs JS wiring to show helpful messages under invalid form fields
- [ ] **ANCESTRA streaming dropcap** — currently first-letter pseudo applies, but with `textContent` rewrites the dropcap "jumps" as new chars arrive. Could be smoother with HTML wrap pattern
- [ ] **Mood-aware idle particles** — currently 14 flecks; could shift colour palette based on most recent message mood class
- [ ] **Inscribed Transmissions search/filter** — once a pioneer has 20+ saved, search by keyword or filter by mood

---

## CRITICAL — SESSION 30 (May 15 2026)

**S30 BILLION-DOLLAR WOW PASS SHIPPED.** Jeffrey's directive: monthly subscription = retention through epic interactivity + visible ascension + daily-return wow. Five major shippings end-to-end browser-verified:

1. **Threshold doorway page wow-layer** — empty bottom half now alive: 9-Pillar preview constellation that ignites gold one-by-one (220ms stagger), 6 cycling ancestor lineage whispers (4.8s rotation), 26 ambient gold/cyan particles rising through the canvas. Em-dash in CTA replaced with middle dot.

2. **Decode countdown ritual** — the 10-second moment between "Begin Decoding" and Blueprint reveal is now THE cinematic centrepiece: 9 Judge sigils (the 9 Pillars personified) ignite with a single audio ding each at every 1-second mark across an ascending pentatonic (C4 → C6). Final triumphant chord (C5 E5 G5 C6) at the BLUEPRINT DECODED moment. 22 ambient flecks rise inside the ritual canvas. Heartbeat halo behind the countdown numbers.

3. **TIER LADDER expanded 7 → 9 tiers** (zero breaking changes — added above existing tiers). New tiers: **Alpha Beast** (8000 XP, ⟁) and **Eternal Mythos** (16000 XP, ∞). Each xpLevels entry now carries a `glyph` field for rendering.

4. **NEW Path of Ascension dashboard card** — full visible 9-tier ladder with three states (unlocked gold / current full halo + breathing + "YOU ARE HERE" rotated marker / locked dimmed but visible with XP gates shown). Gold progress rail at top showing % to next tier. Eternal Mythos gets cosmic shimmer animation. Auto-renders on awardXP. Mobile responsive. Registered in dashCardDefs as default-on. Browser-verified at XP=0/280/8500/18000.

5. **EPIC LEVEL-UP celebration** — `luLevels` shadow system DELETED, checkLevelUp now reads canonical xpLevels (single source of truth across the platform). Each tier-cross fires a cinematic overlay: shimmering animated border, breathing tier glyph, 32 gold + cyan particles inside the overlay, "NEWLY UNLOCKED" benefits block, big Cinzel "SPEAK ALOUD" decree per tier ("I REMEMBER WHO I AM" for Pioneer, "I AM THE TECHNOLOGY" for Warrior, etc.), "Next ascension: WARRIOR at 250 XP" hint, button retitled "I AM PIONEER →", multi-layer audio (chord + 4-note arpeggio), confetti.

6. **Dashboard ambient breathing** + **Form polish** + **Blueprint stream reveal cascade** + **Protocol motion layer** — all interactive surfaces gained subtle micro-animations: streak number ember pulse, streak items hover lift, active streak fire breath, ritual cells glow pulse, zone divider halo breathe, d-card hover elevation, form input focus glow + step circle breathing animation, form title cyan pulsing dot, Blueprint h2 cascade-reveal entrance, protocol card hover lift + accent rule ignite + Roman numeral spread.

**S30 grand totals:** ~620 lines of new code, 12 new functions, 2 new dashboard tier celebrations system, zero console errors throughout.

### HIGH PRIORITY — smoke test S30 deliverables with a live API run

- [ ] **Decode ritual audio** — generate a real protocol → confirm: (1) 9 judge dings actually play through speakers (Chrome autoplay policy should unblock on the "Begin Decoding" user gesture), (2) final triumphant chord plays at BLUEPRINT DECODED moment, (3) all 9 judges visibly ignite gold across the 10s ritual, (4) heartbeat halo pulses behind countdown numbers
- [ ] **Threshold full first-impression** — clear sessionStorage + reload → verify the threshold renders all 3 wow layers (constellation, whispers, particles) and the ignition sequence completes in ~8.3s
- [ ] **Live tier-cross level-up** — start as Initiate, complete enough card rituals to cross 100 XP into Pioneer → verify the cinematic overlay fires unprompted with all elements (shimmer border, particles, decree, newly unlocked, tier-named button, audio chord)
- [ ] **Path of Ascension card** — generate protocol, navigate to dashboard → confirm card renders all 9 tiers, current highlighted with halo, locked tiers visible with "X XP TO UNLOCK" gates, progress rail fills correctly toward next tier
- [ ] **Mobile real-device** sweep on iPhone — threshold constellation under 375px (may need wrap to 2 rows of 5+4), decode ritual 9 judges (may be tight), Path of Ascension tier rows (mobile collapse logic added but not real-device tested), level-up overlay (480px width may need adjustment)

### S31 — DEFERRED FROM S30

- [ ] **Tier 8 + 9 SVG visuals** in Journey Logbook warrior-svg — figure currently has data-only-tier groups for tiers 1-7 only. At Alpha Beast/Eternal Mythos the eco-group will be empty. Add new SVG layers for Primordial (tier 8) and Eternal Field (tier 9).
- [ ] **Decode ritual phase-specific judge groupings** — currently judges ignite linearly. Could be more meaningful: phase 1 (lineage, 0-2.3s) ignites Judges I-III (Light, Air, Water — the elements); phase 2 (galactic, 2.3-4.6s) ignites IV-VI (Nutrition, Earth, Movement — the body); phase 3 (warrior, 4.6-6.9s) ignites VII-IX (Mind, Tribe, Soul — the higher pillars). Final phase = all 9 + chord.
- [ ] **Tier-specific card rewards** — when Pioneer crosses to Warrior tier, unlock new dashboard cards (e.g. Sentinel tier unlocks Pioneer Tribe sharing tier system; Sovereign tier unlocks Manifestation Architecture Pro). Make ascension feel like genuine new powers.
- [ ] **Per-tier Path of Ascension hover detail panel** — clicking a future tier expands a small panel showing exactly what unlocks at that XP level (mini tier preview)

---

## CRITICAL — SESSION 29 (May 14 2026)

**Dashboard world-class pass + protocols unified grammar SHIPPED.** 9 dashboard cards consolidated/upgraded (Resonance Frequency parent absorbs 4 sub-cards; Streak Spine folds in Achievements; Cosmic Activation 3-layer tap-through replaces Tzolkin+Hermetic; Today's Mission gains 5 curated quick-picks; Warriors Creed becomes a line-by-line speak ritual; Logger gains intensity slider + feel chips + 7-day heatmap; Today's Quests gains 3-pillar progress rings + Sovereign Day banner; Pioneer's Journal gains streak chip + wordcount + autosave flash; Pioneer Tribe gains 4 post-type chips + charcount + active-pioneers tag). Chronicle event taxonomy + record + render built from scratch — 11 first-time events wired across all S28 cards. Unified `fmtProtocol(text, opts)` renderer ships with grammar `## SECTION + WHEN: + HOW: + WHY: + STACK:` — 4 worst protocol prompts rewritten (Cellular Purification, Male Hormone, Female Hormone, Mindset/Soul, Sleep) to emit this surgical SOP format. Blueprint section navigator + reading progress bar added. Cinematic XP burst celebrations (gold particles + flash + Cinzel "+N XP") for awards ≥10. Direction-aware questionnaire step transitions + auto-focus + haptic feedback. dashCardDefs collapsed from 22 → 18 entries. 28 new S29 functions defined. Zero console errors.

**Protocol category-feel layer + CSS collision fix (S29 extension 1):** When asked "is it fully uniform — double checked?" an audit found my new `fmtProtocol` styles were unscoped and would have OVERRIDDEN the legacy static cards' (.proto-section-head/.proto-tile/.proto-tile-label/.proto-tile-body) visuals. Fixed by scoping all 18 new selectors under `.proto-unified` parent. Then built 5-category CSS-feel layer (`.proto-cat-rhythm` clock-tick · `.proto-cat-fuel` ember glow · `.proto-cat-cellular` clinical pulse · `.proto-cat-spirit` ethereal shimmer + violet gradient · `.proto-cat-special` urgent red-dot ping). All 11 cards tagged with appropriate category modifiers — uniform shell + accent stays the same, atmosphere varies by category.

**Dashboard audit + 3 legacy lifts + duplicate quiz killed (S29 extension 2):** When asked "have you done a full dashboard audit?" honest answer was no. Audit revealed: (1) DUPLICATE quiz card — both Pillar Quiz of the Day AND legacy Daily Ancestral Quiz were rendering, sharing IDs `quiz-question`/`quiz-options`. Removed the legacy card; kept hidden orphan stubs for back-compat with `loadDailyQuiz`. (2) Three legacy cards (Daily Activation Tracker, Hormetic Challenge, Biometrics) sitting plain next to the new pro cards — visually inconsistent. Lifted all three: Hormetic gets cream-amber gradient + pulsing badge + gold ⚡ Cross the Edge button + streak chip + Edge-crossed completion banner + +10 XP via cardRitual('hormetic'). Biometrics gets red→amber→green gradient slider tracks + gold-bordered thumbs + Cinzel 16px values + 4 live insight chips (Low/Steady/Strong/Apex tiered by value) + streak chip. Tracker gets gold streak chip + hover-lift items + done-state gradient. `renderChallenge` patched so reroll resets the new button copy + done banner correctly. `updateBio` extended with insight refresh + bioTier helper.

**Closing Wisdom + Weekly Check-in lifted (S29 extension 3):** When asked to "act like the world class designer you are — make sure things work, no pretty words", two remaining plain cards lifted with pixel-verified live evidence. Closing Wisdom → parchment cream-amber gradient + top/bottom hairline borders + Cinzel ornament `⎯ ✦ ⎯` + Playfair Display 20px italic 31px line-height quote centred max-width 640px + "↻ Another transmission" button. Weekly Check-in → violet Sunday-rite gradient + 200px radial halo top-left + 5 adherence chips (100%/80%/60%/40%/20%) replacing the dropdown + violet selected state + glyph-labelled inputs (🏆 Win / 🔥 Challenge / ⚡ Adherence) + violet Cinzel "✦ Submit to ANCESTRA" button + new helper `pickCheckinAdh(val, btn)` syncs chip click → hidden `<select id="ci-adherence">`. Live-verified active chip color = `rgb(124, 58, 237)` with violet box-shadow.

**S29 grand totals across base + 3 extensions:** 14 pro-grade dashboard cards (Mission · Creed · Resonance · Streak Spine · Train Log · Quest · Cosmic · Journal · Tribe · Hormetic · Biometrics · Tracker · Wisdom · Check-in) + 4 unified-grammar protocols + 11-entry Chronicle + 5-category protocol-feel layer + Blueprint nav + cinematic XP + duplicate quiz killed. Zero console errors. ~2,200 lines of new code across CSS + HTML + JS.

### HIGH PRIORITY — smoke test S29 deliverables with a live API run

- [ ] **Unified protocol grammar live test** — generate Jeffrey's full protocol → confirm: (1) all 4 rewritten protocols emit `## SECTION` + WHEN/HOW/WHY/STACK tags consistently, (2) `fmtProtocol` parses into proto-section + proto-tile-when/how/why/stack blocks with proper accents, (3) `HOW:` bullet lists render with dot markers, (4) no fall-through to legacy `fmt()` (which means the model deviated from grammar). Test surfaces: Cellular Purification, Male Hormone, Mindset/Soul, Sleep, plus Female Hormone via Danya's profile.
- [ ] **Chronicle feed live test** — complete one of each S28 ritual today (Electric, Vow, Animal, Quiz, Sun Trinity, Cold Plunge, BAS, Mantra, Cosmic Seal, Creed Rite) → verify each fires `recordChronicleEvent`, the entries appear in the Pioneer Log (view-log → scroll to Chronicle section), newest-first, with correct glyphs.
- [ ] **Cosmic Activation seal persistence** — seal today's cosmic activation → reload page → confirm sealed state restored (✦ Activation Sealed banner shown, all 3 stepper dots done, layers hidden).
- [ ] **Blueprint navigator live** — generate full protocol → verify floating right-rail nav appears with all h2 sections, reading progress bar fills as you scroll, current section highlighted, click-jump scrolls smoothly to section.
- [ ] **Cinematic XP burst** — complete a 15+ XP ritual → verify gold particles radiate from center, "+N XP" Cinzel burst appears, flash backdrop fades, auto-cleanup at 1.5s.

### S30 — DEFERRED FROM S29

- [ ] **Questionnaire deep polish pass** — 4-step wizard structure is solid; deserves dedicated styling pass (microcopy refinements, edge-state visuals, mobile rhythm)
- [ ] **Decoded Blueprint deep polish pass** — rendering hierarchy, spacing, type pairs (Cormorant + Cinzel) refinements
- [ ] **Mobile real-device sweep** on iPhone — verify all S29 cards + nav rail mobile-collapse correctly
- [ ] **Live API smoke test of S28 prompt changes** (Aversions hardening across 3 prompts, Pillar 1 blue-light, Pillar 4 ancestral fruits, EASTERN DESTINY BaZi) — carried over from S28
- [ ] **Continue dashboard pro-pass on the remaining weaker cards** — Country Flame · Akashic Inscription · Gratitude row · Phase Reminder banner — these are functional but not yet world-class to the S29 standard. Plus a final re-audit of all S28 cards (breath, animal-resonance, constellation, cold-plunge, sun-window, pillar-quiz, voice-rite, time-pierce, night-ritual, ancestral-meditation) to confirm interactive quality across the board.

---

## CRITICAL — SESSION 28 (May 13 2026)

**Dashboard card-by-card re-architecture SHIPPED.** 12 new interactive cards built and verified end-to-end. Shared `cardRitual` utility powers streak/XP plumbing across all interactive cards. Full Chinese Zodiac BaZi engine (year/month/day/hour) + Blueprint integration. Founder's flagship Electric Transcendence 4-step ritual (Ground → Extend → Breathe → Speak → Transcendence Achieved). Morning Sovereign Word zone with Mantra + Vow + One Thing + Manifestation Architecture moved to top. National Flame moved to Tribe zone. Weekly Check-in moved to bottom. Time Pierce now before Night Decree. Mudra Practice migrated from Breath card into Ancestral Meditation card. Body Metrics replaced by Body Awareness Scan (4-channel tap rating). Cold Plunge timer, Sun Window 3-phase tracker, Pillar Quiz of the Day all gamified with streak + XP.

### HIGH PRIORITY — smoke test these S28 prompt changes with a live API run

- [ ] **EASTERN DESTINY (BAZI) Blueprint section** — generate a protocol for two pioneers: one Rat year (1984) + one Dragon year (2000). Verify:
  - Section appears between National Flame and Human Design
  - Opens with the TRUE-DAY-MASTER pillar (not the popular Year-animal)
  - Mentions all 4 pillars: Year + Inner-Month + True-Day + Secret-Hour
  - Closes with day-master element guidance (Water/Fire/Wood/Metal/Earth specific)
  - Does NOT use generic horoscope language ("Tigers are brave")
  - Interprets through THIS pioneer's specific lineage + life-phase

### HIGH PRIORITY (S27 carryover — still needs live API smoke test)

- [ ] **Aversions hardening across 3 prompts** (Matt's headline bug from S27) — generate a protocol for a pioneer who has marked beef + lamb as aversions. Verify:
  - **7-Day Meal Plan**: AM and PM columns lead with wild fish / pasture eggs / organ meats, NEVER ribeye or lamb chops. ONE bracketed gentle-progression hint per week max.
  - **Daily Sovereign Schedule**: protein lines reference wild fish + eggs + organs, never beef as the primary slot.
  - **ANCESTRA chat**: when asked about food, says something close to "I see beef and lamb are not currently on your list, so today I am leaning into wild fish and pasture eggs. Down the line we can twist your arm into trying some lean grass-fed mince when you are ready."
- [ ] **Pillar 1 BLUE LIGHT PROTECTION clause** renders as one clean bullet in the Light & Circadian Rhythm pillar output — names yellow daytime glasses + red night-time glasses with the WHY
- [ ] **Pillar 4 LAYER 2b ANCESTRAL FRUITS & VEGETABLES** delivers 3-5 specific native fruits + 2-3 native vegetables tailored to ancestry (Russian → lingonberry/sea buckthorn/cloudberry; Mediterranean → fig/olive/pomegranate; Celtic → blackberry/elderberry/sloe)

### S29 — DEFERRED CONSOLIDATIONS + MOBILE SWEEP

- [ ] **BioRhythm Intelligence + Biological Age + Genetic Frequency → single Resonance Frequency parent card** (consolidation deferred from S28)
- [ ] **Streaks + Milestones + Achievements → single Streak Spine card** (consolidation deferred from S28)
- [ ] **Today's Omitted Principle + Today's Galactic Activation → tap-through layered card** (consolidation deferred from S28)
- [ ] **Mobile responsive sweep across all 12 new S28 cards** (desktop verified only — need to confirm card grid stacking, electric-card 3-tile framework collapses to single column under 760px, etc.)
- [ ] **Chronicle feed milestone wiring** — wire new S28 milestones to the feed: first Electric Transcendence, first Vow kept, first Animal Resonance honoured, first Pillar Quiz correct, first Sun Trinity, first Cold Plunge logged. Existing taxonomy from S26.

---

## CRITICAL — SESSION 27 (May 12 2026) ARCHIVE

**Matt's live test complete — 5 surgical wins shipped, 2 major audits scoped for S28 + S29.** Foods reference fully restructured to 7 colour-coded cards. Aversions hardened across all 3 downstream prompts (Matt's headline bug). Pillar 1 gained yellow + red blue-blocking glasses directive with the WHY. Pillar 4 gained LAYER 2b ANCESTRAL FRUITS & VEGETABLES — the killer differentiator counter to "all fruit is healthy" myth, with 10 ancestry families. Hex Λ glyph visibility fixed. Warrior Wisdoms 15 → 21 with Jeffrey's actual lineage threading.

### HIGH PRIORITY — smoke test these S27 prompt changes with a live API run

- [ ] **Aversions hardening across 3 prompts** — generate a protocol for a pioneer who has marked beef + lamb as aversions (Matt's profile is perfect). Verify:
  - **7-Day Meal Plan**: AM and PM columns lead with wild fish / pasture eggs / organ meats, NEVER ribeye or lamb chops. ONE bracketed gentle-progression hint per week max.
  - **Daily Sovereign Schedule**: protein lines reference wild fish + eggs + organs, never beef as the primary slot.
  - **ANCESTRA chat**: when asked about food, says something close to "I see beef and lamb are not currently on your list, so today I am leaning into wild fish and pasture eggs. Down the line we can twist your arm into trying some lean grass-fed mince when you are ready."
- [ ] **Pillar 1 BLUE LIGHT PROTECTION clause** renders as one clean bullet in the Light & Circadian Rhythm pillar output — names yellow daytime glasses + red night-time glasses with the WHY (artificial blue → SCN over-firing cortisol → adrenal exhaustion; sunset onward residual blue + green crashes melatonin and testosterone)
- [ ] **Pillar 4 LAYER 2b ANCESTRAL FRUITS & VEGETABLES** delivers 3-5 specific native fruits + 2-3 native vegetables tailored to the pioneer's actual ancestry. Test cases:
  - Russian / Siberian pioneer: should get lingonberry / sea buckthorn / cloudberry / bilberry. NEVER mango, pineapple, banana.
  - Mediterranean / Greek pioneer: fig / olive / pomegranate / grape / citrus
  - Celtic / British pioneer: blackberry / elderberry / sloe / apple / nettle / sorrel

### S28 — DASHBOARD CARD-BY-CARD RE-ARCHITECTURE (SHIPPED May 13 2026)

Jeffrey's vision: every card world-class and interactive. Passive cards die; interactive cards return. Ordered morning → night. Some collapsed, some removed, some made interactive.

**12 new interactive card concepts SHIPPED:**
- [x] **Body Awareness Scan** (replaces Body Metrics — ancestral way doesn't weigh) — 4-tap daily check-in: ENERGY · CLARITY · MOOD · BODY (1-5 each). Tracks subjective health instead of scales. ✓ Verified.
- [x] **Today's Vow** — pick from 5 rotating vows (DOY offset) from 15-vow bank, OR write your own. Locked for the day. End-of-day ✦ Kept (+20 XP, streak) / ⚠ Broke (+5 XP for honesty). ✓ Verified.
- [x] **One Thing** — name THE ONE THING that makes today a success at the start (+8 XP); mark achieved at end of day (+15 XP, streak). ✓ Verified.
- [x] **Interactive Breath Box** — wrap + halo added to existing breath circle. Phase-driven scale animation: Inhale → scale 1.32 cyan, Hold → scale 1.32 gold, Exhale → scale 0.86 violet. Done state → scale 1.05 green. Streak chip. Completion = +12 XP + ritual lock. ✓ Verified (CSS rules confirmed via getComputedStyle).
- [x] **Mantra Speak-Aloud (gold pulse upgrade)** — wrapped existing `nextMantraRound()` with monkey-patch that fires `.mantra-pulsing` class for 1.4s gold ripple on each round tap. Streak chip in header. ✓ Verified.
- [x] **Mudra Practice migrated** — cut from Breath Session card, inserted into Ancestral Meditation card with dark-theme styling (gold-on-dark, SVG inverted). All hooks preserved (#mudra-svg/#mudra-name/etc IDs intact). ✓ Verified.
- [x] **Cold Plunge Counter** — SVG ring countdown timer (3-min goal), Start/Stop, log dip (≥10s minimum). Lifetime stats: today dips · personal best · total dips. Per-dip XP scaled (1 XP per 6s, cap 30). First daily dip triggers ritual + streak. ✓ Verified.
- [x] **Sun Window Tracker** — 3 windows: 🌅 Dawn (first 30 min post-sunrise) · ☀️ Midday (UV high) · 🌇 Dusk (30 min pre-sunset). Each tap = +5 XP. All 3 = +15 XP Solar Trinity, streak. ✓ Verified.
- [x] **Pillar Quiz of the Day** — 12-question rotating bank covering all 9 Pillars + core (300,000 years). Multi-choice (4 options). Lock answer reveals: verdict + THE TRUTH bold + lore paragraph. Correct = +15 XP, incorrect = +5 XP. Streak ticks daily. ✓ Verified.
- [x] **Ancestral Question** — 12-prompt rotating bank ("What would your grandfather do here?" etc). Inscribe answer (+12 XP, streak). ✓ Verified.
- [x] **Animal Resonance (Chinese Zodiac)** — full BaZi engine (Year + Inner-Month + True-Day-Master + Secret-Hour). Shows pioneer's 4 pillars with day-master highlighted as true self. Today's day-pillar resonance vs year animal: peach blossom · trinity ally · six harmonies · clash · neutral. 5 colour-coded resonance copies. Honour the Day (+10 XP, streak). ✓ Verified rendering Jeffrey's chart (Yang Wood Rat + Monkey + Yang Earth Dog + Snake).
- [x] **⚡ Electric Transcendence (founder's flagship)** — full-width dramatic dark glassmorphic card. 3-tile Transducer Framework (⊖ Earth Pole · ⫯ You The Antenna · ⊕ Sky Pole). 4 step buttons: GROUND · EXTEND · BREATHE · SPEAK. All 4 tapped → Transcendence Achieved banner with pulsing glow + Quantum Architect framing (local access point · gamma state · akashic interface · continuum bends). Streak + lifetime ∞ counter. +30 XP. ✓ Verified.

**Card ordering reshuffle (morning → night) — SHIPPED:**
- [x] Today's Motivation Mantra → MOVED TO TOP (new Zone I-B "Sovereign Word")
- [x] Pioneer Manifestation Architecture → MOVED TO TOP (Sovereign Word zone)
- [x] National Flame card → MOVED DOWN to Zone VI Tribe (before Pioneer Tribe card)
- [x] Time of Piercing Manifestation → MOVED before Sovereign Night Decree
- [x] Sovereign Night Decree → stays at the bottom (after Time Pierce)
- [x] Weekly Check-in → MOVED to bottom (after Integration Path)
- [ ] End-of-day Gratitude → near bottom (still in Zone V Evening — acceptable)

**Card consolidations (DEFERRED TO S29):**
- [ ] BioRhythm Intelligence + Biological Age + Today's Genetic Frequency → single Resonance Frequency card
- [ ] Streaks + Milestones + Achievements → single Streak Spine card
- [ ] Today's Omitted Principle + Today's Genetic Frequency → collapse into Today's Galactic Activation with tap-through layers
- [x] Body Metrics → REMOVED entirely (replaced by Body Awareness Scan)

**Foundation infrastructure SHIPPED:**
- [x] Shared `window.cardRitual` utility: getState, markDone, getStreak, todayDone, resetToday. All 12 new cards use the same plumbing.
- [x] All 9 new cards registered in `dashCardDefs` customise toggle list
- [x] Init hooks added to `loadDashboard()` for all new loaders
- [x] Chinese Zodiac BaZi engine (`window.BAZI`) — pure-JS module with Lichun cutoff, 1900 epoch, relationship engine
- [x] Chinese Zodiac Blueprint paragraph woven into prompt (EASTERN DESTINY section between National Flame and Human Design)

**Interactive transforms (existing cards):**
- [ ] Today's Mission → "Set My Mission" with 5 options + custom input
- [ ] Today's Galactic Activation → tap-to-reveal layered card (energy → affirmation → embody)
- [ ] Warriors Creed → restructure (too long currently, needs presentation that makes pioneer WANT to speak it)
- [ ] Logger / Training card → improvement pass
- [ ] Today's Quest → review placement + interactivity
- [ ] Pioneer's Journal → review placement near end + optimise UX
- [ ] Pioneer Tribe Sharing → review placement + optimise interaction

### S29 — PROTOCOLS UNIFIED FORMAT AUDIT

Architectural principle: Decoded Blueprint = mythic transmission (narrative prose). Protocols = surgical SOPs (structured, repeatable). They should look completely different. Currently 4 protocol cards still emit raw streamed markdown with stray apostrophes, asterisks, weird grammar marks (Matt's exact feedback).

- [ ] **Cellular Purification & Hormesis Protocol** — rewrite prompt to emit structured blocks (`PROTOCOL:`, `WHEN:`, `HOW:`, `WHY:`, `STACK:`)
- [ ] **Male Hormone Optimisation Protocol** — same structured rewrite
- [ ] **Mindset, Consciousness & Soul Protocol** — currently reads "too much like the Decoded Blueprint" per Matt — needs SOP grammar not mythic prose
- [ ] **Sleep Optimisation Protocol** — same fix; currently mirrors Blueprint format too closely
- [ ] Build fmt() renderer enhancements for the new structured blocks → proto-section / proto-tile / proto-step components
- [ ] Full audit across all 11 protocol cards to confirm uniform body format after the 4 above are fixed

### S30 — FORM REFINEMENTS (deferred from S27)

- [ ] **Primary Training Style: single dropdown → multi-chip top 3** — mirror the hermetic-chip pattern at line 2381 (10 chips + counter "(0/3 selected)" + cap-at-3 toggle function). Update downstream Pillar 5 logic to substring-match against comma-separated values (already substring-based so likely no change needed at consumers).

### CARRYOVER FROM EARLIER SESSIONS — still open

- [ ] **Spring tide ACTIVE state visual** — only triggers within ±1.5 days of new/full moon. Need to test on actual full/new moon date.
- [ ] **Mobile responsive sweep** — still only desktop (1280×900 + 1400×900) verified across S25 / S26 / S27. Confirm: Environment card 2×2 → 1-col, dashboard zones tighten, 11 protocol cards single-column, Warrior Hero card 2-col → stack under 760px, Akashic Inscription card legible on mobile, new 7-card foods reference legible on mobile.
- [ ] **Dashboard Gene Keys card** (carryover S24) — `pioneerData.gkLifeWork` still always empty. Needs post-stream parse to pull Life's Work key from Blueprint text.
- [ ] **Expand Warrior Wisdom library to 60+ entries** — now at 21 (was 15). Carryover S23 / S24 / S25 / S26.
- [ ] **Chronicle feed milestone wiring** (S26 carryover) — Logbook Chronicle card and graceful empty state shipped, but no events feed it yet. Needs milestone taxonomy (first protocol decoded, first 7/14/30-day streak, first mantra spoken, first Akashic inscription, tier-up moments) and the wiring. ~1-2h job, deferred until post-test triage.

---

## SESSION 27 — MATT'S LIVE TEST + FOODS 7-CARD + AVERSIONS HARDENING + PILLAR UPGRADES (May 12 2026)

### Phase 1 — Pre-test surgical wins
- [x] Em-dash sweep on Matt-facing copy: threshold button "I Am Ready - Begin Decoding", ANCESTRA welcome "Generate your protocol - her first transmission arrives with it.", 4 meal-swaps card stragglers (Carb Swaps footer, Fat Swaps "Never reduce fat", Fat Law line, intro line)
- [x] Foods reference initial pass: 1 vegetable card → 5 cards (Vegetables expanded + Fruits + Fats & Oils + Herbs & Spices + Salts & Condiments)
- [x] Warrior Wisdom array 15 → 21 entries weaving Jeffrey's actual lineage (Žemyna / Lithuanian Romuva — paternal line; Polemos / Heraclitus / Ionian Greek — maternal line; N!ow / San Bushmen — Cape birth-land; Tengri / Mongolian steppe; Aloha 'Āina / Hawaiian; Phýlakas / Evzone — Tsoutsos name lineage)

### Phase 2 — Mid-test foods reference restructure (Jeffrey's spec)
- [x] Tore down 5-card pass and rebuilt as 7 colour-coded reference cards with sub-grouping inside the Vegetables card
- [x] Universal organic banner at top: "🌱 Every plant food: organic, non-sprayed, local, in season. The plant is only as clean as the soil it grew in."
- [x] 1. 🥗 Vegetables (green) — sub-grouped: LEAFY & STALK · STALKS & BULBS · ALLIUMS (cooked, never raw) · AROMATIC ROOTS. Added sea vegetables, microgreens, garlic / onion / spring onion / shallots / leeks, ginger / galangal / lemongrass
- [x] 2. 🥕 Vegetable Carbs (orange — NEW) — Butternut · Spaghetti squash · Pumpkin · Carrot · Parsnip
- [x] 3. 🍒 Fruits (coral / pink) — Jeffrey's exact list: avocado · olives · coconut · blueberries · blackberries · raspberries · indigenous berries · lemon / lime · seasonal indigenous fruits
- [x] 4. 🥑 Fats & Oils (gold) — ANIMAL FATS primary col + COLD-PRESSED PLANT OILS col. Butter / ghee / sheep-goat dairy fat / macadamia removed (now in Dairy)
- [x] 5. 🥛 Dairy (cream / ivory — NEW) — Raw · Pasture-Raised · A2 only: kefir · yoghurt · skyr · aged cheeses · cream · butter · ghee. Plant alternative sub-line: coconut cream / coconut milk (100% coconut)
- [x] 6. 🌿 Herbs & Spices (deep forest green) — garlic / ginger removed (now in Vegetables), saffron + sumac added
- [x] 7. 🧂 Salts & Condiments (silver / cyan) — preserved

### Phase 5 — Consolidation pass (final session sweep before S28)
- [x] Body Metrics card REMOVED from dashboard markup (lines 3138-3161) — replaced with HTML comment marking slot for S28 Body Awareness Scan
- [x] Body Metrics entry removed from `DASH_CARDS` customise list (line 13090)
- [x] 5 high-visibility em-dash → hyphen swaps: `<title>` tag, cert stamp "Ancestral Intelligence Protocol - Fully Integrated", form labels (Full Name, Body Notes, Your Story)
- [x] Remaining em-dashes (~30+ across form options, slider labels, physique goal dropdowns) catalogued in CRITICAL section as S28 polish carryover

### Phase 3 — Post-test surgical punch list
- [x] HD verified reading copy at line 2341: added "official Human Design" qualifier per Jeffrey's exact paste
- [x] Hex Λ glyph visibility — CSS bumped to 5px stroke + dual drop-shadow (gold 14px + white 5px), path enlarged 32×36 → 44×44. Both static (line 2482) and dynamic reset (line 6888).
- [x] Pillar 1 BLUE LIGHT PROTECTION clause inserted at line 7642 — yellow daytime glasses + red nighttime glasses with WHY (SCN over-firing cortisol from artificial blue; sunset residual blue + green crashes melatonin / testosterone). Brand recs: Ra Optics / BluBlox / TrueDark.
- [x] Pillar 4 LAYER 2b ANCESTRAL FRUITS & VEGETABLES inserted at lines 7679-7693 — 10 ancestry families with specific native fruit + vegetable lists. Counters "all fruit is healthy" myth.
- [x] Food aversions hardening across 3 downstream prompts:
  - 7-Day Meal Plan prompt (lines 9183-9190) — Intolerances + Aversions in PIONEER PROFILE + AVERSION RULE block
  - Daily Sovereign Schedule prompt (lines 9637-9643) — INTOLERANCES + AVERSIONS + AVERSION RULE
  - ANCESTRA system prompt (line 12860) — conditional AVERSIONS clause with the "I see beef and lamb are not currently on your list… down the line we can twist your arm" framing
- [x] Preview server architecture restored — recreated /tmp/iht_serve.py with sandbox-compatible config (serves /tmp with no-cache headers)

---

## SESSION 26 — TWO-TAB REBUILD + FORM PANEL + AKASHIC + WARRIOR PILL (May 8 2026)

### Item 1 — Ancestra polish
- [x] Header rebuilt with crescent-cradled-flame hex glyph (62px SVG with radial gold inner glow + breathing animation)
- [x] Title 20px Playfair → 30px Cinzel with 6px tracking
- [x] New eyebrow "She Who Remembers" + Cormorant italic tagline "She remembers what you forgot."
- [x] Status reformatted "● Online · powered by RealΛI" (em-dash stripped, Λ rendered cyan inline)
- [x] Stream loop rewritten with `requestAnimationFrame` paced render queue (~120 chars/sec, Claude-chat feel)
- [x] 600ms typing-dot hold before first reveal
- [x] `sanitizeAncestra()` strips em-dashes, en-dashes, double-hyphens from every chunk on intake (third safety net beyond prompt + sanitised history/TTS)
- [x] Cyan blinking caret class `.cmsg-streaming::after` during stream
- [x] max_tokens 400 → 500
- [x] Prompt rules: 2-3 short paragraphs separated by blank line, 60-110 word target, em-dash ban hardened
- [x] System prompt cleaned of em-dashes in PERSONALITY, HOW TO SPEAK, FIRST MESSAGE OPENING, SCOPE, HARD RULES blocks
- [x] 5 welcome/chip strings cleaned of em-dashes

### Item 2 — Form waiting panel
- [x] Beehive `hex-cluster` (6 petals + 1 core) deleted from CSS, static HTML, and dynamic clearForm reset
- [x] Replaced with `.rb-hex` SVG: single 172px hexagon with 6 separately-cycling edge colours (cyan → gold → purple → pink → green → orange) via -1s phase-offset rbCycle keyframes
- [x] White Λ glyph centered with drop-shadow glow
- [x] `.iht-trio` row of 3 hex-framed glyphs: 🧬 DNA helix (cyan), human silhouette (gold), radiating sun (orange) with BLOODLINE · BODY · SOURCE labels
- [x] 4.5s phased breathing animation per cell
- [x] Static + dynamic versions kept in sync

### Item 3 — Journey Logbook
- [x] Tab `📓 Daily Log` → `📜 Journey Logbook`
- [x] Header rebranded; em-dash stripped from tagline
- [x] Three chronological act dividers (THE PIONEER · THE EVIDENCE · THE CHRONICLE) with Cinzel gold eyebrow + Cormorant subtitle
- [x] `.warrior-hero` card 2-column grid: 240×264 SVG + tier ladder + rainbow XP bar + tier-specific blessing
- [x] Single layered SVG architecture — `data-min-tier` (cumulative) + `data-only-tier` (ecosystem swap), one render function toggles visibility
- [x] **Both `xpLevels` arrays consolidated into one 7-tier definition**: Initiate (0) · Pioneer (100) · Warrior (250) · Sentinel (500) · Sovereign (1000) · Ancestral Master (2000) · Living Mythos (4000). Each tier carries `eco` and `blessing` fields. Eliminated the conflicting 6-tier vs 8-tier shadow declarations.
- [x] Tier ladder renders all 7 with current/unlocked/locked states, pulsing gold dot on current
- [x] Rainbow XP gradient (cyan/gold/pink) mirrors form-panel rainbow hex for visual continuity
- [x] Chronicle card + graceful empty state shipped (wiring deferred — see CRITICAL)
- [x] Em-dashes stripped from streak history label, biometric trends header, log empty state, XP-award toasts, pp-streak-fire fallback

### Item 4 — Akashic Records Prayer
- [x] New Pillar 9 subsection `### THE AKASHIC PRAYER` directive — 5 first-person present-tense lines following exact `I am / I inscribe / I release / I receive / I become` pattern
- [x] New fmt() regex catches `AKASHIC PRAYER:` block and renders as `bp-akashic-prayer` card with eyebrow + INSCRIPTION title + italic Cormorant lines + footer
- [x] `.bp-akashic-prayer` CSS — deep purple/midnight gradient, gold border, dual radial corner glows
- [x] Dashboard Zone V `Akashic Inscription` card placed between Mantra and End-of-Day Gratitude (ritual flow: speak truth → inscribe identity → reflect)
- [x] `extractAkashicPrayer(text)` parses protocol, `renderAkashicInscription()` populates card and gates button against `akashic-inscribed-date` storage, `markAkashicInscribed()` awards 15 XP and locks button until next calendar day
- [x] Wired into `buildDashboard()` alongside `loadManifArch()`

### Item 5 — Warrior pill on Dashboard NOW-bar
- [x] `.warrior-pill` CSS matching NOW-pill grammar, gold border, glowing Λ glyph
- [x] `dash-now-bar` restructured with left-flex group wrapping NOW-pill + warrior-pill, Customise on right
- [x] `_toRoman()` helper, `goToJourneyLogbook()` (clicks Logbook tab), `updateWarriorPill()` reads `pioneer-xp` and renders tier name + Roman numeral fraction
- [x] Wired into `buildDashboard()` AND `awardXP()` for live cross-surface sync (XP grants instantly update both pill and avatar)

### Sandbox / preview architecture
- [x] Investigated launch.json swap to live-serve from working dir → blocked by macOS sandbox (`PermissionError [Errno 1]` on `os.getcwd()` and `os.listdir()` even with explicit `os.chdir`)
- [x] Recreated `/tmp/iht_serve.py` (sandbox-compatible) with `Cache-Control: no-store` headers + silent log_message
- [x] Background `cp -p` mtime watcher started — auto-syncs working file → /tmp on save (preserves mtime so doesn't busy-loop)
- [x] Memory note `project_preview_serve.md` documents the constraint + watcher pattern

---

## SESSION 25 — THREE-TAB WORLD-CLASS REBUILD (May 6–7 2026)

### Phase 1 — Strategic audit
- [x] Mapped Decoded Blueprint, Protocols tab, Pioneer Dashboard with line refs (30+ cards, 11 protocols, fmt() pipeline)
- [x] Diagnosed dashboard as feature-list not narrative arc → proposed 6-zone chronological flow
- [x] Diagnosed Protocols tab as 10 different design languages → proposed unified `.proto-card` grammar
- [x] Diagnosed Blueprint as missing executive stanza, navigability, pull-quotes, one-liner

### Phase 2 — Environment card (sun · moon · weather · tide)
- [x] Brand new 4-quadrant card replacing old Moon & Sun card
- [x] Q1 Sun: sunrise/sunset/daylight/location (existing NOAA calc)
- [x] Q2 Moon: phase + name + illumination % + days to full + spring tide window with ACTIVE-NOW state
- [x] Q3 Weather: today + tomorrow temps + WMO emoji + best 3hr clean training window + "indoors today" all-rain message
- [x] Q4 Tide: next high + next low + dynamic ▲/▼ third event + range/ocean label + inland detection
- [x] Open-Meteo Forecast API + Marine API (free, no auth)
- [x] sessionStorage cache (lat|lon|YYYY-MM-DDTHH)
- [x] 27-city ENV_CITY_COORDS table including Constantia (Atlantic Hout Bay)
- [x] Refresh button (↻) clears caches and rebuilds

### Phase 2b — Optimization sweep (11 fixes)
- [x] `loadSunTimesCard()` geolocation prompt regression eliminated
- [x] 109-line `loadSunTimesCard()` deleted
- [x] `renderMoon()` redundant call + function deleted
- [x] 8 hidden legacy `<span>` stubs removed
- [x] `getEnvCoordinates()` inverted to prefer city table (richer label + ocean)
- [x] Weather "rain · 96% rain" duplicate fixed → "rain · 96% chance"
- [x] `tg-dawn-time` / `tg-sunset-time` writes folded into `renderEnvironmentSun()`
- [x] Inland tide threshold 0.05m → 0.02m (Mediterranean-friendly)
- [x] All-rain training window → "indoors today"
- [x] 6 dead CSS rules removed (`.hero-right-row`, `.moon-display`, `.moon-ico`, `.moon-phase-name`, `.moon-guidance`, `.sun-times`)
- [x] aria-label added to env refresh button
- [x] Net ~150 lines dead code removed

### Phase 3 — Pioneer Dashboard zone re-architecture + immersive layer
- [x] **Six chronological zone dividers** with elegant SVG line-art glyphs:
  - Zone I · Threshold (doorway, 0–6h)
  - Zone II · Sky Check (sun-rays, 6–7h)
  - Zone III · Warrior's Word (crossed swords, 7–9h) — daily inspiration BEFORE action (Jeffrey's correction, not at bottom)
  - Zone IV · The Day Begins (ascending flame, 9–12h)
  - Zone V · Evening Reflection (crescent moon, 17–21h)
  - Zone VI · Tribe & Momentum (8-point star, 21–24h)
- [x] **Time-aware NOW pill** — live clock + zone label + glyph, refreshes every 60s
- [x] **Active-zone glow** — current time-of-day zone gets cyan border, halo, 1.06× scale, glyph stroke recolour
- [x] **Ambient time-of-day tint** — `--ambient-tint` CSS var per zone
- [x] Pulled Environment + closing Wisdom out of hero-right column
- [x] Environment promoted to standalone full-width Zone II
- [x] Closing Wisdom relocated to Zone VI bottom
- [x] **Warrior Wisdom repositioned from top → upper-middle (Zone III)** — daily inspiration not closing thought
- [x] Phase Reminder banner deleted (zone structure replaces it)
- [x] Customise button moved to top strip, paired with NOW pill

### Phase 4 — Protocols tab unified visual grammar (11 cards)
- [x] New `.proto-card` framework with shared hero strip + accent left-rule
- [x] 11 accent palettes via CSS vars (cyan/gold/red/deepgold/blue/purple/violet/midnight/green/scarlet/silver)
- [x] One typography stack: Cinzel headers + Inter body + JetBrains Mono timestamps
- [x] All 11 protocols converted to unified hero strip + Roman numeral eyebrow + glyph circle:
  - I Sovereign Schedule (cyan ☀)
  - II Meal Plan (gold 🥩)
  - III Training (red ⚡)
  - IV Fasting (deepgold ⏱)
  - V Purification (blue ◈)
  - VI Hormone (purple ⚡, "Activated" badge)
  - VII Mindset (violet 🧠)
  - VIII Sleep (midnight 🌙, "Priority" badge)
  - IX Movement (green ⚡, "Ancestral" badge)
  - X Immune (scarlet 🛡)
  - XI Monthly Evolution (silver ⬡)
- [x] **Fasting card body completely rebuilt** with unified components: 1 callout, 3 sections, 2 grids, 5 tiles, 4 numbered steps. Killed the antiquated whitespace.
- [x] Component vocabulary: `.proto-callout`, `.proto-section`, `.proto-grid-2/3`, `.proto-tile`, `.proto-step`, `.proto-note`, `.proto-badge`, `.proto-regen`

### Phase 5 — Decoded Blueprint elevation pass
- [x] **EXECUTIVE STANZA** — 4-line mythic verse opener with ✦ ornaments, Cormorant Garamond italic 22px, centered max-width 620px
- [x] **PULL QUOTE per pillar** — gold Cinzel italic 15px, hairline gold rules, double-quote ornaments
- [x] **INTEGRATION VOW per pillar** — first-person "I vow…" commitment, Cormorant italic, gold border-left, "INTEGRATION VOW" Cinzel eyebrow
- [x] **ONE-LINE PROTOCOL** — distilled to one sentence in dark-gradient hero card with "◈ THE ONE-LINE PROTOCOL" eyebrow + "SPEAK IT · SCREENSHOT IT · LIVE IT" sub
- [x] **Cosmic-zoom identity reordering** — closest-to-self → furthest cosmic origin: Name → Pioneer Alias → Resonance Colour → Ancestral Terrain → Warrior Lineage → National Flame → Human Design → Soul Signature → **Starseed Origin** (moved to end — the furthest reach)
- [x] **PILLAR CLOSING RULE** added to prompt — Claude must output PULL QUOTE: + INTEGRATION VOW: at close of every one of the 9 pillars
- [x] 4 new fmt() regexes for the new elements
- [x] Drop-cap exceptions on new elements

---

---

## SESSION 24 — FORM POLISH + BLUEPRINT REBUILD + DANIEL FEEDBACK (May 5 2026)

### Phase A — Form finalisation
- [x] **Ancestry x4 → multi-chip typeahead** — Ethnicity/Mother/Father/Grandparents Region all multi-mode. Pioneers can layer Greek + Lithuanian + Spartan as chips
- [x] **Decode countdown rebuild** — fixed-height layers, `.cd-active` hides phase/sub/progress, no more text overlap, 88px gold "3" → 24px cyan "BLUEPRINT DECODED" without reflow
- [x] **Your Story textarea** — full predictive-text stack (autocomplete=on, inputmode=text, lang=en)

### Phase B — Decoded Blueprint audit
- [x] **National Flame** lifted out of Pillar 9 → highlighted card after Warrior Lineage, before Human Design
- [x] **9 Pillars cover/manifesto** — AI brand mark (Λ + I), celestial moon-sun-stars divider, "THE 9 PILLARS OF HEALTH" title, manifesto + italic gold subtitle
- [x] **9 SVG line-glyphs** per pillar — sun-with-rays · wind currents · droplet+ripple · sacred flame · mountain+tree · striding figure · third-eye head · linked figures · 8-petal lotus, each in gold-tinted circle
- [x] **Pillar 5 absorbed Toxin Exclusion + Cellular Purification** — uses `### subheadings` (HOME CAVE / ENVIRONMENTAL TOXIN EXCLUSION LIST / CELLULAR PURIFICATION & HORMESIS / OCCUPATION ADAPTATION)
- [x] **Pillars 6, 7, 8, 9 restructured** with `### subheadings` + lead lines + tight bullets (no run-on paragraphs)
- [x] **Pillar 8 MANDATORY children rule** — when pioneer has children, prompt names each by gender + age and writes 2-3 sentences directly to the parent
- [x] **Pillar 2 — clean air promoted** — HEPA H13+ as dedicated 5th bullet, exclusions for synthetic fragrances/scented candles/aerosols
- [x] **CRITICAL RULE 3** — forces literal `### ` headings on own lines, no inline collapse
- [x] **CRITICAL RULE 7 — supplement minimalism** — food-first, no zinc/collagen/whey/multivitamin/B-complex; vitamin D only above latitude 40° in genuine winter
- [x] **fmt() rendering layer** — regex injection for pillars-cover, per-pillar SVG glyph, National Flame card

### Phase C — Daniel test feedback
- [x] **Grandparents' Region/City** — new REGION_OPTS (~110 entries: 36 macro-regions + ~75 ancestral cities) in `City (Country)` format to avoid multi-chip comma collision
- [x] **Health Conditions textarea** — full predictive-text stack
- [x] **Gene Keys number fields removed** — `fgk-lifework` + `fgk-venus` gone (Daniel found confusing); kept Shadow Pattern dropdown under new "Shadow Pattern Under Pressure" section (no Gene Keys jargon); prompt now ALWAYS derives keys from DOB + birth city
- [x] **Step circles 1-4 clickable** — `jumpToStep(n)` function, backward jumps free, forward walks through Step 1/2/3 gating; cursor:pointer + gold hover state
- [x] **Food Aversions field** — new multi-chip typeahead next to Intolerances, AVERSION_OPTS (~75 foods); prompt RESPECTS aversions and substitutes ancestrally-equivalent alternatives, acknowledges in Food Covenant

---

## SESSION 23 — INVESTOR-GRADE FORM REBUILD (May 3 2026)

### SmartTypeahead component (new primitive)
- [x] **SmartTypeahead module** — single + multi modes, chip rendering with × remove, keyboard nav (↓↑ Enter Esc Backspace), free-text optional, alphabetical sort with sortKey override, full-width control, gold focus ring, red `st-invalid` border, smooth animation. Replaces native HTML5 `<datalist>` entirely
- [x] **TYPEAHEAD_FIELDS array** drives fillForm/clearForm so profile-restore + form-clear work with chip rendering

### Field conversions to typeahead
- [x] **Nationality** — single, 136 countries, alphabetical by country name (sortKey strips flag emoji), flag-emoji prefix preserved in display + value
- [x] **Ethnicity / Mother / Father / Grandparents Ancestry** — single, 246-option curated lineage list, allow free-text. **Native American truncation bug FIXED** — Cherokee/Lakota/Navajo/Apache/Hopi/Mohawk/Iroquois/Sioux/Ojibwe/Cree/Pueblo/Inuit/Aleut/Yupik all visible
- [x] **Food Intolerances** — multi chip mode, 32 options + free-text. Was single-line that overwrote on second selection
- [x] **Fitness & Body Goals** — multi chip mode, 30 options + free-text
- [x] **Spiritual Practice** — multi chip mode, 30 options + free-text

### Validator + decode ritual
- [x] **Mandatory-field validator** — 38-field check, conditional rules (Menstrual if Female, Children if "yes", Hermetic exactly 3, HD all four), hard-blocks generateProtocol, toast names field, jumps to step, scrolls + flags red, auto-clears on input
- [x] **Toast warn-style** — auto-detects "Missing field"/"Please"/"failed" → red ⚠
- [x] **10-second branded reveal** — phases 0-7s, countdown 7→3, 8→2, 9→1, 10→DECODED → fade → mount streamBody with buffered content → continue live stream
- [x] **Stream-buffer logic** — `tryReveal()` checks both 10s AND content-available
- [x] **Browser-verified timing**: phases rotate cleanly, countdown numbers appear at exact seconds, reveal at 10s with 211 chars buffered

### Smaller fixes
- [x] **Foundations chips** — removed "Born vaginally" + "Breastfed 12+ months" (implied by inverse)
- [x] **Pioneer Frequency hint** — bracket text 11px → 9px (swatch unchanged)
- [x] **HD copy fix #1** — removed "regardless"
- [x] **HD copy fix #2** — deleted "Never guess your type" sentence
- [x] **Predictive text** explicit on Health, Body Notes, Story textareas

### Ancestral Warrior Wisdom dashboard card (Jeffrey's mid-session directive)
- [x] **15 wisdoms** spanning warrior cultures: Samurai/Kaizen, Tibetan/Tonglen, Lakota/Mitákuye Oyásʼiŋ, Spartan/Molṑn Labé, Viking/Wyrd, Zulu/Ubuntu, Maasai/Enkai, Cherokee/Two Wolves, Stoic/Memento Mori, Stoic/Amor Fati, Maori/Mana, Yupik/Yua, Druid/Awen, Iroquois/Seventh Generation, Sufi/Fana
- [x] **Day-of-year deterministic rotation** — same wisdom all day, changes at midnight
- [x] **Browse prev/next arrows** + ⚡ Share button (clipboard with attribution)
- [x] **Wired into buildDashboard()** — renders on every dashboard load

---

## CARRIED OVER FROM SESSION 22 (now resolved)

- [x] Mandatory-field validator — done in Session 23
- [x] Pioneer Frequency hint shrink — done in Session 23 (clarified: hint text not swatch)

---

## SESSION 22 — NEW FEATURES (May 2 2026)

- [x] **Spirit Animal field** — Step 4, free-text + 61-species datalist, dashboard chip, dedicated Pillar 9 subsection in protocol prompt
- [x] **Nationality field** — Step 1, 124-option flag-emoji select, dashboard `bp-nation` chip, new `country-flame-card` on dashboard with `COUNTRY_HOOKS` map (123 countries) + ⚡ Share button, dedicated YOUR NATIONAL FLAME subsection in protocol prompt
- [x] **HD restructure** — Q1-Q4 always visible regardless of verified reading; verified-reading dropdown moved beneath as supplementary; protocol prompt updated so verified Type is PRIMARY when present and Q1-Q4 weave in as colour for daily expression
- [x] **Birth Time UX fix** — replaced single native time picker with split HH | MM auto-advance fields matching DOB pattern. New `timeInput()` + `syncBirthTime()` JS
- [x] **Word autocomplete** — removed `autocorrect="off"` from `flife`, `fmorning`, `fspirit`, `fintolerances` so Safari predictive text works
- [x] **Children gender** — "Non-binary" option swapped to "Other"
- [x] **Pioneer Frequency hint** — "(what colour resonates most with you?)" added to section label
- [x] **Top wizard chrome compaction** — header padding, IHT mark margin, wizard progress spacing, step circles size, step caption tightened (full vertical compression of form top)
- [x] **Threshold / doorway page redesign** — top no longer cut off (padding rebalanced, justify flex-start), 2 body paragraphs merged → 1 wider tighter paragraph, mid-decree merged into main, hero/lam compressed, animation delays tightened, NEW `.threshold-realai` brand mark top-right (gold ghosted)

---

## SESSION 21c — OPTIMIZATION PASS (May 1 2026)

- [x] Smoking & Vaping: 8 options → 5
- [x] Stress Level: select → slider (consistency with Sleep/Libido)
- [x] HD verified-reading: hides Q1-Q4 diagnostics when populated
- [x] Activity + Training: kept separate (distinct protocol signals — documented)
- [x] dl-routine option strings shortened

**Open carryover (test tomorrow):**
- [ ] End-to-end live API generation test on Paris Antares profile — confirm all new fields (city typeahead, Foundations, body_notes, phone_night, menstrual, stress slider, signal, element, hermetic 3-multi, HD verified-reading-hides-diagnostics) flow through to protocol generation correctly

---

## SESSION 21b — GAP CLOSURE + TRIM (May 1 2026)

**Gaps closed:**
- [x] Birth city typeahead (`dl-cities`, 121 options) — wired to `fbirth`
- [x] lawoftime.org removed from dashboard "Today's Galactic Activation" card (was only removed from form previously)
- [x] Health Scale slider removed (low-signal redundancy with Body Signal + Health Conditions + paired sliders)

**Form trims:**
- [x] Foundations intro paragraph tightened
- [x] Sleep Duration option labels cleaned (descriptors stripped)
- [x] `WIZ_CAPTIONS` Steps 2/3/4 corrected to match current section content

**Optimization candidates (NOT executed — flagged for next session):**
- [ ] Smoking & Vaping select: collapse 8 options → 5 (None / Smoke / Vape / Both / Quitting)
- [ ] Stress Level: convert select-with-buckets → slider for visual consistency with Sleep + Libido
- [ ] Verified-reading HD dropdown: when selected, hide the 4 diagnostic radios (single signal vs 5 questions)
- [ ] Activity Level + Training Style: consider fusing into one field (sedentary baseline + weekly mode)
- [ ] `dl-routine` autocomplete options: shorten — current strings are too long for inline typeahead UX

**Open carryovers from Session 21:**
- [ ] Live API generation test of all 6 new fields (Foundations, body_notes, phone_night, menstrual, signal, element) end-to-end
- [ ] Hex cluster polish (Session 20 carryover)
- [ ] Decoder loading state verification (Session 20 carryover)
- [ ] Dynamic suburb datalist (currently static 32-city list)

---

# NEW FEATURES (Session May 1 2026 — Session 21)

## Pass A — Threshold Page (Step 0) + IHT Branding
- ✅ **Cinematic Threshold ritual screen** — full-viewport doorway page renders before the wizard. Sequence: Initialising Decoder eyebrow → animated Λ pulse → "This is the doorway. Step through." whisper → "You are the technology." Cinzel hero → body copy → mid-decree "Speak as if your ancestors are listening. They are." → main decree "The blueprint is already encoded within you. We are simply reading it back." → "I Am Ready — Begin Decoding" button → "Cross the threshold. The remembering begins." sub
- ✅ **`position:fixed; z-index:200`** so threshold covers env-nav (z:100) — clean doorway takeover, no layered chrome
- ✅ **Session-based dismissal** via `sessionStorage('iht-threshold-crossed')` so refresh doesn't re-show; auto-skips if form already populated
- ✅ **IHT institutional marks** (Orbitron caps + cyan dot) added to: form panel header (replaces old BLUEPRINT INSTRUCTION block), decoder loading state, download cover, print cover

## Pass B — Tab/Section Polish, HD/Galactic/Hermetic Redesigns
- ✅ **"Your Blueprint" → "Your Design"** across `wlabel-4`, Step 3 Next button, WIZ_CAPTIONS[4] (dashboard `Your Blueprint is Decoded` card title intentionally NOT renamed — that's the generated document, not the questionnaire tab)
- ✅ **Spiritual Practice down-stack** — moved out of `f-grid` with Life Goals → full-width row of its own
- ✅ **Anything Else split** — `fextra` (Step 3, "Your Story") for personal/profound/sacred context · new `fextra-health` (Step 2, "Body Notes") for supplements/medications/diagnoses
- ✅ **HD intro reframed** to lead with gold "Already have a verified reading?" callout above the 4-question diagnostic
- ✅ **HD Q2 differentiation fix** — option 1 (Sacral gut) and option 3 (Splenic) were too similar. Option 3 rewritten: *"A spontaneous warning — my body senses danger or rightness before logic catches up (a flash, hairs up, a hit)"*
- ✅ **Galactic Signature redesign** — replaced editable input with two read-only display cards (Solar Seal + Galactic Tone) in a 2-col grid, auto-populated from DOB. Removed `lawoftime.org` URL. Empty-state placeholder shown until DOB complete. Hidden `fgalactic` retained for prompt
- ✅ **Hermetic 3-chip multi-select** — single `<select>` → 7 chips with cap-at-3 logic, counter `(N / 3 selected)`, `.locked` styling for unselected when cap reached. `buildHermeticCard` + `bp-hermetic-val` updated to handle comma-list
- ✅ **Pioneer Frequency hint** — "Choose the colour you resonate with — your visible frequency signature"

## Pass C — Typeahead + Auto-Advance
- ✅ **7 shared HTML5 datalists** at end of Step 1: `dl-ancestry` (146 options), `dl-occupations` (50), `dl-intolerances` (26), `dl-suburbs` (32), `dl-routine` (9), `dl-life` (12), `dl-spirit` (15)
- ✅ **`list=` wired** onto `feth`, `feth-mom`, `feth-dad`, `feth-region` (shared `dl-ancestry`), `focc`, `floc`, `fintolerances`, `flife`, `fmorning`, `fspirit`
- ✅ **Bio auto-advance** — `fh` (height) and `fw` (weight) became `type="number"` with `bioAdvance(srcId, nextId, minLen)` — 3 chars → focus jumps to next field (height→weight→activity)

## Pass D — 5 New Questions (every one earns its slot)
- ✅ **Foundations** (Step 1) — 15-chip multi-select on early-life imprints (caesarean/vaginal birth, breastfed status, antibiotics, vaccines, mercury fillings, metal implants, root canals, childhood gut/skin/allergies, raised outdoors / on animal foods, significant childhood trauma)
- ✅ **Phone at Night** (Step 2) — single select, 6 options from "airplane mode + phone in another room" → "under pillow / on body all night"
- ✅ **Menstrual Cycle** (Step 2) — conditional select that only appears when Gender = Female. 7 options. Toggled via `onGenderChangeMenstrual()` hook
- ✅ **Body's Loudest Signal** (Step 3) — 10-chip single-select (exhaustion, anxiety, numbness, bloat, pain, weakness, grief, restlessness, hunger, ready)
- ✅ **Sacred Element** (Step 4) — 5-chip glyph row (Earth ⛰ / Water ≋ / Fire △ / Air ⌇ / Ether ✺) with sub-labels
- ✅ **All 5 fields wired** through getFormData / fillForm / clearForm / protocol prompt builder. New CSS: `.found-chip`, `.signal-chip`, `.elem-chip`. New JS: `toggleFound`, `toggleSignal`, `toggleElement`, `onGenderChangeMenstrual`

# OPEN ITEMS — verify / address next session

- [ ] **Live API protocol generation with new fields** — needs a real generation run to confirm Claude consumes `foundations / phoneNight / menstrual / signal / element` and weaves them in correctly (Body Signal as opening acknowledgement, Sacred Element in spiritual practice + naming, Menstrual cycle-aware female protocol, Foundations in ancestral root-cause analysis)
- [ ] **Suburb datalist (`dl-suburbs`)** — currently a 32-suburb curated mini-list (CT/JHB/London/NY/LA/Sydney/Paris/Berlin/Athens/Rome). Could later be made dynamic per-country via Open-Meteo geocoding if Jeffrey wants it
- [ ] **Hex cluster design polish** (carryover Session 20) — still on the deck, deferred for this form-pass
- [ ] **Decoder loading state Λ glitch + scanline overlay** (carryover Session 20) — needs live API call to verify mid-generation render

---

# NEW FEATURES (Session Apr 30 2026 — Session 20)

## Bug fixes (live test with Danya)
- ✅ **`renderMudra()` null guard** — was throwing 4× `TypeError: Cannot set properties of null` per `buildDashboard()` because `mudra-tradition-label` element doesn't exist. Wrapped all 5 element setters in a `setText(id,val)` existence-check helper (~line 9636)
- ✅ **Gene Keys shadow question relocation** — `fgk-shadow` ("Under real pressure...") moved from Step 3 (Your Life) into Step 4 Gene Keys section at top, AFTER Human Design and Hermetic Resonance. Fixes broken conceptual flow — Shadow→Gift→Siddhi vocabulary belongs with Gene Keys. Label clarified to name the Gene Keys context inline.
- ✅ **Smoking/vaping silent data drop** — `getFormData()` was missing the `smoking` field even though the merged `fsmoking` dropdown exists, restore map references it, and the protocol prompt reads `data.smoking`. Pioneer answers were being lost between form and protocol. Added.
- ✅ **`clearForm()` empty-state HTML stale** — Clear button was overwriting result panel with pre-Session-19 ⬡ + "REAL AI" branding (no Λ, no wordmark, no "You are the technology" footer). Replaced with the full RealΛI lockup so Clear → reset shows the new branding.

## Empty result-state hex cluster
- ✅ **7-hex rosette as new hero visual** — 6 outer hexes in violet/gold/blue/magenta/amber/emerald around a cyan core hex containing white Λ glyph. 160×160 SVG, exact pointy-top honeycomb geometry (r=20, neighbours at sqrt(3)·r). Mirrored into both the source HTML default empty state AND `clearForm()`'s reset HTML.
- ✅ **CSS animations** — `@keyframes hexPulse` (opacity 0.55→1, 4.2s loop) staggered 0.5s across the 6 outer hexes, `@keyframes hexCorePulse` for cyan core. Drop-shadow filter on cluster + bright stroke per hex for tech-signal feel.

# OPEN ITEMS — verify / address next session

- [ ] **"Your Blueprint →" Step 3 Next button label is misleading** — sounds like clicking generates the Blueprint, when actually it just goes to Step 4 with more questions. Rename to something less confusing (TBD — "Continue →" / "Next: Your Blueprint →" / "Decode Inputs →" — explore copy options).
- [ ] **Hex cluster — design polish** — current 7-hex rosette reads as "colourful beehive" per Jeffrey. Needs to feel more slick and modern. Options to explore: single hex with multi-stop conic gradient stroke, asymmetric composition with depth/parallax, neon-edge inner glow, animated trace-line build-in. Keep multi-colour intent, lose honeycomb literalism.
- [ ] **Glitch + optimisation pass on wizard form, protocol output, dashboard** — Tomorrow. Specific items Jeffrey will flag from Danya's run: structural/layout issues across the platform.
- [ ] **Design phase strategy decision** — After remaining glitch fixes, evaluate whether to take design phase through Claude Design or another tool to reach slick world-class polish.

---

# NEW FEATURES (Session Apr 30 2026 — Session 19)

## RealΛI Brand System — Two-Tier Mark
- ✅ **Bare Λ icon mark** — geometric ~65° apex, uniform monoline, square caps, no crossbar — used for favicon (white on black 32×32), Pioneer Card top-left corner, ANCESTRA chat avatar, Decoder loading state core, form intro hero icon
- ✅ **RealΛI wordmark** — Cinzel uppercase 3.5px tracking, Λ replaces "A" between "Real" and "I", cyan accent on Λ + final I — used in nav, result-header top-right, Blueprint cover (print + download), form intro brand block
- ✅ **CSS framework** — `.lam-icon`, `.lam-glyph` (inline SVG glyph for wordmark embedding), `.brand-wordmark`, `.brand-wordmark-block`, `@keyframes lamGlitch` (RGB channel split → cyan glow resolution, 0.55s once-on-mount), `.lam-glitch-on-load`, `.scan-overlay` + `@keyframes scanLines` (1.6s linear cyan scanline pattern for AI processing states)
- ✅ **`drawLambdaMark()` canvas helper** — geometric Λ with stroke + square caps + miter joins for canvas-based marks (Pioneer Card)

## Brand placements (Session 19)
- ✅ **Top nav rebrand** — bare Λ icon + RealΛI wordmark + "Ancestral Intelligence Protocol" italic tagline (Sovereign Glyph reserved for content seals only)
- ✅ **Page title** — "RealΛI — You are the technology"
- ✅ **Inline SVG favicon** — bare Λ on pure black 32×32, white stroke
- ✅ **apple-mobile-web-app-title** — "RealΛI"
- ✅ **`<meta name="description">`** — viral hook copy for SEO/social
- ✅ **Form intro hero panel** — Λ icon + RealΛI wordmark with `lam-glitch-on-load` animation + Cinzel 20px H1 "You are the technology." + radial cyan ambient glow
- ✅ **Decoder loading state** — replaced spinning ⬡ with 64px cyan Λ + `decodeLamPulse` glitch animation, `.scan-overlay` applied to `.decode-ritual`, eyebrow "REALΛI · DECODER ENGINE"
- ✅ **Blueprint cover (print + download)** — RealΛI wordmark beneath gold Sovereign Glyph seal, tagline updated to "You are the technology."
- ✅ **Pioneer Card** — `drawLambdaMark()` at (32, 32) top-left, "REALΛI · ANCESTRAL INTELLIGENCE" eyebrow, Sovereign Glyph remains gold seal at top-right
- ✅ **ANCESTRA chat avatar** — white Λ SVG on existing purple→cyan gradient, status "● Online — Powered by RealΛI"
- ✅ **Result panel header** — top-right RealΛI wordmark with cyan inline Λ + I (replaces "REAL AI" text)
- ✅ **Result panel empty state** — 44px cyan Λ SVG + RealΛI wordmark eyebrow + "You are the technology." italic gold footer
- ✅ **Dashboard "Good Morning, Pioneer" card** — Λ icon prepended to title, "powered by RealΛI" added to subtitle

## Sub-streak strip restructure (carried over from Session 18)
- ✅ **`.streak-hero` 2-column grid** — master streak number + label on left (with right-side dashed divider) | 5 sub-streak chips inline on right (Sunrise/Training/Voice/Nourish/Earth)
- ✅ **Removed standalone `.streak-stack` block** — reduces card height ~80px
- ✅ **Mobile breakpoint** stacks columns vertically with horizontal master row

# OPEN ITEMS — verify next session

- [ ] **Empty-state hex cluster — design polish** — current 7-hex rosette (violet/gold/blue/magenta/amber/emerald around cyan core with Λ) reads as a "colourful beehive" per Jeffrey. Needs to feel more slick and modern. Options to explore: single hexagon with multi-stop conic gradient stroke, asymmetric hex composition with depth/parallax, neon-edge hexagon w/ inner glow, animated trace-line build-in. Keep the multi-colour intent, lose the honeycomb literalism.
- [ ] **Decoder loading state Λ glitch** — only visible during actual API call. Run live generation to confirm pulse + scanline render correctly.
- [ ] **Blueprint print PDF cover** — print/download flow not exercised post-rebrand. Test wordmark + tagline render correctly in browser print dialog.
- [ ] **Form intro hero glitch animation** — verify `lamGlitch` plays exactly once on first form load (not loop).
- [ ] **Cape Town food sourcing hardwire** — added Session 19 early. Needs live test with Cape Town-located pioneer to verify Eggcellent / All About Sheep directives appear in food supply section.
- [ ] **Today's Ritual unified panel + day-of-protocol hero embedding** — CSS/HTML done, browser-verify pending.
- [ ] **Live pioneer test with today's pioneer** — deferred from Session 18, still pending.

---

# NEW FEATURES (Session Apr 28 2026 — Session 17)

## Tier 1 Bug Fixes
- ✅ **Removed dead form refs** — `feth-lang`, `fvaping` (collectFormData), `fopen` cleanup
- ✅ **Wizard step validation** — `nextStep()` now toasts + blocks for missing required fields on steps 1–3
- ✅ **`flibido` reset in clearForm** — slider returns to default 8 on profile clear
- ✅ **ANCESTRA chat persistence** — last 40 messages survive page reload via `window.storage` `anc-history`
- ✅ **ANCESTRA voice cancel** — speechSynthesis cancelled on send and on chat clear
- ✅ **ANCESTRA double-send debounce** — `_ancSending` flag + button disable prevents duplicate API calls
- ✅ **Streak race condition** — `window._streakIncrementedDate` synchronous flag prevents double-increment from concurrent `toggleItem` calls

## Tier 2A Visual & Feel Polish
- ✅ **Wizard polish** — numbered circle progress + animated fill + cursive italic step caption + slide-in animation + gold focus glow on inputs
- ✅ **Blueprint typography** — drop-caps on first paragraph of each section, auto-highlighted canon anchors ("300,000 years", "OMAD"), section ornaments from `---`, decree pull-quote treatment, mobile pass at ≤720px
- ✅ **Protocol rendering refactor** — `renderProtocolTable()` now emits `<table class="proto-tbl">` with sticky day column + sticky head + zebra rows + hover highlight + mobile reflow

## Tier 2B Daily-Retention Engine
- ✅ **Day-of-Protocol hero** — top-of-dashboard card showing "Day N" with phase (Foundations/Activation/Deepening/Sovereign Threshold/Pioneer Path/Warrior Forging/Sovereign Living), time-aware greeting, milestone-aware meta pills
- ✅ **Today's Ritual hero** — replaces static today-glance, dynamically rendered from `trackerItems` + completion state, SVG progress ring, active phase highlight by current hour, click any item to toggle
- ✅ **Multi-Streak (Discipline Stack)** — 5 sub-streaks (Sunrise · Training · Voice Rite · Nourish · Earth) with per-key date guard and stale-reset logic
- ✅ **Activation Heatmap** — 12-week (84-day) grid in Journey Log, 5 colour levels, click cell to jump to that day, footer stats (perfect days · active days · avg activation)
- ✅ **Celebration moments** — `celebrate()` function with 90-piece CSS confetti burst + Web Audio C-major triad chime + blurred overlay; triggers on perfect day, master streak milestones (7/14/21/30/60/90/100), sub-streak milestones (7/21/30/60/90)

# OPEN BUGS (unverified — test next session)

- [ ] **Live wizard test** — full 4-step flow with new circle progress animation and step caption updates
- [ ] **New `.proto-tbl` styling** — only renders for fresh meal/training plan generations; old cached HTML still has inline styles. Regenerate to confirm.
- [ ] **Celebration overlay** — chime AudioContext is fine since trigger is a user click; verify confetti renders at proper z-index above overlay
- [ ] **Heatmap data** — first cell will only fill from today forward (no historical `tracker-day-` snapshots before Session 17)
- [ ] **Drop-caps + canon anchors** — inspect on a freshly generated Blueprint

---

# NEW FEATURES (Session Apr 27 2026 — Session 16)

- ✅ **Multi-step wizard form** — Intake form rebuilt as 4-step wizard (Who You Are / Your Body / Your Life / Your Blueprint). Progress bar + step labels + Next/Back navigation. Generate button in Step 4. `goToStep()`, `nextStep()`, `prevStep()` JS functions. Step 1 requires name + DOB to proceed.
- ✅ **Heritage Languages removed** — Field removed from Pioneer Identity. Grandparents Region made full-width.
- ✅ **Smoking + Vaping merged** — Single "Smoking & Vaping" dropdown replaces two separate fields. 8 combined options.
- ✅ **Notes fields merged** — Additional Notes (fextra) and Anything Else (fopen) merged into one "Anything Else" textarea at end of Step 3. Uses fextra id for backward compatibility.
- ✅ **Hermetic labels shortened** — All 7 principles reformatted to "Name — 3-word essence" format.
- ✅ **Human Design reframed** — 4 diagnostic questions now primary/first. Official reading dropdown secondary, below separator. Removes gatekeeping framing.

# OPEN BUGS (unverified — test next session)

- [ ] **Wizard navigation** — Not yet browser-tested. Verify Next/Back, progress bar states, Step 1 validation gate, goToStep(1) on clear/load.
- [ ] **Protocol generation from Step 4** — Verify Generate button fires correctly inside wizard-nav flex container.

---

# NEW FEATURES (Session Apr 26 2026 — Session 14)

- ✅ **ANCESTRA double message fixed** — After streaming completed, code removed the streaming element and called `addMsg()` again with identical content — producing duplicate. Fixed: streaming element kept in place by stripping 'typing' id only. `addMsg()` call removed entirely.
- ✅ **Meditation voice fixed (Safari)** — `startMedPhase()` used inline `speechSynthesis.getVoices()` which returns empty array synchronously in Safari. Replaced with `sharedFemaleVoice` system — consistent with all other voice calls.
- ✅ **Voice Rite AudioContext fixed (Safari)** — Root cause identified after 3 consecutive test failures: `AudioContext` was created after two `await` calls (`storage.get` + `getUserMedia`), outside Safari's synchronous user gesture requirement. Fixed: AudioContext creation moved to the very first line of `startVoiceRite()`, before any awaits. `.resume()` added for suspended-state handling.
- ✅ **ANCESTRA voice Safari pre-warm** — Safari requires the first `speechSynthesis.speak()` call to occur within a synchronous user gesture. Added a silent warm-up utterance (`volume:0`) fired synchronously when pioneer clicks the voice toggle button — unlocks the speech gate before any async response arrives.
- ✅ **Protocol truncation — all secondary max_tokens raised** — Multiple protocol calls were cutting off before completion. Fixed: Meal plan 1800→3500, Training plan 1000→2000, Mindset/Consciousness 2000→4000, Sleep protocol 1400→3000, Sovereign Schedule 900→1800, Hormone protocol 3500→6000.
- ✅ **Gene Keys — form fields added** — Birth time (optional, after birth city), shadow pattern question (8 options, end of Life/Goals/Spirit section), Gene Keys section (Life's Work key + Venus key, between Hermetic and Pioneer Frequency). All 4 fields wired into data collection and `fillForm()` restore map.
- ✅ **Gene Keys — protocol integration** — Gene Keys data line added to protocol prompt context. Pillar 9 instruction block added: Claude names the Life's Work key (calculates if not provided), names Shadow and Gift, writes personalised contemplation practice directly to pioneer.
- ✅ **Gene Keys — ANCESTRA integration** — Shadow pattern + key numbers injected into ANCESTRA system prompt. ANCESTRA now gently names the shadow when pioneer describes struggle and offers the Gift as the transmutation — naturally, as a friend who knows them deeply.

---

# OPEN BUGS (unverified — test next session)

- [ ] **Voice Rite audio** — AudioContext fix applied. Needs live Safari test to confirm sound now plays. Three prior tests had no audio.
- [ ] **ANCESTRA voice** — Pre-warm fix applied. Needs live Safari test to confirm voice speaks after streaming response.
- [ ] **Meditation voice** — sharedFemaleVoice fix applied. Needs live Safari test to confirm guidance is spoken.
- [ ] **Sunrise/sunset display** — Code analysis shows correct implementation. Needs live test to confirm `pioneerData.location` is populated and reaching `loadSunTimesCard()` correctly.
- [ ] **Gene Keys protocol output** — New Pillar 9 instruction added. Needs full test run to verify key is named, shadow/gift written, contemplation practice appears in Blueprint.
- [ ] **Quest/Quiz/Mantra — confirm working** — Code analysis shows all logic is correct. User reported "shows nothing" in Session 11 — likely fresh browser with no pioneer data. Verify with data loaded and browser console open.
- [ ] **Voice Rite 7-step flow** — Not tested in live browser. Verify all 7 steps render correctly, text boxes show at idx 3/5/6, XP awards fire.
- [ ] **fmt() fix** — Verify `**These compounds do not` no longer appears as raw markdown in hormone protocol output.

---

# NEW FEATURES (Session Apr 25 2026)

- ✅ **fmt() orphaned `**` cleanup** — Added `t=t.replace(/\*\*/g,'')` after bold/italic conversion. Fixes testosterone herbs glitch: AI responses truncated mid-bold marker no longer render raw `**` in protocol output.
- ✅ **Ancestral Voice Rite — extended to 7 steps** — Added Step 3 (Ancestral Singing, 90s timed) and Step 6 (Lineage Invocation, manual). `getVrAncestryInvocationText()` personalises the invocation with pioneer ethnicity + warrior lineage from protocol. `showVrStep()` idx references updated (Decree → idx 3, Ancestry → idx 5, Declaration → idx 6). Card subtitle + start screen updated.
- ✅ **Nose to Tail — full website section** — New tab + `isp-nose-to-tail` section in index.html. Covers: 300k years of whole-animal eating, Like Supports Like, organ profiles (Liver/Heart/Kidney/Brain/Marrow), IHT protocol (organs 3-4x/wk, daily ruminant, weekly marrow/broth).
- ✅ **Plant Defence Chemicals — full website section** — New tab + `isp-plant-defence` section in index.html. Covers: plant self-defence biology, seed concentration hierarchy, 8 toxin classes (oxalates, lectins, phytates, goitrogens, solanine, salicylates, phytoestrogens, thiols/histamines), the seed insight, animal foods superiority.

---

# OPEN BUGS (unverified — test next session)

- [ ] **Quest/Quiz/Mantra — confirm working** — Code analysis shows all logic is correct. User reported "shows nothing" in Session 11 — likely fresh browser with no pioneer data. Verify with data loaded and browser console open.
- [ ] **Voice Rite 7-step flow** — Not tested in live browser. Verify all 7 steps render correctly, text boxes show at idx 3/5/6, XP awards fire.
- [ ] **fmt() fix** — Verify `**These compounds do not` no longer appears as raw markdown in hormone protocol output.

---

# NEW FEATURES (Session Apr 24 2026)

- ✅ **Protein multiplier — highly active male corrected** — Base multiplier and cap raised from 1.7 → 1.8g/kg for non-muscle, non-loss, highly active males. Paris Antares (76kg, Highly Active, maintenance) was showing 1.6g/kg — now correctly shows 1.8g/kg. PROTOCOL-RULES.md updated to match.
- ✅ **Pillar 1 chronotype override** — New WAKE WITH SUNRISE bullet added at the top of the Pillar 1 protocol. ALL pioneers must rise at/within 30 minutes of sunrise regardless of stated chronotype. Reasoning: chronotype is a modern artefact of artificial light — no ancestor slept past sunrise. First light codes every hormonal cascade and decision-making quality for the next 24 hours. Applies to all chronotypes including night owls.
- ✅ **Pillar 6 AM cortisol training reasoning** — Fasted AM training now explicitly explained as aligned with the natural cortisol peak (6–9AM). PM heavy training is framed as counterproductive — cortisol declining + melatonin rising = disrupted sleep architecture and blunted anabolic response. PM sessions: chill movement, walking, mobility only. Daily structure spelled out: train → then eat (both sessions).
- ✅ **Organ meat rule — once per day** — New NON-NEGOTIABLE rule injected into Layer 5 of the meal plan prompt: organ meats appear in ONE meal per day maximum, never in both AM Primer and PM Anchor on the same day. If organs at AM → PM must be muscle meat, eggs, or fish. If organs at PM → AM must be muscle meat, eggs, or fish. Max 3–4 days/week.
- ✅ **Sunrise/sunset — Safari hardcoded city fallback** — `loadSunTimesCard()` now has a built-in lookup table of 25 major cities (Cape Town, Athens, London, Dubai, etc.) with exact coordinates. Cities are matched before any fetch call — instant resolution in Safari with no network needed. Open-Meteo API still called as fallback for unknown cities.
- ✅ **Starseed/Warrior/HD extraction — broadened patterns** — All three Pioneer Blueprint card stats now use wider regex patterns. Starseed: now matches `STARSEED ACTIVATION`, `STARSEED ORIGIN`, `YOUR STARSEED`, and falls back to detecting known origin names (Pleiadian, Sirian, Arcturian, Lyran, Andromedan, Orion). Warrior: matches any format + falls back to detecting known warrior cultures by name (Spartan, Viking, Zulu, Maasai, Samurai, Celtic…). HD: matches `YOUR HUMAN DESIGN` and `HUMAN DESIGN:` + falls back to detecting type names (Generator, Projector, Manifestor, Reflector).

---

# NEW FEATURES (Session Apr 23 2026)

- ✅ **Galactic Signature — Tzolkin/Dreamspell integration** — Full 260-day sacred calendar calculator built in. `calcGalacticSignature(dob)` computes Kin number (reference: July 26 2023 = Kin 1), Solar Seal (20), and Galactic Tone (13). Auto-calculates from DOB field, displays in form as `#galactic-auto` preview. Stored in profile as `galactic`. Shows as `✵ Galactic` stat in Pioneer Blueprint card. Injected into Protocol Pillar 9 before DMT TRUTH to weave seal archetype and tone power into SOUL MISSION and STARSEED ACTIVATION. Verify link to lawoftime.org shown but not required.
- ✅ **HD chart extraction fix** — `l.length<250` limit in `buildDashboard()` HD extraction regex was cutting off full HD lines (400–600 chars). Raised to `l.length<800` in both primary and fallback passes. Type-only display: splits on ` — ` to show clean type label only (e.g. "Manifesting Generator"). Henkus's dashboard now shows HD card.
- ✅ **HD guessing prevention** — Form dropdown label updated: "only if confirmed by an official reading". Default option: "Not confirmed — I'll answer the questions below". Note added: "Never guess your type — a wrong type produces a wrong protocol." Prevents incorrect protocol generation from guessed HD types.
- ✅ **Meditation voice guidance** — Web Speech API wired into `startMedPhase()`. Speaks phase guidance text with calm delivery (`rate:0.82`, `pitch:0.95`). Voice selection: Samantha → Karen → Moira → female English → any English. `speechSynthesis.cancel()` added to `completeMeditation()` and `endMeditation()`. Pioneer can meditate with eyes closed.
- ✅ **Mantra fallback** — When API returns 4xx/429 error, `d.content` is undefined and 3-line parse fails silently. Added `else` block: renders personalised fallback mantra using pioneer name: "You are powerful beyond measure." / "300,000 years of ancestral strength." / "You are the technology — sovereign, ancestral, alive."
- ✅ **Quiz + Quests isolated execution** — Synchronous errors earlier in `buildDashboard()` were preventing `loadDailyQuiz()` and `loadQuests()` from being called. Both now wrapped in `setTimeout(0)` with try-catch — fully isolated from upstream errors.
- ✅ **Sunrise/sunset immediate load** — Previously: lat/lon check failed (not stored), then waited up to 5s for geolocation before geocoding. Fixed: `geocodeAndApply()` fires immediately; geolocation runs in parallel as a faster override if permission granted. Sunrise/sunset now shows on load without any wait.
- ✅ **30-Day Integration Path card redesign** — Card was invisible (white `.d-card` background + white-text dark-themed content). Now: dark gradient background (`#060d18 → #0a1520 → #060e12`), teal glow border, new header with teal eyebrow + white Cinzel title + faded subtitle. Reset button now red and visible. "YOUR 30-DAY PATH" label upgraded to teal. All inactive states (dots, phase headers, day rows) bumped up to readable contrast levels.

---

# NEW FEATURES (Session Apr 22 2026)

- ✅ **Protocol sovereignty/hero truth** — Pillar 7 INDESTRUCTIBLE MINDSET section now includes: no doctor, politician, lawyer, or authority figure is coming to save you. The hero/saviour complex is the deepest trap. You are the hero. You can only forge your sovereignty yourself. Added as final 2 sentences in the 5-sentence INDESTRUCTIBLE MINDSET block.
- ✅ **Metabolic flexibility** — NUTRITION & TRAINING SNAPSHOT now has 5 sentences (was 4). Phase 1: fat adaptation, no calorie counting. Once insulin-sensitive (3–6 months): reintroduce quality carbs post-training. Goal: metabolic flexibility — ancestral metabolic baseline. Feeds into Monthly Evolution Protocol naturally.
- ✅ **Immune Modulating Protocol card** — New card in Protocols tab (`#immune-card`), above Monthly Evolution Protocol. 3-phase ancestral immune activation: Phase 1 (0–24h): Vitamin C whole food/liposomal, olive leaf, pelargonium, oregano oil, honey+ginger+turmeric+lemongrass, elderberry, cold shower, early sleep. Phase 2 (days 2–5): liver, colostrum, Wim Hof breathwork, sauna. Phase 3 (return): graduated training re-entry, gut restoration. ANCESTRA closing quote.
- ✅ **Ancestral Voice Rite card** — New dashboard card (`#voice-rite-card`). Dark campfire aesthetic, animated CSS flames (3 layers + core + glow, flicker keyframes). 5-step guided voice activation: Sacred Hum (60s) → Ancient Toning A-E-I-O-OM (60s) → Daily Decree (manual, from protocol) → Frequency Chant (60s, plays resonance Hz) → Power Declaration (manual, from protocol). Live mic waveform via AnalyserNode. Voice amplitude detection pulses campfire and shows "⟡ Voice Active — Vagus Nerve Engaged ⟡". 60 XP total (12 per step). Daily persistence. Dashboard Customise toggle included.
- ✅ **Voice Rite bug fixes** — 3 bugs fixed before testing: oscillator race condition in `stopVrAtmosphere()` (closure capture); "RITE AGAIN" dead loop (`force=true` param added); AudioContext leak (close + null on completion).
- ✅ **Protocol output visual overhaul** — h2: 13px → 15px, right-fading gradient. h3: 11px → 13px, teal dot prefix. h4: Inter → Cinzel. Body text colour richer. `◆ VIEW IN PROTOCOLS TAB` callout: full redesign — both-sides rounded, flex layout, readable dark text. `◆ DASHBOARD RITUAL` callout: `$1` bug fixed. `MESSAGE FROM ANCESTRA` h2: teal + `✦`. `WARRIORS CREED` h2: dark navy + `⚔`. `DAILY DECREE` h2: gold + `◈` + 16px. Table headers in Cinzel.
- ✅ **Dashboard cards polished** — `.d-card` box-shadow added. `.d-card-title` now Cinzel font + letter-spacing. `.d-card-sub` darkened to `--grey`. `.d-card-body` padding increased.

---

# NEW FEATURES (Session Apr 21 2026)

- ✅ **Ancestry form expanded** — 4 new optional fields: Mother's Ancestry (`#feth-mom`), Father's Ancestry (`#feth-dad`), Grandparents' Region/City (`#feth-region`), Heritage Languages (`#feth-lang`). All combined into `heritageStr` passed into 4 protocol prompt locations.
- ✅ **Silver Surfer avatar** — Canvas redesigned from 130×130 circle to 130×192 portrait. Full-body bezier humanoid figure with energy lines, glow effects, heart core, 12 power ring dots, pioneer resonance colour as aura tint.
- ✅ **Protein calculation fix** — Always uses actual body weight now. Devine ideal weight substitution removed. Mark (92kg) correctly gets ~184g daily protein at 2g/kg, not 90g.
- ✅ **Autocorrect properly set** — Pioneer Name, Alias, Location, Occupation, all ancestry fields have `autocorrect="off"`. Other text fields use browser defaults.
- ✅ **Wake time from actual sunrise** — `buildSovereignSchedule()` reads `#card-sunrise` DOM element; calculates pioneer wake time as: early bird = sunrise −35 min, standard = −15 min, night owl = at sunrise.
- ✅ **White basmati rice added** — Carb priority: butternut squash → pumpkin → carrots → white basmati rice (well-rinsed). Updated in 4 protocol prompt locations.
- ✅ **ANCESTRA life coaching scope** — ANCESTRA now explicitly handles relationship, marriage, family, love, emotions, career, and purpose questions with equal depth to health guidance.
- ✅ **Human Design type selector** — `<select id="fhd-type">` with 5 types above diagnostic questions. If pioneer selects their type, it feeds directly into Pillar 9 with strategy + authority. If blank, 4 diagnostic questions used.
- ✅ **30-Day Integration Path phase colours** — 5 phases: teal (Week 1), purple (Week 2), green (Week 3), gold (Week 4), silver (Days 29-30). Applied to dots, hero, phase accordions.
- ✅ **30-Day Integration Path interactive tasks** — Every day has 3 specific actionable tasks (checkboxes). Day auto-completes + awards 15 XP when all 3 tasks checked. Per-task state persisted as `iht_int_day_X_t_Y`.

---

# FIXED BUGS (Sessions Apr 14–18)

- ✅ **"Can't find variable: age"** — `age` was local to `calcProtein()` but used in `generateProtocol()` prompt. Fixed by declaring `age` separately in `generateProtocol()` after the `calcProtein()` call.
- ✅ **Protocol hanging indefinitely** — JS error before try-catch meant no error shown, no timeout fired. Fixed by wrapping entire `generateProtocol()` body in an outer try-catch that displays the error in the result area.
- ✅ **Protocol not completing (Warriors Creed cutoff)** — token budget exhausted by full meal plan and training tables in protocol. Fixed by moving both to Dashboard cards, replacing with 4-sentence NUTRITION & TRAINING SNAPSHOT.
- ✅ **Meal/training tables still appearing in protocol** — section heading `## 7-DAY SOVEREIGN MEAL PLAN` triggered Claude to generate full tables regardless of instructions. Fixed by renaming to `## NUTRITION & TRAINING SNAPSHOT` with explicit "DO NOT write a meal plan table" rule.
- ✅ **fmt() not applying Lora/Cinzel fonts** — paragraph text never wrapped in `<p>` tags so `.result-body p` CSS never applied. Fixed by splitting into blocks and wrapping plain text in `<p>` tags.
- ✅ **h2 headings smaller than body text** — headings were 11px vs body 14px. Fixed by bumping h2 to 13px Cinzel bold.
- ✅ **Old/invalid model name** — `claude-sonnet-4-20250514` was invalid. Updated to `claude-sonnet-4-6`.
- ✅ **Sunrise/sunset not showing on dashboard** — geolocation fallback just showed placeholder text. Fixed by adding Open-Meteo geocoding API call using pioneer's stored city name.

---

# API SPECIFICATION
## All Claude API Calls in the Platform

---

## 1. Protocol Generation
```javascript
fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {'Content-Type': 'application/json', 'x-api-key': key, 'anthropic-version': '2023-06-01', 'anthropic-dangerous-direct-browser-access': 'true'},
  signal: controller.signal,   // AbortController, 120s timeout
  body: JSON.stringify({
    model: 'claude-sonnet-4-6',
    max_tokens: 14000,
    stream: true,
    messages: [{role: 'user', content: prompt}]
  })
})
```
**When:** User clicks Generate Protocol
**Input:** ~2,000 token prompt with all pioneer data
**Output:** Full protocol text (all sections through MESSAGE FROM ANCESTRA)
**Time:** 30-60 seconds
**Error handling:** Outer try-catch displays error in result area. AbortController fires after 120s.

## 2. ANCESTRA Chat
```javascript
// max_tokens: 350 for standard responses
// System prompt includes:
//   - Pioneer identity data
//   - FOOD RULE: per eating style — carnivore = zero plant foods, never suggest lentils/rice/veg
//   - FOLLOW-UP QUESTIONS: 60-70% of responses end with one natural question
//   - HARD RULES: no emojis, no markdown, plain sentences only
//   - 10,000 chars of protocol (increased from 6,000 Apr 19 2026)
```
**When:** Pioneer sends message in ANCESTRA tab
**Input:** Full conversation history + system prompt
**Output:** ANCESTRA response (non-streaming)
**Food rule:** Injected per eating style at runtime — ensures ANCESTRA never recommends off-protocol foods (e.g. no lentils for carnivore/ancestral pioneers)

## 3. Daily Motivation Mantra
```javascript
// max_tokens: 120
// Prompt: "Create a powerful 3-line daily motivation mantra for [name]..."
// Returns: 3 lines separated by | or newlines
// Cached daily by date string
```

## 4. ANCESTRA Daily Message
```javascript
// max_tokens: 200
// Personalised morning message for the pioneer
// Cached daily
```

## 5. Weekly Check-in Response
```javascript
// max_tokens: 180
// ANCESTRA reviews their week and responds
```

## 6. AI Approved Scanner (PLANNED)
```javascript
// Sends base64 image to Claude Vision
// System: "You are the IHT Ancestral Intelligence scanner..."
// Returns: JSON {approved: boolean, reason: string, verdict: string}
// max_tokens: 150
```

---

# KNOWN BUGS & ISSUES
## Current State — April 2026

---

## CRITICAL

- [ ] **Journey Log does not auto-update** when items are saved from dashboard. Pioneer must manually switch tabs to see new entries. Fix: after each save, call `loadLogForDate()` if log view is active.

- [ ] **Weekly Protocol Plans card** — extraction may miss sections if protocol formatting varies. Needs more robust regex patterns.

## HIGH PRIORITY

- [ ] **Mantra 3-round system** — button onclick override works but needs testing across browsers.

- [ ] **DOB year field** — auto-advance may fire early on mobile keyboards. Needs mobile testing.

- [ ] **Profile load** — DOB 3-field input may not populate correctly from saved profile in different dob format.

- [ ] **Pillar detail extraction** — regex may fail if protocol uses slightly different section headers. Add fallback.

- [ ] **Warrior Lineage extraction** in Pioneer Blueprint card — needs testing with varied protocol outputs.

- [ ] **30-Day Integration Path** — `resetIntegrationPath()` uses `window.storage.set('iht_int_day_X', '0')` but `loadIntegrationPath` checks for `=== '1'` — a value of '0' vs missing may behave differently. Verify reset works correctly.

## MEDIUM PRIORITY

- [ ] **Pioneer Tribe feed** — shared storage may not work in all deployment environments.

- [ ] **Speak aloud (Warriors Creed + Manifestation)** — Web Speech API not available in all browsers. Need graceful fallback.

- [ ] **Download Protocol PDF** — opens HTML in browser, user must print. Could be improved with real PDF library.

- [ ] **Clear form** — colour picker may not fully reset on all browsers.

- [ ] **Avatar canvas** — may not render on some mobile browsers.

- [x] **Breath timer infinite loop** — Fixed Apr 19. Timer now stops after N rounds per mode (Box/478/Sigh: 5 rounds, Vagus: 3 rounds). Circle turns green on completion.
- [x] **Breath timer background tab** — Fixed. `visibilitychange` listener at line 5823 stops breath when tab hidden.

- [ ] **Dashboard meal plan/training cards** — currently shows "Generate your protocol to see..." placeholder. The actual meal plan generation from protocol extraction needs to be verified working end-to-end with a freshly generated protocol.

## LOW PRIORITY

- [ ] **Loading state** during protocol generation — currently shows spinner text. Could be improved.

- [ ] **ANCESTRA response** — sometimes too long. May need stricter system prompt.

- [ ] **Netlify timeout** — free tier times out at 10s. Protocol needs 30-60s. Direct client-side API call is current workaround.

- [x] **Hormetic challenge completion** — Fixed. Saves to `challenge-{date}` storage and displays in Journey Log Body section.

- [ ] **Streak increment** — should auto-increment when all 10 tracker items completed (tracker now has 10 items as of Apr 19).

---

# PIONEER TEST PROFILES
## For testing and development

---

## Jeff Tsoutsos (Founder)
- Name: Jeffrey Tangred Tsoutsos
- Gender: Male
- Blood Type: O+
- Eyes: Green
- Hair: Dark brown
- Ancestry: Greek / South African
- Location: Cape Town, South Africa
- Eating: Ancestral / Nose-to-tail
- Physique Goal: maintain
- Activity: Highly active — daily training
- Chronotype: Early bird

## Dania (Test Pioneer — Apr 2026)
- Completed a full protocol generation — protocol loved
- Feedback: protocol felt overwhelming due to volume of information and activations
- Resolution: 30-Day Integration Path added to dashboard to gently onboard new pioneers

## Ty (Test Pioneer 1)
- Gender: Male
- Age: 20
- Eating: Carnivore
- Location: Cape Town
- Note: DOB must calculate as 20 not 21

## Daniel (Test Pioneer 2)
- Gender: Male
- Location: Cape Town

## Sanela (Test Pioneer 3)
- Gender: Female
- Location: Cape Town
- Note: Test female protein calculations (1.2-1.5g/kg)

---

## TEST CHECKLIST FOR EACH PROFILE

- [ ] Protocol generates fully (all sections through MESSAGE FROM ANCESTRA)
- [ ] Eating style respected (carnivore = zero veg)
- [ ] Physique goal reflected in meal frequency and carbs
- [ ] Protein calculation correct for gender and goal
- [ ] Age displays correctly on dashboard
- [ ] Warrior lineage matches ancestry
- [ ] Local sourcing is Cape Town specific
- [ ] Dashboard loads correctly with their data
- [ ] ANCESTRA knows their meal plan (first response matches protocol)
- [ ] Journey Log saves and displays correctly
- [ ] 30-Day Integration Path loads and tracks progress
- [ ] Sunrise/sunset shows correctly for their city

---

# DESIGN SPECIFICATION
## IHT Skills File — Visual Identity & Design Tokens

---

## COLOUR PALETTE

```css
/* Primary */
--k: #0f172a;          /* Deep navy — primary dark */
--w: #ffffff;          /* White */
--cy: #00c8b4;         /* IHT Teal/Cyan — primary accent */
--gold: #b8860b;       /* Ancestral Gold — secondary accent */
--pu: #7c3aed;         /* Purple — spiritual/breath */
--gr: #16a34a;         /* Green — success/nature */
--rd: #dc2626;         /* Red — warning/error */

/* Backgrounds */
--grey5: #f8fafc;      /* Page background */
--grey4: #e2e8f0;      /* Borders */
--grey3: #cbd5e1;      /* Secondary borders */
--grey2: #94a3b8;      /* Muted text */
--grey: #64748b;       /* Secondary text */

/* Accent lights */
--cy-l: rgba(0,200,180,.1);
--gold-l: rgba(184,134,11,.1);
--pu-l: rgba(124,58,237,.1);

/* Border radius */
--r: 16px;             /* Cards */
--rs: 10px;            /* Small elements */
```

## TYPOGRAPHY

```css
/* Headings */
font-family: 'Playfair Display', serif;

/* Body */
font-family: 'Inter', -apple-system, sans-serif;

/* Monospace/Code */
font-family: 'JetBrains Mono', monospace;
```

## AESTHETIC DIRECTION

**Overall feel:** Premium ancestral wellness meets cutting-edge technology. Dark and light sections. Gold accents. Teal as the IHT frequency colour. Never clinical, never generic.

**Main site:** Dark hero sections with light content sections. Cinematic. Bold typography. Sparse — let the content breathe.

**Test environment:** Clean white cards on light grey background. Gold accents for ancestral elements. Teal for IHT brand. Professional and premium but warm.

**ANCESTRA:** Dark chat interface. Mysterious and warm. Gold and teal accents.

---

# KNOWN BUGS & ISSUES
## Current State — April 2026

---

## CRITICAL

- [x] **Journey Log does not auto-update** — Fixed Apr 20.
- [x] **Today's Meals shows placeholder** — Fixed Apr 20.
- [x] **Profile load DOB mismatch** — Fixed Apr 20.
- [x] **Protein calculation wrong weight** — Fixed Apr 21.
- [x] **HD chart not appearing on dashboard** — Fixed Apr 23. Line length limit raised from 250 → 800 chars. Type-only extraction added (splits on ` — `).
- [x] **Mantra not showing** — Fixed Apr 23. API 4xx/429 failure left card blank. Added personalised fallback mantra rendered from pioneer name.
- [x] **Daily quiz not loading** — Fixed Apr 23. Isolated in `setTimeout(0)` with try-catch.
- [x] **Today's quests not loading** — Fixed Apr 23. Isolated in `setTimeout(0)` with try-catch.
- [x] **Sunrise/sunset not showing** — Fixed Apr 23. `geocodeAndApply()` now fires immediately; geolocation runs in parallel as an override.
- [x] **Meditation voice silent** — Fixed Apr 23. Web Speech API wired into `startMedPhase()` with female voice preference and calm delivery settings.
- [x] **30-Day Integration Path invisible** — Fixed Apr 23. Card had white `.d-card` background but all content was dark-themed. Full redesign: dark gradient bg, teal border, visible headers, readable dots and phase rows.

- [ ] **Weekly Protocol Plans card** — deprecated; use Protocols tab.

## HIGH PRIORITY

- [ ] **Galactic Signature verify** — Kin number auto-calculated from DOB. Needs cross-check against lawoftime.org for known DOBs to confirm algorithm is accurate.
- [ ] **Mantra 3-round system** — button onclick override works but needs cross-browser testing.
- [ ] **DOB year field** — auto-advance may fire early on mobile keyboards.
- [ ] **Pillar detail extraction** — regex may fail if protocol uses slightly different section headers.
- [x] **Warrior Lineage extraction** — Fixed Apr 24. Broader regex; also detects by warrior culture name (Spartan, Viking, Zulu, etc.).
- [x] **Starseed extraction** — Fixed Apr 24. Now matches STARSEED ACTIVATION, STARSEED ORIGIN, and falls back to origin name detection (Pleiadian, Sirian, Arcturian…).
- [x] **HD type extraction** — Fixed Apr 24. Matches YOUR HUMAN DESIGN and falls back to type name detection (Generator, Projector, Manifestor, Reflector).
- [x] **Sunrise/sunset not showing in Safari** — Fixed Apr 24. Hardcoded lookup table for 25 cities resolves instantly without any fetch call.
- [x] **Protein showing 1.6 for highly active male (maintenance)** — Fixed Apr 24. Multiplier and cap raised from 1.7 → 1.8g/kg.
- [ ] **Avatar canvas full-body** — Silver Surfer portrait (130×192) needs Safari verification.
- [ ] **Integration path task auto-complete** — verify storage write sequence has no race condition (task states → day state).

## MEDIUM PRIORITY

- [ ] **Pioneer Tribe feed** — shared storage may not work in all deployment environments.
- [ ] **Speak aloud (Warriors Creed + Manifestation)** — Web Speech API not available in all browsers. Need graceful fallback.
- [ ] **Download Protocol PDF** — opens HTML file in browser, user must print. Could use real PDF library.
- [ ] **Clear form** — colour picker may not fully reset on all browsers.
- [ ] **Avatar canvas** — may not render on some mobile browsers.
- [ ] **Breath timer** — continues in background if user switches tabs. Should pause.

## LOW PRIORITY / ENHANCEMENT

- [ ] **Loading state** during protocol generation — spinner text. Could be improved with animated progress.
- [ ] **ANCESTRA response** — sometimes too long. May need stricter system prompt.
- [ ] **Netlify timeout** — free tier times out at 10s. Direct client-side API call is current workaround.
- [x] **Hormetic challenge completion** — Fixed. Saves to `challenge-{date}` storage and displays in Journey Log Body section.
- [x] **Streak auto-increment** — Fixed Apr 20. Auto-increments when all 12 tracker items completed. `streak-date` prevents duplicate increments same day.
- [x] **Achievements perfect_day** — Fixed Apr 20. Now checks `>= 12` activations (was 9). mantraDays counter now tracked in `pioneer-mantra-days` storage.

---

# PIONEER TEST PROFILES
## For testing and development

---

## Jeff Tsoutsos (Founder)
- Name: Jeffrey Tangred Tsoutsos
- Gender: Male
- Blood Type: O+
- Eyes: Green
- Hair: Dark brown
- Ancestry: Greek / South African
- Location: Cape Town, South Africa
- Eating: Ancestral / Nose-to-tail
- Physique Goal: maintain
- Activity: Highly active — daily training
- Chronotype: Early bird

## Ty (Test Pioneer 1)
- Gender: Male
- Age: 20
- Eating: Carnivore
- Location: Cape Town
- Note: DOB must calculate as 20 not 21

## Daniel (Test Pioneer 2 — Jeff's assistant)
- Gender: Male
- Location: Cape Town

## Sanela (Test Pioneer 3)
- Gender: Female
- Location: Cape Town
- Note: Test female protein calculations (1.2-1.5g/kg)

## Henkus (Test Pioneer 4 — Jeffrey's medicine man, Apr 23 2026)
- Jeffrey's best friend and medicine man
- First live non-founder test run (Session 10)
- Identified 5 dashboard bugs during live session (all fixed same session)
- HD type: Manifesting Generator (selected from dropdown)
- Galactic Signature: auto-calculated from DOB

## Paris Antares (Test Pioneer 5 — Apr 24 2026)
- Live test session with Jeffrey present
- Identified 6 bugs from live protocol output (all fixed same session)
- Male, 76kg, Highly Active, Maintenance physique goal
- Key finding: protein showing 1.6g/kg instead of 1.8g/kg (fixed)
- Starseed / Warrior Lineage / HD not appearing in Blueprint card (extraction fixed)
- Sunrise/sunset not showing in Safari (hardcoded city lookup added)

---

## TEST CHECKLIST FOR EACH PROFILE

- [ ] Protocol generates fully (all sections through MESSAGE FROM ANCESTRA)
- [ ] Eating style respected (carnivore = zero veg, zero plant foods)
- [ ] Physique goal reflected in meal frequency and carbs
- [ ] Protein calculation correct for gender and goal
- [ ] Age displays correctly on dashboard
- [ ] Warrior lineage matches ancestry
- [ ] Local sourcing is Cape Town specific
- [ ] Dashboard loads correctly with their data
- [ ] Galactic Signature auto-calculates from DOB and shows in Blueprint card
- [ ] Galactic Signature verified against lawoftime.org for at least one known DOB
- [ ] Pillar 9 contains galactic seal + tone language in SOUL MISSION section
- [ ] HD type shows in Blueprint card (not cut off by length limit)
- [ ] Pioneer Blueprint card — HD, galactic, warrior, starseed all display when present
- [ ] Sunrise/sunset shows immediately on dashboard load (no wait)
- [ ] Ancestral meditation voice speaks guidance aloud
- [ ] Daily motivation mantra shows (with fallback if API error)
- [ ] Daily quiz loads
- [ ] Today's quests load
- [ ] Daily Activation Tracker shows 10 items (including PM Anchor)
- [ ] Breathwork stops after N rounds, female voice plays
- [ ] ANCESTRA never suggests off-protocol foods (no lentils/rice for carnivore/ancestral)
- [ ] Journey Log Power Profile shows streak + XP level correctly
- [ ] 30-Day Integration Path appears at bottom of Dashboard — dark background, all text readable
- [ ] Journey Log saves and displays correctly
