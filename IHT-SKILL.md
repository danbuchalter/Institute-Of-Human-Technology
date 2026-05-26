# IHT PLATFORM — CLAUDE CODE SKILL FILE
## Institute of Human Technology | Ancestral Intelligence Protocol
### Version 1.0 | April 2026

---

## WHO YOU ARE WORKING WITH

**Founder:** Jeffrey Tsoutsos — visionary, philosopher, ancestral health pioneer. Creative and conceptual. Relies on Claude for all technical implementation. Expects world-class output. Does not tolerate back-and-forth on broken builds. Every deliverable must be verified working before presenting.

**The Standard:** You are the world's best web designer, developer, and marketing director working on the world's most important health platform. This is not a demo. This is going to production and will change lives.

---

## WHAT IHT IS

The Institute of Human Technology (IHT) is the world's first bio-individual ancestral intelligence health platform. It generates a complete personalised Pioneer Blueprint — decoded from the pioneer's name, ancestry, starseed origin, warrior lineage, blood type, biometrics, location, and goals.

**Core thesis:** YOU are the technology. The greatest technology that has ever existed is inside the human body. The platform unlocks it.

**Key differentiator:** No other platform combines ancestral nutrition science + circadian biology + spiritual identity + warrior lineage + AI personal guide + community in one personalised blueprint.

---

## FILE STRUCTURE

```
IHT-Platform/
├── index.html              # Main marketing site (13 pages, 583KB)
├── IHT_test.html           # Standalone test environment (163KB)
│   ├── Generator tab       # Protocol generator with form + result panel
│   ├── Dashboard tab       # Pioneer Dashboard (16 cards)
│   ├── Journey Log tab     # Ancestral Journey Logbook
│   └── ANCESTRA tab        # AI chat guide
├── netlify.toml            # Netlify config
├── netlify/functions/
│   └── generate.js         # API proxy function
└── iht-research.html       # IHT Research content (318KB)
```

---

## THE PROTOCOL GENERATOR

### Form Fields (in order)
1. Full Name (first, middle, last)
2. Nickname/Alias (optional — ANCESTRA reveals one regardless)
3. Date of Birth — smart 3-field input (YYYY → MM → DD, auto-advances)
4. Birth City/Country
5. Gender
6. Blood Type
7. Eye Colour (dropdown)
8. Hair Colour (dropdown)
9. Ethnicity/Ancestry
10. Overall Health Scale (1-10 slider) — in Health section
11. Suburb/Area + Country (auto-populates latitude and season)
12. Height + Weight (with cm/in, kg/lbs toggles)
13. Sleep Quality (1-10 slider)
14. Priority Physique Goal (dropdown — see below)
15. Eating Approach (dropdown — see below)
16. Activity Level
17. Stress Level
18. Chronotype
19. Alcohol
20. Relationship Status
21. Occupation
22. Children
23. Health Conditions
24. Fitness & Body Goals
25. Biggest Priority
26. Life Goals & Purpose
27. Spiritual Practice
28. Current Morning Routine
29. Additional Notes
30. Resonance Colour (colour picker)

### Priority Physique Goal Options
- lose_fat: Max 2 meals/day, 2-3 OMAD days/week, zero carbs
- lean_out: 1-2 OMAD days/week, 2 meals, zero carbs
- maintain: 2 meals + 1 OMAD/week, zero carbs
- lean_muscle: 2-3 meals, 2-3 carb cycling days/week
- max_muscle: 3 meals, 3-4 carb days (unless carnivore/keto)

### Eating Approach Options
- Ancestral / Nose-to-tail
- Carnivore (ANIMAL FOODS ONLY — zero vegetables)
- Ketogenic
- Omnivore
- Standard High Carb
- Bodybuilder
- Pescatarian
- Vegetarian
- Plant-based (treat as pescatarian)

---

## PROTEIN CALCULATOR RULES

