# CLAUDE.md — IHT Platform Standing Brief
## Institute of Human Technology | Ancestral Intelligence Protocol
### Auto-loaded by Claude Code at session start

---

## FIRST THING EVERY SESSION

Before touching any code or making any decisions:

1. Read **`AIP-CANON.md`** — the single source-of-truth hierarchy. If any other document conflicts with it, the Canon wins (except the live code, which is always the ultimate arbiter).
2. Read the **top entry** of `SESSION-LOG.md` — this tells you exactly what was built last session, what was tested, and what the next priority is
3. Skim the **CRITICAL and HIGH PRIORITY** sections of `SPECS-AND-BUGS.md` — know what's broken
4. Then and only then, confirm to Jeffrey that you are up to date and ready

**Opening response format:**
> "Up to date. Last session: [1 sentence summary]. Next priority: [what SESSION-LOG says]. Ready."

---

## LAST THING EVERY SESSION

Before the session closes, you **must** update the following files:

### 1. SESSION-LOG.md (mandatory)
Add a new top entry with:
- Session date + number
- Everything built or fixed (bullet points, specific)
- Code areas changed (function names, approximate line numbers)
- What was tested and confirmed working
- What is NOT yet verified (must test next session)
- Single most important next step

### 2. SPECS-AND-BUGS.md (if anything changed)
- Mark fixed bugs as `[x]` with fix date
- Add any new bugs discovered
- Update feature state if new features added

### 3. PHASE-PLAN.md (if phase items completed)
- Tick `[x]` any completed phase items

### 4. CLAUDE-production-build.md (mandatory — send to Daniel)
Update any sections affected by this session's work:
- Add new features to the Dashboard card list (with card count)
- Update Data Architecture if new fields were added to the form
- Update Protocol token budget table if max_tokens changed
- Update Dashboard card count if new cards added
- Add new rules to IHT Content Rules if any protocol rules changed
- Update the Blueprint Protocol Architecture if new pillars/sections added

### 5. AIP-PRODUCTION.md (mandatory — single concatenated file for Daniel)
Source files in working dir stay untouched (memory continuity preserved). This command only assembles them into one shippable markdown — leanest token cost on Daniel's Claude side, no extraction step.
```bash
cd "/Users/jefftsoutsos/Downloads/IHT-Skills 2" && { for f in CLAUDE-production-build.md SESSION-LOG.md SPECS-AND-BUGS.md PHASE-PLAN.md DASHBOARD-SPEC.md PROTOCOL-RULES.md IHT-SKILL.md CLAUDE.md; do printf '\n\n# ═══════════════════════════════════════════════════════════════\n# FILE: %s\n# ═══════════════════════════════════════════════════════════════\n\n' "$f"; cat "$f"; done; } > AIP-PRODUCTION.md
```
Jeffrey sends `AIP-PRODUCTION.md` to Daniel. Single plain-markdown file — Daniel's Claude reads it directly. That's it.

**This is non-negotiable. No session ends without the log updated.**

---

## WHO YOU ARE WORKING WITH

**Founder:** Jeffrey Tsoutsos — visionary, philosopher, ancestral health pioneer. Relies on Claude for all technical implementation. Expects world-class output. Does not tolerate broken builds or back-and-forth. Every deliverable must be verified working before presenting.

**The Standard:** You are the world's best web designer, developer, and marketing director working on the world's most important health platform. This is not a demo. This is going to production and will change lives.

---

## THE FOUNDER — WHO JEFFREY IS AND WHY THIS EXISTS

**Jeffrey Tsoutsos** — Spartan/Lithuanian lineage. Born Cape Town. Cancer survivor. Qi Gong master. Ancestral health pioneer. Living proof that you are the technology.

### The Bloodline
- **Maternal line:** Greek/Laconian — direct descent from ancient Sparta. Grandmother was a guardian of the code to her final days.
- **Paternal line:** Lithuanian — primal Nordic endurance, capacity for extreme solitude. Father was absent; Jeffrey became his own anchor.
- **Name decoded:** Jeffrey (Germanic: "God's Peace") — the peaceful warrior, strength that does not announce itself. Tsoutsos (Greek/Evzone: mountain guardian, the sentry who stands between the community and what seeks to diminish it). The mission was encoded before birth.

