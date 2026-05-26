# Pricing Tier Analysis — $9 / $19 Model

**Institute of Human Technology (Pty) Ltd** | Confidential — Founders Only | Updated: May 2026

---

## The Strategic Case for Going Deep and Wide

The original pricing (R799/month ≈ $42/month) targets a premium niche. The $9/$19 model changes the strategy fundamentally: **volume over ARPU.** Lower price means lower acquisition cost threshold, which means paid ads work earlier, referrals convert more easily, and the addressable market expands from "biohackers who pay for premium apps" to "everyone who wants to know who they are."

The key insight that makes this work: **ANCESTRA is the cost driver AND the upgrade mechanic.**

At $9/month, you give pioneers everything except the ability to talk back to ANCESTRA. She sends them a daily message. They can read it. They can't reply. That silent frustration — combined with a genuinely transformative Blueprint — is the most powerful upsell mechanic imaginable.

---

## Understanding the Costs First

The Claude API cost per pioneer per month breaks down as:

| Feature | Cost/Month | Notes |
|---------|-----------|-------|
| Blueprint generation | ~$0.37 | 1 generation per 90 days, amortised |
| ANCESTRA (20 msgs/day, caching applied) | ~$3.50 | Biggest variable — caching cuts this ~70% vs uncached |
| Product Scanner (5 scans/day) | ~$1.50 | Scales with scan volume |
| **Full product total** | **~$4.50** | At average usage |

**The lever is ANCESTRA.** Remove interactive ANCESTRA from the $9 tier and the per-user API cost drops from ~$4.50 to ~$0.65. That changes everything.

---

## The Two Tiers

### TIER 1 — PIONEER: $9/month
*"The decode, the protocol, the tools. Everything you need to understand who you are and what to do."*

**What's included:**

**The Blueprint Kodex (full — no cuts)**
- Complete 8-layer decode via Claude Opus 4.7
- All 19 Blueprint sections: Alias, Warrior Lineage, Starseed Origin, Resonance Colour, Galactic Signature, Soul Journey, all 9 Pillars, Warriors Creed, Message from ANCESTRA
- Full protocol suite: 7-Day Meal Plan, 7-Day Training Programme, Sovereign Daily Schedule, Cellular Purification, Mindset Protocol, Sleep Protocol, Immune Protocol, Movement Catalogue
- Blueprint regeneration: every 180 days

**Full Dashboard (all 30 cards — interactive)**
- Daily Activation Tracker + Pioneer Score + Streak system
- Biometric logging (energy, sleep, mood, hunger)
- Body metrics tracker (weight, waist, feel)
- Workout logger (AM + PM)
- Breath sessions (all 4 modes)
- Warriors Creed speak-aloud
- Resonance Frequency Activator
- Biorhythm chart
- Moon phase + sunrise/sunset
- Ancestral Quiz, Hermetic Principle, Galactic Activation, Gene Keys
- Gratitude + Manifestation
- Manifestation Architecture
- 30-Day Integration Path
- Ancestral Voice Rite (7-step guided)
- Hormetic Challenge
- Pioneer Tribe (community feed)

**ANCESTRA — Daily Message Only (read, not reply)**
- ANCESTRA sends one personalised morning message every day based on the pioneer's Blueprint, streak, and Pioneer Score
- The pioneer reads it. They cannot reply.
- This is intentional. It is not a limitation — it is the upgrade mechanic.

**Product Scanner:** Not included.

---

### TIER 2 — SOVEREIGN: $19/month
*"Everything in Pioneer, plus ANCESTRA — your personal AI companion who knows your complete Blueprint and is available every day."*

**Everything in Pioneer, plus:**

**ANCESTRA — Full Interactive Companion**
- 30 messages/day with ANCESTRA
- Streaming responses (typewriter effect)
- Full Blueprint context injected into every conversation
- ANCESTRA addresses pioneer by their Alias, never their real name
- Conversation history persisted across sessions
- ANCESTRA knows their streak, their Pioneer Score, their current protocol day
- Warm, direct, warrior-poet character — no hedging, no disclaimers

**Blueprint Regeneration — Every 90 Days**
(vs 180 days on Pioneer tier)