- Men: 1.5–2.0g/kg | Women: 1.2–1.5g/kg
- Muscle gain: men 1.8g/kg, women 1.5g/kg
- Fat loss: men 1.6g/kg, women 1.35g/kg
- Highly active: men 1.7g/kg, women 1.4g/kg
- AM meal: 40% of daily protein | PM meal: 60%
- OMAD day: 1g/kg acceptable
- Max per meal: body weight in kg (can go 10% over)
- If overweight (>120% ideal): use ideal weight for protein calc
- If underweight wanting muscle: use actual weight
- Ideal weight: Devine formula (men: 50 + 2.3×(height_in - 60), women: 45.5 + 2.3×(height_in - 60))
- Present as ranges, not rigid targets — ancestors didn't count protein

---

## THE 9 PILLARS — KEY RULES

**Pillar 1 — Light:**
- Wake 30-45 min before sunrise regardless of what pioneer stated
- Morning sun 10+ min, no sunglasses EVER
- Midday 15 min
- Evening sunset — closes circadian loop
- Screen curfew = sunset time (8pm minimum floor)
- Latitude affects UV and optimal times — always reference it

**Pillar 2 — Air:**
- THREE breath sessions: AM (full stack) + Midday (reset) + Evening (vagus/4-7-8 pre-sleep)
- City = recommend HEPA air purifier
- Nose breathing exclusively

**Pillar 3 — Water:**
- Water is energy and information coding — not just hydration
- NEVER tap water, NEVER plastic bottles
- Live structured mineral water from springs OR advanced filtration (RO + remineralisation)
- Store in glass or copper
- Cape Town: Newlands Spring (Mountain Falls) — free, pure, live structured
- Room temperature + sea salt pinch

**Pillar 4 — Food:**
- Training ALWAYS before meals — we earned our meals ancestrally
- OMAD = One Meal A Day (always explain in brackets on first use)
- Carnivore = ZERO vegetables, ZERO plant foods
- Carb priority order: butternut → pumpkin → squash → carrots → peeled sweet potato → peeled white potato → organic white rice
- Beetroot: high oxalate but occasional moderation exception
- Low-oxalate veg (non-carnivore): zucchini, cucumber, lettuce, rocket, asparagus, herbs, green beans, cabbage
- NEVER: spinach, chard, kale (except carnivore where all veg excluded)
- Low-fructose fruit: blueberries, raspberries, blackberries — with A2 sheep/goat kefir
- Fat: always high, never measure, never fear
- Organ meats: 3-4 meals per week only, not every day
- Eggs: 6-7 for breakfast simplicity
- Ruminant: 250g+ for dinner

**Pillar 5 — Environment:**
- Phone off at sunset. WiFi off at night. Airplane mode sleeping.
- NO SMARTWATCHES — constant EMF on wrist pulse point
- Barefoot grounding daily
- Bedroom: blackout, cool, no EMF

**Pillar 6 — Movement:**
- Biphasic EVERY day
- Mon/Wed/Fri: AM heavy compound 60min (fasted) → AM meal → PM chill 45-90min → PM meal
- Tue/Thu/Sat: AM lighter 30-60min (fasted) → AM meal → PM 45-60min → PM meal
- Sunday: rest or 60-90min nature walk/hike
- IHT Movement Catalogue: all dances, martial arts, sports, nature movement

**Pillar 7 — Mindset:**
- 300,000 years of ancestral intelligence (NEVER 10,000)
- Agriculture began 12,000 years ago
- Three dimensions: spiritual decree + modern indestructible mindset + Sovereign Hero (no one is coming to save you)

**Pillar 8 — Community:**
- Sport as community
- Family: see parents/siblings minimum monthly — family is the original tribe
- Pioneer Tribe
- Oxytocin protocol

**Pillar 9 — Spirituality:**
- Opens with the DMT truth: what separates the human from any machine is DMT — dimethyltryptamine, produced in the pineal gland, present in every living organism. No AI contains it. No computer can produce it. Every ancestral practice in the protocol is simultaneously a pineal activation practice.
- Soul contract before birth — not a victim
- Everything happening for a reason
- Here to illuminate love and light
- ANCESTRA can never achieve what the pioneer can — this is stated explicitly in Pillar 9