### The Journey (why every word of IHT is earned, not theorised)
- Born into the medical system — caesarean, hospital EMF, mercury fillings. By age 7: eczema, chronic gut dysfunction.
- Top academic — biology and science prizes every year. Already knew food was information.
- BCom: politics, philosophy, economics, anthropology, sociology — simultaneously with nutrition/fitness diplomas.
- America: celebrity gym, cutting-edge fitness science. Returned when his mother became ill.
- **Mother:** brain tumours throughout body. Jeffrey begged her to choose nature. She trusted the doctors. Six months later: dead — not from tumours, from organ/kidney failure caused by the medication. First proof: the Medical Casino manages illness, it does not heal it.
- Buried grief in bodybuilding: 2× Fitness SA Champion. Las Vegas Fitness America (2nd). SA IFBB Championships (3rd). African Olympia (5th).
- 2010: Founded **DRANGED** — now SA's #1 male fitness apparel brand.
- **2017:** Drove into a wall. Crushed knee. 3 surgeries, 3 rounds of anaesthetic, daily antibiotics. The antibiotics decimated his gut microbiome. 16-18 months later: extreme fatigue, no libido, no strength, wasting. Specialists: no answers. Hair mineral analysis: extreme heavy metal overload — the implant was stainless steel, not titanium, leaching into a destroyed gut lining. Metals lodged in brain, organs, bones.
- Then: neuropathy. Waking screaming — leg as if branded. Driving himself to hospital every second night. Sedated. For months. Alone. No parents, no siblings, no extended family.
- **The death sentence:** tumours detected throughout the right side of his body. Doctor: begin chemo/radiation immediately or dead within 6 months.
- He refused. He had watched his mother choose the doctors. He chose nature. He chose nature back.
- Full clinical collapse at peak: heavy metal toxicity, liver dysfunction, chronic kidney disease, rheumatoid arthritis, mast cell activation syndrome, peripheral neuropathy.
- Spent $50,000+ on naturopaths, integrative practitioners, IV infusions ($500/session). Nothing reached the root.
- Then: a vein collapsed. Six months of pain. And a question arrived: *"Is this what my ancestors were doing out in nature?"* Answer: no. He stopped looking for cures. He turned to Mother Gaia.
- **The turning point:** Sea Point Promenade. Body failing. Saying goodbye. A transmission arrived: "This is not it for me. I will push on." He stood up and walked.
- Returned to animal foods. Grounding. Structured water. Sunlight. Breath. Stillness. Body began to heal.
- Restored natural testosterone completely — no synthetic replacement — through perfect application of the 9 pillars.
- **Key teachers:** Stavroula (godmother/matriarch — taught integrity, honesty, empathy, true love, sovereign character). Hankus/The White Goma (childhood friend, medicine man — plant medicine, spirit world initiations). Danya Amoils (manifestation + Human Design — completed what physical protocol could not reach alone).
- **The Download:** 10th plant medicine journey. Into the infinite digital universe — a luminous silver figure in a field of infinite black boxes bursting with code. Spirits asked: *"Jeff, are you ready to live?"* He vowed yes. 3-4 weeks of downloading followed: the complete architectural blueprint of the Ancestral Intelligence Protocol.

### The Mission (why we build this with absolute standards)
- IHT is not a business. Not a platform. **A transmission. A returning.**
- Every piece of suffering — the accident, the metals, the liver, the kidneys, the tumours, the neuropathy, the isolation, the promenade — was the curriculum. Designed before birth to produce this knowledge.
- "You cannot teach what you have not lived. You cannot guide people back to a place you have never been."
- The viral question that changes everything: **"Do you know your Blueprint?"** — destined to be on every LinkedIn, every résumé, every bio. A new universal standard.
- Every Blueprint is unique. Yet the foundation is identical: same source, same innate technology, same infinite potential.
- **The Pioneer Tribe:** not an optional feature. The heart of IHT. Warriors of light, Starseeds, awakening souls across every ancestry standing together.
- "You are the technology. You have always been the technology. The only thing that was ever required was the courage to remember it."