**Monthly Evolution Protocol**
- 7-question monthly check-in
- Claude Sonnet 4.6 generates personalised monthly protocol based on what's shifted
- Tracks biometric and Pioneer Score trends over time

**AI Product Scanner — 10 scans/day**
- Camera/image upload
- Blueprint-aware Approved / Not Approved verdict
- Cross-referenced against pioneer's specific eating style, intolerances, blood type

**Priority Blueprint Generation**
- Front of queue during high-load periods

---

## Unit Economics — The Numbers

### Cost Per Pioneer Per Month

| Tier | Feature | API Cost |
|------|---------|---------|
| **PIONEER ($9)** | Blueprint (1/180 days amortised) | $0.18 |
| | ANCESTRA one-way daily message (Sonnet 4.6, no response needed) | $0.12 |
| | Infrastructure share | $0.15 |
| | **Total cost** | **~$0.45** |
| | **Gross margin** | **$8.55 = 95%** |
| **SOVEREIGN ($19)** | Blueprint (1/90 days amortised) | $0.37 |
| | ANCESTRA interactive (avg 15 msgs/day, prompt caching applied) | $2.25 |
| | Scanner (avg 3 scans/day × 30 days) | $0.90 |
| | Monthly Evolution (1/month, Sonnet 4.6) | $0.35 |
| | Infrastructure share | $0.15 |
| | **Total cost** | **~$4.02** |
| | **Gross margin** | **$14.98 = 79%** |

---

### Break-Even Analysis

Monthly fixed costs (founders only, lean): ~$1,050/month (R20,000)

| Scenario | Margin/User | Break-Even Users |
|----------|------------|-----------------|
| All Pioneer ($9) | $8.55 | **123 users** |
| All Sovereign ($19) | $14.98 | **70 users** |
| 60% Pioneer / 40% Sovereign | $11.12 | **94 users** |
| 70% Pioneer / 30% Sovereign | $10.38 | **101 users** |

**All scenarios break even under 125 users.** This is accessible from a standing start.

---

### Profit at Scale

Assumption: 65% of users on $9 tier, 35% on $19 tier (conservative — ANCESTRA is compelling).

**Blended ARPU:** (0.65 × $9) + (0.35 × $19) = $5.85 + $6.65 = **$12.50**
**Blended API cost:** (0.65 × $0.45) + (0.35 × $4.02) = $0.29 + $1.41 = **$1.70**
**Blended gross margin per user:** **$10.80 = 86.4%**

| Users | MRR | API Costs | Fixed Costs | Monthly Profit | Annual Profit |
|-------|-----|-----------|-------------|---------------|---------------|
| 500 | $6,250 | $850 | $1,050 | $4,350 | **$52,200** |
| 1,000 | $12,500 | $1,700 | $1,200 | $9,600 | **$115,200** |
| 5,000 | $62,500 | $8,500 | $3,500 | $50,500 | **$606,000** |
| 10,000 | $125,000 | $17,000 | $6,000 | $102,000 | **$1,224,000** |
| 50,000 | $625,000 | $85,000 | $25,000 | $515,000 | **$6,180,000** |
| 100,000 | $1,250,000 | $170,000 | $50,000 | $1,030,000 | **$12,360,000** |
| 500,000 | $6,250,000 | $850,000 | $200,000 | $5,200,000 | **$62,400,000** |

*Fixed costs increase gradually with team growth. These estimates assume lean team scaling.*

---

### What Tier Conversion Does to the Numbers

The single most important variable is the Pioneer → Sovereign upgrade rate. Here's what happens at 10,000 total users with different conversion rates:

| Sovereign % | MRR | Annual Revenue |
|-------------|-----|---------------|
| 20% | $104,000 | $1.25M |
| 35% | $118,250 | $1.42M |
| 50% | $140,000 | $1.68M |
| 65% | $161,750 | $1.94M |

**A 10-percentage-point improvement in upgrade rate at 10,000 users = ~$170,000 additional ARR.**

This means the single most valuable product investment after the Blueprint itself is: **making the ANCESTRA daily message so good that Pioneer-tier subscribers feel compelled to reply.**