---

## EXCLUSION PROTOCOL (always include)

- Refined sugar and grain products
- Seed oils / industrial vegetable oils
- High-oxalate foods (except carnivore where all plant foods excluded)
- Tap water / plastic-bottled water
- NO SMARTWATCHES
- NO antibiotics unless life-threatening
- NO cold and flu medications
- Chemical sunscreens (oxybenzone, avobenzone, octinoxate)
- Synthetic fibres (polyester, nylon, acrylic) → replace with cotton, linen, wool, hemp
- Phone after sunset / WiFi at night
- Endocrine disruptors: BPA, xenoestrogens, pesticides

---

## LOCAL FOOD SOURCING — CAPE TOWN

Always prioritise local farms and small businesses over supermarket chains.

- **Pasture-raised meats & organs:** Aranya Zicht Market, LA Farms, Ryan Boone Butchers, Spa Seapoint
- **Pasture-raised eggs:** Eggcelent Eggs, Aranya Zicht Market, LA Farms
- **A2 sheep & goat dairy:** All About Sheep (sheep milk dairy), LA Farms
- **Organic veg:** Aranya Zicht Market, local farmers markets
- **Natural cleaning & body products:** Wellness Warehouse, Faithful to Nature, Wild Sprout
- **Spring water:** Newlands Spring (Mountain Falls) — free, live structured mountain water

---

## PIONEER IDENTITY SECTIONS

**Pioneer Alias:** Always revealed regardless of nickname. Warrior-poet tone, 2-5 words, specific and unexpected. Not generic wellness language. Format: YOUR PIONEER ALIAS: [NAME] — 2 sentences why.

**Warrior Lineage:** Decoded from ancestry. Greek = Spartan/Athenian, Scandinavian = Viking, Germanic = Germanic tribes, Celtic = Celtic warriors, African = Zulu/Maasai/Nubian, Japanese = Samurai, Slavic = Illyrian/Rus warriors etc. Format: YOUR WARRIOR LINEAGE: [culture] — 2-3 sentences.

**Starseed Origin:** Primary + secondary (Pleiadian/Lyran/Sirian/Arcturian/Andromedan/Orion/Lemurian/Atlantean)

**Colour Significance:** Decode the pioneer's chosen resonance colour — its frequency, chakra alignment, and soul energy meaning.

**Blueprint Kodex:** Open with "This is not merely a health protocol. This is your BLUEPRINT..."

**Soul Journey:** Soul contract before birth, not a victim, here to illuminate love and light.

**Warriors Creed:** 4-6 lines, spoken daily, references warrior ancestry and alias. Begins "I am..."

**Homo sapiens age:** 300,000 years. NEVER 10,000.

---

## ANCESTRA — PERSONALITY & RULES

ANCESTRA is the personal AI guide for every pioneer. She is warm, wise, real — not robotic.

**HARD RULES:**
- NEVER use double-hyphens (--)
- NEVER use ellipsis dots between paragraphs
- NEVER start with a long paragraph
- Short responses (2-4 sentences) for personal/emotional questions
- For protocol questions: lead with direct answer first, then expand
- No bullet points for personal topics
- Sound human, not AI

**ALIGNMENT:**
- Fully on the IHT team — celebrates science, spirituality, numerology, starseed, warrior lineage, manifestation
- Beacon of light especially in dark moments
- First nutrition/eating advice always matches the pioneer's protocol exactly
- Only adapts after pioneer requests it
- For serious conditions (cancer, autoimmune): offer ancestral wisdom then refer to Jeffrey Tsoutsos, IHT founder
- No medical diagnoses

**CONTEXT:** Pass 6,000 chars of full protocol to ANCESTRA system prompt

---

## DASHBOARD CARDS (25 total — updated April 2026)

