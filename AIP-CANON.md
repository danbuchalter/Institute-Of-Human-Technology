# AIP OPERATING CANON
## Institute of Human Technology · Ancestral Intelligence Protocol
### The single source of truth · Current as of Session 43 (May 29 2026)

---

## 0. HOW TO READ THIS DOCUMENT

This is the **front canon** — the one document a new developer, designer, investor, or partner reads first to understand the entire project end to end. Everything after it in `AIP-PRODUCTION.md` (the session logs, specs, phase plan, dashboard spec, protocol rules, skill file) is the **deep build history and reference**: extremely rich, but written session-by-session over months. Some older appended sections contain **stale numbers** (e.g. "25 dashboard cards", "max_tokens 16,000"). They are preserved for continuity, not because they are current.

### Source-of-truth hierarchy (when documents conflict, the higher wins)
1. **This Canon** — the current-state truth layer.
2. **The live code** — `IHT_test.html` is the ultimate arbiter of what actually runs.
3. **`SESSION-LOG.md` top entry** — the most recent session's verified state.
4. **`SPECS-AND-BUGS.md` CRITICAL section** — current feature state and known bugs.
5. Everything else (PHASE-PLAN, DASHBOARD-SPEC, PROTOCOL-RULES, IHT-SKILL) — canonical for the rules they describe, but check the date and reconcile against the above.

**Rule for maintainers:** if you change a load-bearing number (token budget, card count, model, pillar count), update it *here first*, then in the live code, then note it in SESSION-LOG.

---

## 1. WHAT IT IS — IN ONE PARAGRAPH

The Institute of Human Technology (IHT) is the world's first **bio-individual ancestral intelligence health platform**. Its engine, the **Ancestral Intelligence Protocol (AIP)**, takes a person's full identity and biology — name, ancestry, blood type, biometrics, birth location, goals, warrior lineage, starseed/cosmic systems, health state, and lifestyle — and generates a complete personalised **Pioneer Blueprint**: not a diet or a workout, but a living operating manual for the human being. That Blueprint then becomes a daily-use product: a **dashboard** of practices, a **protocols library**, an AI guide called **ANCESTRA**, and a progression system. The thesis behind all of it: **you are the technology.** The greatest technology that has ever existed is the human body, and the platform's job is to help a person remember and operate it.

---

## 2. WHY IT EXISTS — THE FOUNDER