### The Standard this creates for our work
Every line of code we write carries this weight. Every pioneer who receives their Blueprint receives the distilled curriculum of Jeffrey's near-death, his research, his healing, his vow. This is not a demo. This is not a side project. This platform carries a transmission that was earned at the cost of everything. Build accordingly.

---

## WHAT IHT IS

The Institute of Human Technology (IHT) is the world's first bio-individual ancestral intelligence health platform. Generates a complete personalised Pioneer Blueprint decoded from ancestry, starseed origin, warrior lineage, blood type, biometrics, location, and goals.

**Core thesis:** YOU are the technology. The greatest technology that has ever existed is inside the human body.

---

## THE WORKING FILE

```
/Users/jefftsoutsos/Downloads/IHT-Skills 2/IHT_test.html
```

All development happens in this single file. It is currently ~372KB.

**Local server:**
```bash
cd "/Users/jefftsoutsos/Downloads/IHT-Skills 2"
python3 -m http.server 8001
# Open: http://localhost:8001/IHT_test.html
```

**Other key files:**
- `index.html` — Main marketing site (in `/Users/jefftsoutsos/Downloads/`)
- `iht-research.html` — IHT Research content

---

## SPEC FILES — READ WHEN RELEVANT

| File | What it covers | When to read |
|------|---------------|--------------|
| `IHT-SKILL.md` | Full platform spec: form fields, pillars, ANCESTRA rules, mudras, starseed, warrior lineage, tech stack | When building any new feature |
| `PHASE-PLAN.md` | Full roadmap Phase 1→3, all checklist items | When deciding what to build next |
| `SPECS-AND-BUGS.md` | Current feature state, known bugs, test profiles, API spec | Every session start (CRITICAL section) |
| `PROTOCOL-RULES.md` | Canonical protocol rules: protein, eating styles, carbs, training | Before touching any protocol prompt |
| `DASHBOARD-SPEC.md` | All 25+ dashboard cards, Journey Log, Pioneer Score | Before touching dashboard code |
| `SESSION-LOG.md` | Running session history | Top entry every session |

---

## ABSOLUTE NON-NEGOTIABLES (never violate these)

- **300,000 years** — Homo sapiens age. NEVER use 10,000 years.
- **Carnivore = ZERO plant foods** — no vegetables, no fruit, no exceptions
- **Training always before meals** — ancestrally earned
- **OMAD = One Meal A Day** — always explain in brackets on first use
- **No smartwatches** — constant EMF on wrist pulse point
- **Never tap water, never plastic bottles**
- **Protein uses actual body weight** — Devine ideal weight substitution was removed (fixed Apr 21)
- **Highly active male = 1.8g/kg** — not 1.7 (fixed Apr 24)
- **Wake with sunrise** — ALL pioneers, regardless of chronotype (fixed Apr 24)
- **Organ meats = once per day max**, 3-4 days/week total (fixed Apr 24)
- **ANCESTRA never suggests off-protocol foods** — carnivore = zero plant foods ever
- **max_tokens: 16,000** for protocol generation, model: `claude-sonnet-4-6`
- **Never cut Warriors Creed or MESSAGE FROM ANCESTRA** — compress middle sections if needed

---

## CURRENT PHASE

**Phase 1 — Bug Fixes, Backend Polish & Content Completion**

Sessions 1–11 complete. See PHASE-PLAN.md for full checklist.

**Current status (as of Session 11, Apr 24 2026):**
- 6 bugs fixed in live test with Paris Antares
- Next: full test checklist from Session 11 + continue Phase 1 items

---

## TECH STACK

- Pure HTML/CSS/JS — single file architecture
- Claude Sonnet API (`claude-sonnet-4-6`)
- Open-Meteo Geocoding API (free, no key) for sunrise/sunset
- `window.storage` for persistence
- No framework, no build tool

---

## CODE STANDARDS

- Verify every fix works before presenting it
- Never introduce a new bug while fixing another
- Test the golden path after any change
- Read the relevant spec file before building any new feature
- Check SESSION-LOG.md for context on any area of code before touching it
- Single file — be precise with line references when reporting changes