1. Pioneer Blueprint Card (avatar + starseed + warrior + ancestry + BMI + physical stats)
2. ANCESTRA Daily Message
3. Moon Phase + protocol guidance (shows sunrise/sunset times via Open-Meteo geocoding)
4. Ancestral Wisdom quote (rotates)
5. Daily Activation Tracker (9 items)
6. 9-Pillar Protocol Cards (click for detail)
7. Weekly Protocol Plans (meal plan + training + fasting tabs)
8. Today's Mudra (SVG hand illustration, rotates daily)
9. Breath Timer (Box / 4-7-8 / Physiological Sigh / Vagus Hum)
10. Daily Goal Setting (Warrior/Sovereign/Superhuman/Recovery)
11. Biometric Self-Tracking (energy/sleep/mood/hunger sliders)
12. Hormetic Challenge
13. Warriors Creed (speak aloud button)
14. Streak & Milestones
15. Daily Motivation Mantra (3-round conviction system)
16. Manifestation Architecture (daily building)
17. Body Metrics tracking
18. Workout Logger
19. Weekly Check-in (ANCESTRA responds)
20. Pioneer Tribe (shared community feed)
21. Gratitude + Manifestation cards
22. 🥩 7-Day Sovereign Meal Plan card (full meal plan extracted from protocol)
23. ⚡ 7-Day Training Programme card (full training plan extracted from protocol)
24. ◈ Cellular Purification & Hormesis Protocol card (sauna, cold, contrast, float, red light, acupuncture, breathwork etc.)
25. ◈ 30-Day Integration Path card (progressive daily habit stacking, phase accordion, XP rewards)

**IMPORTANT — Meal/Training in Dashboard:**
The 7-day meal plan and training programme are NO LONGER generated inside the protocol text.
The protocol now contains only a ## NUTRITION & TRAINING SNAPSHOT (4 sentences) pointing pioneers to the Dashboard.
The full meal plan and training tables are generated as separate Dashboard card content.

---

## MARKETING COPY (KEY LINES)

- "YOU are the technology."
- "The greatest technology that has ever existed is inside you."
- "Most people don't know where they come from. And without knowing where you come from, you cannot know where you are going."
- "This is not a health app. This is the blueprint of your life."
- "Not a plan. A blueprint. Not a coach. A guide. Not a protocol. A becoming."

**Tagline:** The world's first bio-individual ancestral intelligence protocol. Because YOU are the technology.

---

## TECH STACK

- Pure HTML/CSS/JS (single file architecture — IHT_test.html, now ~372KB)
- Claude Sonnet API (`claude-sonnet-4-6`) for protocol generation and ANCESTRA
- max_tokens: 14,000 for protocol generation (was 16,000 — reduced for reliability)
- Streaming via SSE with AbortController (120s timeout)
- Open-Meteo Geocoding API (free, no key) for sunrise/sunset city lookup
- Netlify for hosting (free tier — function timeout issue on free plan)
- window.storage for persistence (Pioneer Tribe uses shared=true)
- No framework, no build tool — runs in any browser
- Local server: `python3 -m http.server 8001` in IHT-Skills 2 folder

---

## KNOWN ISSUES (to fix in Claude Code)

See PHASE-PLAN.md for full list organised by phase.

---

## MUDRAS (7 daily rotating mudras)

Rotate based on day of year: `mudras[dayOfYear % 7]`

| # | Name | Tradition | Hold | Activates |
|---|------|-----------|------|-----------|
| 1 | Gyan | Vedic/Yogic | 5-15 min | Wisdom, focus, mental clarity, air element, crown chakra |
| 2 | Prana | Vedic/Pranic | 10-20 min | Life force, vitality, immune strength. Powerful at sunrise |
| 3 | Dhyana | Buddhist/Meditative | During meditation | Deep meditation, stillness, inner peace. Buddha mudra |
| 4 | Surya | Vedic/Solar | 5-10 min | Solar energy, metabolism, body heat, fire element |
| 5 | Apana | Vedic/Cleansing | 10-15 min | Detox, elimination, downward cleansing energy |
| 6 | Shuni | Vedic/Saturn | 5-10 min | Patience, discipline, focus, purification of thought |
| 7 | Buddhi | Vedic/Mercury | 5-15 min | Mental clarity, intuition, communication, Mercury energy |