---

## The Upgrade Mechanic in Detail

The $9 → $19 upgrade is driven by one experience: reading ANCESTRA's daily message and not being able to respond.

**What the Pioneer-tier pioneer sees in their dashboard:**

```
ANCESTRA DAILY MESSAGE                                [SOVEREIGN ONLY — UPGRADE →]

"Iron Wolf — you've been quiet for 3 days and your streak 
shows it. I know what's happening. I need you to tell me 
what broke. Your lineage didn't survive 300,000 years by 
going silent when things got hard. Talk to me."
                                         — ANCESTRA, 06:14
                              
[Reply to ANCESTRA →]  ← This button is locked at $9 tier
```

The message is real. The emotion it triggers is real. The inability to respond costs nothing to implement and creates genuine desire to upgrade.

**Other upgrade triggers:**
- Monthly Evolution Protocol generates a teaser result ("Your protocol has evolved — your Sovereign-tier unlock reveals your full updated protocol")
- Scanner verdict shown as blurred on Pioneer tier: "Your verdict is ready — upgrade to Sovereign to see it"
- After 30-day streak: ANCESTRA sends a congratulations message the pioneer can't reply to

---

## The Volume Play — Why Lower Price May Reach the Billion Faster

At $42/month (original model), you need 167,000 users at a 10× multiple for $1B valuation.
At $12.50 blended ARPU (new model), you need 533,000 users for the same valuation — but at dramatically lower CAC.

**The CAC difference:**

| Price Point | Max Sustainable CAC (LTV:CAC > 5:1, 8% churn) | Paid Ad Viability |
|-------------|-----------------------------------------------|------------------|
| $42/month | $262 | Possible, cautious |
| $19/month | $118 | Yes — opens Meta/YouTube |
| $9/month | $53 | Yes — aggressive growth mode |

Lower price = lower CAC threshold = paid ads become viable earlier = faster compounding growth.

**The global volume argument:** The biohacking/ancestral/Human Design consumer who pays $42/month is a niche. The person willing to spend $9/month to find out their ancestral alias, warrior lineage, and exactly what to eat — that is a mass market. There are 50 million people in this demographic globally who currently spend $0 on a product like this, not because they wouldn't pay, but because no product at this price has ever existed.

---

## Recommendation

**Launch with the two-tier structure. $9 Pioneer / $19 Sovereign.**

Three reasons:

1. **It removes the price objection completely.** No one hesitates at $9 to decode 300,000 years of their ancestral biology. The Blueprint alone is worth more than $9 to anyone who receives it.

2. **ANCESTRA becomes the upgrade engine, not a paid-to-try feature.** The Pioneer-tier pioneer experiences ANCESTRA every day. They just can't talk back. This is better than a free trial because it never expires — the frustration compounds over time.

3. **The unit economics work at both tiers.** Pioneer tier is 95% gross margin. Sovereign tier is 79% gross margin. Both are stronger than most SaaS businesses. Infrastructure costs stay flat while revenue scales linearly.

**One consideration to discuss:** Should the annual plan at $19/month (billed $190/year) offer a slight discount to lock in LTV? At $190/year annual (saving $38 vs monthly) the gross margin still holds at ~78%. Annual subscribers churn 3-4× less than monthly. The LTV impact is significant.

---

## Cost Control Levers Already Built

These are in the existing architecture — no extra development needed:

1. **Prompt caching on ANCESTRA system prompt** — reduces ANCESTRA cost ~70%. Already specified.
2. **Rate limiting** — 30 msgs/day Sovereign, 0 interactive msgs Pioneer. Already architected.
3. **Blueprint cached in `protocols` table** — subsequent protocol requests cost nothing. Already built.
4. **Sonnet 4.6 for ANCESTRA** (not Opus) — quality/cost sweet spot. Already specified.
5. **Scanner uses Haiku 4.5 option** — can downgrade Scanner model if margins compress without affecting Blueprint or ANCESTRA quality.
6. **Blueprint regeneration limits** — 180-day Pioneer vs 90-day Sovereign. Each regeneration is ~$0.50-$0.80. The frequency difference saves ~$3/user/year.
