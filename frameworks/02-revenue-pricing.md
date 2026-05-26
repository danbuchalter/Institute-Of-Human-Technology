# Framework 02 — Revenue & Pricing

**Institute of Human Technology (Pty) Ltd** | Confidential — Founders Only | Updated: May 2026

---

## Pricing Philosophy

IHT is a premium transformation product. The Pioneer Blueprint is not a wellness app subscription — it is closer to:

- A functional medicine consultation series: R5,000–R20,000
- A personal trainer + nutritionist retainer: R24,000–R60,000/year
- A life coaching programme: R10,000–R50,000/year

The Blueprint delivers all of these in one personalised document, enhanced by a daily AI companion. Price accordingly. Never compete on price — compete on depth, accuracy, and transformation.

**Pricing rule:** When in doubt, hold or raise. Discounting trains the wrong pioneer. The Early Pioneer offer is the only structured discount — and it closes hard at 100.

---

## Tier Structure

### Tier 1 — Pioneer Activation (Once-Off)
Blueprint + 12-month dashboard access. No ongoing subscription.

| Region | Price | Notes |
|--------|-------|-------|
| South Africa | R2,499 | Primary market |
| Rest of Africa | $99 USD | Via Paddle |
| International | $129 USD | Via Paddle |

**Includes:**
- Full Pioneer Blueprint Kodex (all 19 sections)
- All 8 protocol documents
- 12-month access to the full dashboard (25 cards)
- 30-Day Integration Path
- Pioneer Tribe community access
- 1 Blueprint regeneration per year

**Excludes:** ANCESTRA AI companion, Monthly Evolution Protocol, AI Product Scanner

**When to sell this tier:** To pioneers who want the Blueprint but aren't ready to commit to a subscription. It is also the entry point — many will upgrade to Sovereign Monthly within 30–60 days once they experience the platform.

---

### Tier 2 — Sovereign Monthly
Full access including ANCESTRA AI companion.

| Region | Price | Notes |
|--------|-------|-------|
| South Africa | R799/month | ~$43 USD |
| International | $45/month | Via Paddle |

**Includes everything in Pioneer Activation, plus:**
- ANCESTRA AI companion (100 messages/day)
- AI Product Scanner (20 scans/day)
- Monthly Evolution Protocol
- Blueprint regeneration every 90 days
- Priority support

**Unit economics at R799/month:**
- Claude API cost per subscriber/month: ~R55–185 (scales with usage)
- Gross margin at full usage: ~77–93%
- Gross margin at average usage: ~88%

---

### Tier 3 — Sovereign Annual (Save 20%)
Best value. Creates committed, low-churn pioneers.

| Region | Price | Effective Monthly | Notes |
|--------|-------|-------------------|-------|
| South Africa | R7,499/year | ~R625/month | Saves R1,089 vs monthly |
| International | $429/year | ~$36/month | Saves $111 vs monthly |

**Same as Sovereign Monthly** + early access to new features.

**Why annual matters:**
- Annuals are 3–4× harder to churn (payment inertia + higher upfront commitment)
- Cash flow: annual payment upfront improves runway significantly
- Target: 30%+ of new subscribers on annual by Month 6

---

### Tier 4 — Practitioner / Tribe Leader
For coaches, health practitioners, and retreat facilitators.

| Package | Price | Per Blueprint |
|---------|-------|---------------|
| 5 Blueprint credits | R8,500 | R1,700 each |
| 10 Blueprint credits | R14,900 | R1,490 each |
| Monthly practitioner plan (unlimited clients) | R3,500/month | Unlimited |

**Includes:**
- White-label Blueprint generation for clients
- Client dashboard access (read-only practitioner view)
- Practitioner admin panel
- Co-branded output

**When to launch:** Month 10–12, once at least 50 pioneer testimonials exist and content is proven. Do not launch to practitioners before the product is battle-tested — practitioners will be the loudest critics if the content is wrong.

---

### Early Pioneer Launch Offer (First 100 Only)
**R1,249 / $64** — Pioneer Activation at 50% off.

- Hard cap at 100 pioneers — genuine scarcity, not fake
- Creates the testimonial base needed for Months 4–12
- Offer closes publicly, with visible counter
- Early pioneers get lifetime status badge in the platform

---

### Add-Ons

| Add-On | Price (ZAR) | Price (USD) |
|--------|-------------|-------------|
| Blueprint Gift Card | R2,499 | $129 |
| Blueprint Printed Kodex (A5 booklet + SA courier) | R450 | SA only |

**Gift cards** are a viral growth lever — birthdays, wellness gifting. Build this in Month 4–5.

---

## Revenue Streams (Priority Order)