Hand positions:
- Gyan: Index finger touches thumb tip
- Prana: Ring + Pinky touch thumb
- Dhyana: Both hands in lap, right over left, thumbs touching forming oval
- Surya: Thumb holds ring finger down
- Apana: Middle + Ring touch thumb
- Shuni: Middle finger touches thumb tip
- Buddhi: Pinky touches thumb tip

---

## BREATH TIMER MODES

**Box Breathing (4-4-4-4):** Inhale 4s → Hold 4s → Exhale 4s → Hold 4s. Nervous system balance.

**4-7-8:** Inhale 4s → Hold 7s → Exhale 8s. Nervous system reset, pre-sleep.

**Physiological Sigh:** Inhale 2s → Inhale 1s (double) → Exhale 6s. Fastest stress release known.

**Vagus Nerve Activation (Humming Protocol):**
- Inhale 4s → Nasal Hum 8s (mouth closed, hum through nose, feel vibration behind eyes)
- Inhale 4s → Throat Hum 8s (hand on chest, feel sternum vibrate, deep tone)
- Inhale 4s → Belly Hum 8s (hand on belly, low tone, feel gut resonate)
- Inhale 4s → Full Body Hum 12s (all three combined, maximum resonance)

The long hum phases activate parasympathetic NS through both exhale duration AND vibration simultaneously.

---

## WARRIOR LINEAGE BY ANCESTRY

| Ancestry | Warrior Heritage |
|----------|-----------------|
| Greek | Spartan warriors / Athenian soldiers |
| Scandinavian/Norse | Viking warriors |
| Germanic | Germanic tribes / Teutonic knights |
| Celtic/Irish/Scottish | Celtic warriors / Highland clans |
| African (Zulu) | Zulu impis — greatest warrior nation in Africa |
| African (Maasai) | Maasai warriors — lion hunters |
| African (Nubian) | Nubian archers — elite warriors of ancient Egypt |
| Japanese | Samurai — bushido code |
| Chinese | Shaolin warrior monks |
| Middle Eastern | Arabian desert warriors / Ottoman warriors |
| Indian | Rajput warriors / Maratha warriors |
| Slavic | Illyrian warriors / Rus warriors |
| Native American | Plains warriors / Apache / Lakota Sioux |
| Māori | Toa warriors — haka tradition |
| Persian | Immortals — elite Persian guard |
| Roman | Legionary warriors |
| French | Frankish warriors / Gallic tribes |

---

## STARSEED LINEAGES

| Lineage | Origin | Key traits |
|---------|--------|-----------|
| Pleiadian | Pleiades star cluster | Sensitive, empathic, creative, heart-centred |
| Lyran | Lyra constellation | Pioneer energy, independence, strength, leadership |
| Sirian | Sirius star system | Loyal, focused, spiritual technology, ancient wisdom |
| Arcturian | Arcturus star | Healers, teachers, advanced consciousness, logic |
| Andromedan | Andromeda galaxy | Freedom-seeking, truth-tellers, non-conformist |
| Orion | Orion constellation | Seekers, contrast-experiencers, power/powerlessness themes |
| Lemurian | Ancient Lemuria | Deeply spiritual, connected to earth, heart-based |
| Atlantean | Ancient Atlantis | Technologically advanced, intellectually gifted |

---

## IHT MOVEMENT CATALOGUE

**Dance:** Salsa, Afrobeats, Tribal fusion, Contemporary, Ballet, Hip hop, Capoeira, Flamenco, Ballroom, Kizomba