**Jeffrey Tsoutsos** — Spartan/Lithuanian lineage, born Cape Town, cancer survivor, Qi Gong master, founder of DRANGED (South Africa's #1 male fitness apparel brand), 2× Fitness SA Champion. IHT is not a startup idea; it is the distillation of a near-death healing arc.

The short version a partner needs: Jeffrey watched his mother die — not from her tumours but from the medication meant to treat them. Years later a car accident (crushed knee, stainless-steel implant, repeated anaesthetic and antibiotics) destroyed his gut and flooded his body with heavy metals, cascading into liver dysfunction, kidney disease, rheumatoid arthritis, mast cell activation, peripheral neuropathy, and a tumour diagnosis with a six-month death sentence. He refused chemo. He spent $50,000+ on integrative medicine that never reached the root. The turning point was a question — *"Is this what my ancestors were doing out in nature?"* — and a decision to stop chasing cures and return to ancestral living: animal foods, grounding, structured water, sunlight, breath, stillness. He healed. He restored his natural testosterone with no synthetic replacement. The complete architecture of the AIP arrived during a plant-medicine journey and was downloaded over the following weeks.

**Why this matters for the build:** every claim in the platform is *lived*, not theorised. The standard is correspondingly absolute — "This is not a demo. This is going to production and will change lives." The viral hook the whole brand orbits: **"Do you know your Blueprint?"**

---

## 3. CORE THESIS & DIFFERENTIATOR

- **Thesis:** YOU are the technology. The body is the most advanced technology in existence; the platform unlocks it.
- **Differentiator:** No other platform fuses ancestral nutrition science + circadian biology + spiritual/soul identity + warrior lineage + multi-system astrology + an AI personal guide + community into one personalised blueprint.
- **Positioning line:** *"Not a plan. A blueprint. Not a coach. A guide. Not a protocol. A becoming."*
- **The Protocol Triangle:** everything is organised across three dimensions that modern life splits apart and hands to three different industries — **PHYSICAL · MENTAL · SPIRITUAL**. The platform's job is to re-fuse them.

---

## 4. PRODUCT DEFINITION — WHAT IT PRODUCES

From the intake form, the AIP generates and then maintains:

1. **The Pioneer Blueprint** — a long-form, deeply personalised protocol document (see §7 for its anatomy). Generated once via the Claude API, then cached and rendered as the pioneer's living manual.
2. **The Dashboard** — ~48 daily-use cards (see §12): the daily-return engine.
3. **The Protocols Tab** — heavy, on-demand generations (7-day meal plan, 7-day training programme, cellular purification, hormone optimisation, sovereign schedule) — see §13.
4. **ANCESTRA** — the pioneer's personal AI guide, with full context of their Blueprint (see §11).
5. **Journey Log / Pioneer Score** — progression, streaks, and the 9-tier Path of Ascension.

---

## 5. THE USER JOURNEY (landing → daily use)

1. **Landing / marketing site** (`index.html`, 13+ pages incl. the 9 Pillars science pages, Movement=Mind, Posture=Power, Food List). The hook: *"Do you know your Blueprint?"*
2. **The Intake Form** — a 4-step ceremonial wizard (see §8). The pioneer enters identity, body, health/recovery, and cosmic-layer inputs. Required fields are marked; autosave preserves progress.
3. **The Generation Ceremony** — pioneer hits Generate; the AIP streams the Blueprint live (SSE) with a ceremonial reveal.
4. **The Blueprint** — the pioneer reads their decoded self: alias, warrior lineage, starseed origin, ancestral wisdom, the 9 pillars personalised to them, soul mission, Warriors Creed, and a closing message from ANCESTRA.
5. **Daily use** — from then on, the pioneer lives in the **Dashboard**: morning practices (decree, mudra, breath, sun window, training), tracking, ANCESTRA conversations, and evening practices (gratitude, night decree). Heavy plans live in the **Protocols Tab**. Progression is visible via the **9-tier ascension ladder** — the retention engine.

**Retention frame:** this is designed as a billion-dollar monthly subscription. The daily-return "wow" and the visible 9-tier ascension are the engine that earns the subscription every single day.

---

## 6. THE AIP PHILOSOPHY — THE 9 PILLARS

Every Blueprint is built on nine pillars. Each is personalised to the pioneer and threaded with "return to nature" throughout.

| # | Pillar | Core non-negotiables |
|---|--------|----------------------|
| 1 | **Light** | Wake with sunrise (ALL pioneers, regardless of chronotype); morning sun 10+ min, no sunglasses ever; evening sunset closes the circadian loop; screen curfew at sunset. Latitude always referenced. |
| 2 | **Air** | Three breath sessions daily (AM full stack · midday reset · evening vagus/4-7-8). Nose breathing only. HEPA in cities. |
| 3 | **Water** | Never tap, never plastic. Spring or RO+remineralised, stored in glass/copper. Water as information, not just hydration. 35ml/kg/day; 500ml on waking with sea salt. |
| 4 | **Food** | Training ALWAYS before meals. Carnivore = ZERO plant foods. OMAD = One Meal A Day (explained on first use). Organ meats 3-4 meals/week max. Fat always high, never feared. (Full rules §9–10.) |
| 5 | **Environment** | Phone off at sunset, WiFi off at night, airplane mode sleeping. **NO smartwatches** (constant EMF on wrist pulse point). Barefoot grounding daily. |
| 6 | **Movement** | Biphasic every day; AM fasted training before meals; PM is chill/recovery. **Movement = Mind** (the brain evolved to move) and **Posture = Power** (the spine is a vertical antenna). |
| 7 | **Mindset** | 300,000 years of ancestral intelligence (NEVER 10,000). Daily Decree + Indestructible Mindset + Manifestation Architecture + the Sovereign Hero truth (no one is coming to save you). |
| 8 | **Community** | Family is the original tribe; oxytocin as a survival hormone; the Pioneer Tribe. |
| 9 | **Spirituality** | Opens with the DMT truth (what separates the human from any machine is dimethyltryptamine, made in the pineal — no AI contains it). Soul contract before birth; here to illuminate love and light. |

---

## 7. THE PIONEER BLUEPRINT — ANATOMY OF THE GENERATED DOCUMENT

The protocol prompt produces this, in order. (This is the "what's in a Blueprint" map.)

1. **Pioneer Identity** — Alias (always revealed), Warrior Lineage, Starseed Origin, **Ancestral Wisdom** (bloodline wisdom across the Physical/Mental/Spiritual triangle), Resonance Colour decode, Blueprint Kodex opening.
2. **Pillars 1–9** — each with an opening truth + structured personalised guidance; Pillar 4 carries the full bio-individual nutrition engine; Pillar 7 carries Daily Decree + Indestructible Mindset + Manifestation Architecture + Signal State Baseline; Pillar 9 carries the DMT truth + Soul Mission + Ancestral Lineage Ritual + Starseed Activation + Akashic Records/Prayer + the Soul Journey love-truth.
3. **Condition-aware overrides** (silent, injected before Pillar 4 when health conditions are selected).
4. **Ancestral Genetics**, **Priority Focus**, **7-Day Activation Goals**, **Nutrition & Training Snapshot** (4 sentences, points to Protocols tab), **Toxin Elimination**, **Local Food Sourcing**.
5. **ONE-LINE PROTOCOL** — the whole Blueprint distilled to one screenshot-able sentence.
6. **WARRIORS CREED** and **MESSAGE FROM ANCESTRA** — the always-rich tail. **Never cut these.**

**Deferred to the Protocols Tab** (separate API calls, cached): full 7-day meal plan, 7-day training programme, sovereign daily schedule, 12-modality cellular purification, hormone optimisation. The main Blueprint only summarises these and links out via the `→ VIEW IN PROTOCOLS TAB →` callout.

---

## 8. THE INTAKE FORM — 4 STEPS, ONE COHESIVE CEREMONY

The form is treated as four linked **movements** of one ceremony. As of S44/S43 it uses **one consistent input vocabulary** across Steps 1–3.

**The six instruments** (match the instrument to the kind of answer):
- **Text** — free identity text (name, nickname)
- **Split-numeric** — dates/measurements (DOB, birth time, height, weight)
- **Typeahead (SmartTypeahead)** — open/vast lists (ancestry, city via Open-Meteo, occupation, goals)
- **Dropdown (`.f-sel`) — the workhorse** — any single pick from a closed list
- **Slider** — 1–10 intensity (sleep, stress, health)
- **Multi-select chips** — pick several

Specials: colour picker (Pioneer Frequency), Human Design 4-question radio self-diagnostic, and the **Health Conditions accordion** (12 categories, 84 conditions, search, "generally healthy" opt-out).

**The four steps:**
1. **Pioneer Identity** — name, alias, DOB, birth city/country, gender, blood type, eye/hair colour, ancestry (ethnicity + mother's + father's + region).
2. **Your Body** — activity level, training style, physique goal, eating approach, gut health, sleep duration, phone-at-night, alcohol, smoking. (All dropdowns as of S43.)
3. **Health & Recovery / Signals** — health scale, sleep quality, stress, chronotype, health conditions, Body's Loudest Signal.
4. **The Cosmic Layer** — **deliberately kept ceremonial.** Elemental Nature/Temperament (4 cards), Soul Archetype/Enneagram (9 cards), Sacred Element (5 glyph chips, drives the Pioneer Frequency colour). **Do NOT convert Step 4 to dropdowns** — the rich descriptions ARE how a pioneer self-identifies, and it's the premium climax of the form.

**Rule:** every field is required by default; only fields explicitly labelled "(optional)" may be blank. Generation must block on empty required fields.

---

## 9. THE PROTEIN ENGINE — THE "SECRET SAUCE"

The bio-individual protein target is the protocol's signature mechanic. Locked rules:

- **Weight used:** actual body weight (the Devine ideal-weight substitution was removed). Exception: overweight (>120% ideal) + fat-loss goal may use ideal weight.
- **Multipliers (g/kg):** Muscle gain — M 1.8 / F 1.5 · Fat loss — M 1.6 / F 1.35 · Maintenance — M 1.5 / F 1.2 · Highly active — **M 1.8 / F 1.4**.
- **Ceilings:** Male caps at 2.0 g/kg, Female at 1.7 g/kg on final daily grams.
- **Distribution:** AM Primer 45% · PM Anchor 55%. OMAD day — 1 g/kg. Max per meal — body weight in kg (±10%).
- **The Hand Method:** 1 palm = 28g protein. Grams are calibration anchors for the first 14 days only — then they disappear and the hand becomes the scale. "Ancestors did not count calories."

---

## 10. NON-NEGOTIABLE NUTRITION RULES (abbreviated)

- **Carnivore = ZERO plant foods** — no vegetables, no fruit, no exceptions. Meal plans contain only animal foods.
- **Carb priority order:** butternut → pumpkin → carrots → well-rinsed white basmati rice → peeled sweet potato → peeled white potato. Carbs are post-training only, and only after fat-adaptation (Metabolic Flexibility, ~3–6 months in). Carnivore/keto never reintroduce carbs.
- **Approved low-oxalate veg only:** zucchini, cucumber, lettuce, rocket, asparagus, herbs, green beans, cabbage. **Never** spinach, chard, kale.
- **Fruit:** low-fructose berries only (blueberries, raspberries, blackberries), with A2 sheep/goat dairy.
- **Protein sources (priority):** grass-fed ruminant nose-to-tail → organ meats (3-4 meals/week max) → wild small fish → pasture eggs → chicken → pork.
- **Eating styles** each have strict rules (Carnivore, Keto, Ancestral/Omnivore, Bodybuilder, Pescatarian, Vegetarian, Plant-based—treated as pescatarian, Standard High Carb).
- **Exclusions always included:** refined sugar/grains, seed oils, high-oxalate foods, tap/plastic water, smartwatches, antibiotics (unless life-threatening), cold/flu meds, chemical sunscreens, synthetic fabrics, EMF at night, endocrine disruptors.
- **Medical framing:** no diagnoses; never advise stopping prescriptions ("consult your doctor"). Serious conditions — ancestral wisdom then refer to Jeffrey.

---

## 11. ANCESTRA — THE AI GUIDE

ANCESTRA is the pioneer's personal AI guide — warm, wise, real, fully on the IHT team. She has the pioneer's full context (all profile fields + the protein engine + cached protocols + web search). Tone: short responses for personal/emotional questions, direct answer first for protocol questions, never robotic. **Hard rules:** never double-hyphens, never ellipses between paragraphs, never open with a long paragraph, no bullets for personal topics. Her first nutrition advice always matches the pioneer's protocol exactly; she only adapts when asked. She never suggests off-protocol foods (carnivore stays carnivore). Pillar 9 states explicitly that ANCESTRA can never achieve what the pioneer can.

---

## 12. THE DASHBOARD ECOSYSTEM — THE DAILY-RETURN ENGINE

**~48 cards default-on (S43).** Architecture: a set of always-on **core cards** (Pioneer Blueprint card, ANCESTRA daily message, moon phase + sunrise/sunset, the 9-pillar protocol cards, meal plan / training / purification / 30-day integration) plus a **28-entry customizer registry** (`dashCardDefs` in the code) of toggleable feature cards, laid out in a morning–evening flow.

Flagship feature cards (each is a small daily ritual with its own streak/visual system):
- **⬡ Path of Ascension** — the visible 9-tier progression ladder (the retention spine).
- **Ψ Signal State Compass** — nervous-system state Beta→Alpha→Theta→Delta→Epsilon with a live coherence ring; first Epsilon etches an ε sigil on the Pioneer Card.
- **⚔ Mind Forge** (7 cognitive engines, daily puzzle) + **⫶ Posture Pulse** (Stack-The-Spine antenna ceremony) — the body-mind training pair.
- **World Cultures band:** **♪ Ancestral Voice** (35-culture daily chant) · **◈ Mother Tongues** (250 words, constellation view) · **🌿 Ancestral Wisdom** (bloodline wisdom across the Physical/Mental/Spiritual triangle, with an SVG triangle that lights per the pioneer's bloodline dimensions).
- **Convergence cards:** ⬡ Personality Signature (4-lens) · ✦ Cosmic Signature (4-astrology convergence) · ⯃ Animal Resonance · ☯ Human Design · ✧ Resonance Frequency.
- **Daily practice cards:** ✷ Today's Vow · Warriors Creed · ☀ Sun Window · ❄ Cold Plunge · ⚡ Today's Training · 🌙 Sovereign Night Decree · ◈ Time Piercing Manifestation · ⊕ Protein Intuition · ⊗ Body Awareness Scan · breath timer · mudra · 📋 Weekly Check-in.

---

## 13. THE PROTOCOLS TAB — DEFERRED HEAVY GENERATIONS

To keep the main Blueprint within budget, the heaviest content is generated on demand as **separate cached API calls**:
- `pioneer-meal-plan` — full 7-day Sovereign Meal Plan
- `pioneer-training-plan` — full 7-day Training Programme
- `pioneer-schedule` — Sovereign Daily Schedule
- `pioneer-purification` — 12-modality Cellular Purification & Hormesis
- `pioneer-hormone-male` / `pioneer-hormone-female` — Hormone Optimisation (the male protocol includes a testosterone-herb section, testicular cold therapy, semen retention)

---

## 14. IDENTITY & DECODE SYSTEMS

- **Pioneer Alias** — always revealed (2–5 words, warrior-poet, specific, never generic wellness language).
- **Warrior Lineage** — decoded from ancestry (Greek→Spartan, Norse→Viking, Zulu→impi, Japanese→Samurai, etc. — 17+ mapped cultures).
- **Starseed Origin** — primary + secondary (Pleiadian, Lyran, Sirian, Arcturian, Andromedan, Orion, Lemurian, Atlantean).
- **Astrology stack** — Western natal, Chinese/Eastern, Vedic, plus numerology and Human Design feed the convergence cards.
- **Resonance Colour** — chosen colour decoded by frequency/chakra/soul energy; drives the Pioneer Frequency.
- **Ancestral Wisdom** — the forgotten *living* wisdom of the pioneer's bloodline cultures across the Physical/Mental/Spiritual triangle (37 cultures / 71 curated items in the dashboard library; model-generated in the Blueprint). NOT generic proverbs.

---

## 15. TECHNICAL ARCHITECTURE

- **Single-file architecture.** The entire app (Generator, Dashboard, Journey Log, ANCESTRA, Protocols) lives in **`IHT_test.html`** (~29,000+ lines, ~2.2MB). Pure HTML/CSS/JS — no framework, no build tool.
- **AI model:** `claude-sonnet-4-6` for Blueprint generation and ANCESTRA.
- **Token budget:** **`max_tokens: 32,000`** for protocol generation (raised from 16K in S37; Sonnet 4.6 supports up to 64K output; 16K truncated before the Warriors Creed / Message from ANCESTRA tail). Streaming via SSE with AbortController.
- **APIs:** Anthropic (client-side direct for testing); **Open-Meteo Geocoding** (free, no key) for global city → latitude → sunrise/sunset.
- **Persistence:** custom `window.storage` API (get/set/list/delete; shared=true for the Pioneer Tribe). Per-pioneer and per-date keys (see §16).
- **Marketing site:** `index.html` (in `/Users/jefftsoutsos/Downloads/`). Research content: `iht-research.html`.
- **Hosting now:** Netlify (free-tier function timeout is a known constraint; test build calls Anthropic client-side).
- **Production plan:** Vercel (frontend) + Railway (Node backend, to hide the API key) + Supabase (database). A future cost-optimisation layer is planned: prompt caching, Haiku routing for light calls, lazy supplemental-protocol generation, tier-gating.
- **Local dev:** `python3 -m http.server 8001` in the `IHT-Skills 2` folder → `http://localhost:8001/IHT_test.html`.

---

## 16. DATA & STORAGE SCHEMA (key names)

`pioneer-data` (profile object) · `pioneer-protocol` (full Blueprint text) · `pioneer-tracker` · `pioneer-streak` · `pioneer-meal-plan` / `pioneer-training-plan` / `pioneer-schedule` / `pioneer-purification` / `pioneer-hormone-*` (cached protocols) · per-date keys: `bio-[date]`, `workout-[date]`, `metrics-[date]`, `pioneer-goal-[date]`, `mantra-[date]`, `manif-arch-[date]`, `anc-daily-[date]` · `warriors-creed` · `iht.posturePulse.v1` (and similar per-card state keys) · `profile-[name-slug]` · `tribe-[timestamp]` (shared).

---

## 17. ABSOLUTE NON-NEGOTIABLES (never violate)

- **300,000 years** — Homo sapiens age. NEVER 10,000. (Agriculture ~12,000 years ago.)
- **Carnivore = ZERO plant foods.**
- **Training always before meals.**
- **OMAD** explained on first use (One Meal A Day).
- **No smartwatches. Never tap water, never plastic bottles.**
- **Wake with sunrise — ALL pioneers, regardless of chronotype.**
- **Protein uses actual body weight.** Highly active male = 1.8 g/kg.
- **Organ meats once/day max, 3-4 days/week total.**
- **ANCESTRA never suggests off-protocol foods.**
- **max_tokens: 32,000 · model `claude-sonnet-4-6`.**
- **Never cut the Warriors Creed or MESSAGE FROM ANCESTRA** — compress middle sections if needed.
- **The Sovereign Hero truth** ("no one is coming to save you") appears in every protocol.

---

## 18. CURRENT STATE — MVP / LIVE / PLANNED / HISTORICAL

**What is live and working (the MVP today):**
- Full 4-step intake form with autosave, validation, SmartTypeahead, Open-Meteo geocoding, Health Conditions accordion.
- Blueprint generation (streaming, 32K, condition-aware), rendered with ceremonial reveal.
- ~48-card dashboard ecosystem with the 9-tier ascension ladder, Signal State Compass, Mind Forge, Posture Pulse, World Cultures band (Ancestral Voice / Mother Tongues / Ancestral Wisdom), convergence cards, daily-practice cards.
- Protocols Tab deferred generations (meal plan, training, purification, hormone, schedule).
- ANCESTRA AI guide with full context.
- Marketing site with 9-Pillar science pages, Movement=Mind, Posture=Power.

**Verified-pending / next:** the **first full live API generation through the complete S38–S43 build** is the standing critical priority — confirm the Ancestral Wisdom triangle instruction is honoured, the Movement pillar carries movement=mind + posture=power, and the Blueprint completes through MESSAGE FROM ANCESTRA at 32K. iOS Safari sweeps on the newest cards are also pending.

**Planned (not built):** country-targeted marketing (per-nation landing pages, Pioneer leaderboards by nation), the cost-optimisation layer, the daily-test simulation, production backend migration.

**Historical (do not treat as current):** any reference to 25/20 dashboard cards, 16,000/14,000 token budgets, 16-card dashboards, the 372KB file size, or the Devine ideal-weight protein substitution — all superseded.

---

## 19. ROADMAP & MONETISATION

Launch phases: **Phase A (current — protocol optimisation) → Mobile → Daily-test simulation → Cost layer → Soft launch → Public launch.** Pricing intent: **$9.99 entry / $29 premium**, positioned as a billion-dollar monthly subscription whose daily "wow" + visible 9-tier ascension earns the renewal. Phase 2 includes the country-targeted viral strategy. Full checklist lives in `PHASE-PLAN.md`.

---

## 20. WHAT NEEDS CARE — EVIDENCE, FRAMING, DISCLAIMERS

For any public-facing, investor, or regulatory context, these areas need careful framing and/or disclaimers:
- **Medical claims** — the platform is explicitly *not* medical advice and must not be presented as treatment/cure; "consult your doctor", never advise stopping prescriptions, no diagnoses. The healing narrative is the founder's lived experience, framed as such.
- **Spiritual/cosmic systems** (starseed, astrology, Akashic, DMT, Human Design) are identity and meaning frameworks, not scientific claims — keep them clearly in the domain of self-understanding and ceremony.
- **Nutritional absolutes** (e.g. carnivore, fasting, supplement/herb sections) need standard food-safety and "individual results vary" framing for a public audience.
- **Data/privacy** — pioneer profiles contain sensitive health data; the production backend (Supabase) needs proper consent, storage, and privacy handling before public launch.

---

## 21. THE SINGLE MOST IMPORTANT NEXT STEP

**Run the first live API generation through the current build** with a real key, using a two-bloodline test pioneer (e.g. Greece + Jamaica), and verify the full Blueprint completes through MESSAGE FROM ANCESTRA with the Ancestral Wisdom triangle and Movement transmissions intact. This is the gate before any launch-phase work.

---

## 22. FILE MAP — WHERE TO FIND WHAT

| File | What it is |
|------|-----------|
| **AIP-CANON.md** | *This document — the front canon / source of truth.* |
| `IHT_test.html` | The entire live application (single file). |
| `index.html` | Marketing site (9 Pillars, Movement=Mind, Posture=Power, Food List). |
| `iht-research.html` | Long-form research content. |
| `CLAUDE.md` | Standing brief that auto-loads each AI session (founder story, non-negotiables, session ritual). |
| `SESSION-LOG.md` | Running session history — top entry = latest verified state. |
| `SPECS-AND-BUGS.md` | Current feature state, known bugs, test profiles. |
| `PHASE-PLAN.md` | Full roadmap, Phase 1–3 checklists. |
| `DASHBOARD-SPEC.md` | Dashboard cards, Journey Log, Pioneer Score (check date — some counts stale). |
| `PROTOCOL-RULES.md` | Canonical nutrition/training rules (token budgets here are stale — see §15/§17). |
| `IHT-SKILL.md` | Full platform spec/reference (card count + token budget stale — see this Canon). |
| `CLAUDE-production-build.md` | Session-by-session production build log for handoff to Daniel. |
| `AIP-PRODUCTION.md` | The single concatenated shippable file (this Canon + all of the above) sent to Daniel. |

---

## 23. GLOSSARY

- **IHT** — Institute of Human Technology (the platform/brand).
- **AIP** — Ancestral Intelligence Protocol (the generation engine).
- **Pioneer** — a user of the platform.
- **Blueprint** — the generated personalised protocol document.
- **ANCESTRA** — the personal AI guide.
- **Protocol Triangle** — Physical / Mental / Spiritual.
- **OMAD** — One Meal A Day.
- **Path of Ascension** — the visible 9-tier progression ladder.
- **Signal State** — nervous-system operating states Beta → Alpha → Theta → Delta → Epsilon.
- **Pioneer Tribe** — the shared community layer.
- **Daniel** — the production-build implementation partner who receives `AIP-PRODUCTION.md`.
- **Max** — Jeffrey's informal callsign for the AI assistant.

---

*End of Canon. Everything below this in `AIP-PRODUCTION.md` is the deep build history and reference — rich, but read it through the lens of §0's source-of-truth hierarchy.*