1. **Sovereign Monthly subscriptions** — primary, most scalable, highest LTV
2. **Pioneer Activation (once-off)** — top-of-funnel, converts to subscriptions
3. **Sovereign Annual subscriptions** — best unit economics, lowest churn
4. **Practitioner/B2B credits** — high ACV, launches Month 10–12
5. **Blueprint Gift Cards** — organic viral, seasonal peaks
6. **Printed Kodex booklets** — premium add-on, physical touchpoint

---

## Payment Processor Architecture

### South Africa (ZAR)
**Primary: Peach Payments** (peachpayments.com)
- 2.5–3% per transaction
- Best for ZAR, supports EFT + card
- Recurring billing / subscriptions supported
- Integrates with Next.js cleanly

**Alternative: PayFast**
- 2.3–3.5%
- Popular in SA, good for subscriptions
- Backup if Peach Payments has issues

**Setup requirements:** Company bank account, COR 14.3, company registration number.

### International (USD/EUR/GBP)
**Primary: Paddle** (paddle.com)
- 5–8% per transaction
- Acts as Merchant of Record — **handles global VAT and tax compliance across 200 countries automatically**
- Removes the need for per-country VAT registration (critical for international scaling)
- Manages chargebacks on IHT's behalf
- Multi-currency, automatic currency conversion

**Why Paddle over Stripe for international:** At Tier 1 revenue, the 2–3% premium over Stripe is worth the complete elimination of international tax compliance burden. Stripe requires IHT to register for VAT in every country where digital services exceed thresholds. Paddle eliminates this entirely by being the legal seller.

**Do not use Stripe** for international until the operations team is large enough to manage per-country VAT registrations.

### Architecture
```
SA customers     → Peach Payments → ZAR bank account
International    → Paddle         → USD settlement → repatriate within 30 days (SARB FinSurv)
```

---

## Subscription Billing Logic

### New Subscriber Flow
1. Pioneer selects tier on pricing page
2. Payment processor handles checkout (hosted checkout page — never card details on IHT servers)
3. On successful payment:
   - Create `subscriptions` table row: `{ user_id, tier, status: 'active', billing_cycle, next_billing_date, processor, processor_subscription_id }`
   - Unlock appropriate features via `subscription_tier` check in middleware
4. Webhook from processor confirms payment → audit log

### Failed Payment Flow
1. Processor sends failed webhook
2. Email: "Your payment failed — update your card to keep access"
3. Grace period: 3 days (feature access maintained)
4. Day 4: Downgrade to read-only mode (can still see Blueprint, no ANCESTRA/Scanner)
5. Day 7: If still unpaid, subscription marked `lapsed`

### Cancellation Flow
1. Pioneer cancels via account settings
2. Status → `cancelled`, access maintained until billing period end
3. After period end: downgrade to Pioneer Activation tier (retain dashboard access for 12 months from original purchase)
4. Win-back email sequence: Day 3 post-cancel, Day 14, Day 30

---

## Unit Economics

### Per Subscriber (Sovereign Monthly, SA)

| Item | Monthly Cost |
|------|-------------|
| Revenue | R799 |
| Claude API (Blueprint/90 days + ANCESTRA + Scanner) | ~R75–185 |
| Supabase + Vercel (pro-rated) | ~R8–15 |
| Payment processing (2.5%) | ~R20 |
| Resend email | ~R2 |
| **Gross profit** | **~R577–694** |
| **Gross margin** | **~72–87%** |

### Customer Acquisition Cost (CAC) Targets
| Channel | Target CAC |
|---------|-----------|
| Organic (content/social) | R0–R200 |
| Referral programme | R200–R400 |
| Meta Ads | R500–R800 |
| Influencer partnership | R300–R600 |

### Lifetime Value (LTV)

| Scenario | Monthly Retention | 24-Month LTV |
|----------|------------------|-------------|
| Conservative (50% retain 12 months) | — | R9,588 |
| Base (65% retain 18 months) | — | R15,581 |
| Strong (75% retain 24 months) | — | R19,176 |

**LTV:CAC target:** >20:1 on organic channels, >10:1 on paid channels.

---

## Pricing Change Protocol

Any pricing change requires:
1. Both founders agree
2. Existing subscribers given 60 days notice
3. Never retroactively increase prices on active annual subscribers
4. New pricing applies to new subscribers only on day of change
5. Update pricing in: platform UI, Peach/Paddle plans, CLAUDE.md, this framework

---

## Discount & Coupon Policy

| Discount Type | Allowed | Rules |
|---------------|---------|-------|
| Early Pioneer (first 100) | Yes | Hard-coded, hard cap, one-time |
| Referral reward (1 free month) | Yes | System-generated, for referrer only |
| Practitioner bulk pricing | Yes | Pre-approved volume tiers only |
| Ad-hoc / manual discounts | No | Never. Undermines premium positioning. |
| Influencer commission (not discount) | Yes | Affiliate code, full price to end user |