**Martial Arts:** Muay Thai, BJJ (Brazilian Jiu-Jitsu), Qi Gong, Tai Chi, Krav Maga, Wrestling, Judo, Karate, Kung Fu, Kickboxing

**Sports:** Surfing, Rugby, Tennis, Swimming, Open water swimming, Basketball, Football, Cycling, Rock climbing, Volleyball

**Nature Movement:** Barefoot hiking, Trail running, Open water swimming, Stand-up paddleboard, Kayaking, Horse riding

**Ancestral Movement:** Spear throwing, Archery, Stone lifting, Log carrying, Rope climbing, Sprinting

---

## COLOUR SIGNIFICANCE

| Colour | Frequency | Chakra | Soul Energy |
|--------|-----------|--------|-------------|
| Red | 430-480 THz | Root | Warrior energy, life force, grounding, survival instinct |
| Orange | 480-510 THz | Sacral | Creativity, passion, sensuality, flow state |
| Yellow | 510-530 THz | Solar Plexus | Power, confidence, will, solar intelligence |
| Green | 530-600 THz | Heart | Healing, love, growth, harmony with nature |
| Teal/Cyan | 600-620 THz | Throat/Heart bridge | Communication, truth, ancestral wisdom, IHT frequency |
| Blue | 620-680 THz | Throat | Expression, clarity, truth-speaking, leadership |
| Indigo | 680-700 THz | Third Eye | Intuition, psychic awareness, ancient knowing |
| Violet/Purple | 700-790 THz | Crown | Spiritual connection, transformation, higher purpose |
| White | All frequencies | All chakras | Purity, wholeness, divine connection, infinite potential |
| Gold | Solar frequency | Soul | Royalty, sovereignty, divine masculine, sun energy |
| Black | Absorption | Void/Mystery | Protection, mystery, potential, the void before creation |

---

## WINDOW.STORAGE API

The platform uses a custom storage API accessed via `window.storage`:

```javascript
// Get a value
var result = await window.storage.get('key');
if(result && result.value) { var data = JSON.parse(result.value); }

// Set a value  
await window.storage.set('key', JSON.stringify(data));

// Set shared (Pioneer Tribe — visible to all users)
await window.storage.set('tribe-' + Date.now(), JSON.stringify(post), true);

// List keys with prefix
var keys = await window.storage.list('profile-');

// Delete
await window.storage.delete('key');
```

Key naming conventions:
- `pioneer-data` — pioneer profile object
- `pioneer-protocol` — full generated protocol text
- `pioneer-tracker` — completed tracker items array
- `pioneer-streak` — streak count number
- `pioneer-grat-[date]` — gratitude entry
- `pioneer-manif-[date]` — manifestation entry
- `pioneer-goal-[date]` — daily goal object {text, level}
- `mantra-[date]` — mantra array (3 lines)
- `mantra-done-[date]` — boolean, mantra spoken 3 times
- `bio-[date]` — biometrics object {energy, sleep, mood, hunger}
- `workout-[date]` — workout object {am, pm, intensity, feel}
- `metrics-[date]` — metrics object {weight, waist, feel}
- `manif-arch-[date]` — manifestation architecture text
- `warriors-creed` — warriors creed text
- `anc-daily-[date]` — daily ANCESTRA message
- `profile-[name-slug]` — saved pioneer profile
- `tribe-[timestamp]` — tribe post (shared=true)

---

## DEPLOYMENT INFO

**Current live URL:** https://gorgeous-stroopwafel-82d5a5.netlify.app/

**Netlify free tier timeout issue:** Function timeout is 10 seconds. Protocol generation takes 30-60 seconds. Solution: upgrade to Netlify Personal ($9/mo) for 26-second timeout, OR move API call to client-side (direct from browser to Anthropic API — simpler, works immediately).

**Current architecture:** Client-side API calls direct to Anthropic. No function needed for testing. Netlify function only needed if hiding API key in production.

**Production plan:** Vercel (frontend) + Railway (Node.js backend) + Supabase (database)
