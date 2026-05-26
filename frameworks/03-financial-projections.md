# Framework 03 — Financial Projections & Unit Economics

**Institute of Human Technology (Pty) Ltd** | Confidential — Founders Only | Updated: May 2026

---

## Pre-Revenue Capital Required

Bootstrap target: both founders fund this from personal capital. No external funding needed to reach break-even.

| Item | Cost (ZAR) | When |
|------|------------|------|
| Company registration (CIPC) | R175 | Month 0 |
| Business bank account setup | R500 | Month 0 |
| Domain names (ancestralai.com, ancestralai.co.za) | R400 | Month 0 |
| Supabase + Vercel (first 3 months) | R3,000 | Months 1–3 |
| Claude API credits (beta testing + Early Pioneer builds) | R5,000 | Months 1–3 |
| Legal: Shareholders Agreement | R8,000–R15,000 | Before any revenue |
| Legal: Privacy Policy + Terms of Service + Medical Disclaimer | R5,000–R10,000 | Before launch |
| Accounting setup + first 3 months bookkeeping | R6,000–R9,000 | Month 1 onwards |
| Marketing materials (design, social media setup) | R5,000–R10,000 | Month 2–3 |
| Trademark filings (3 classes × R590) | R1,770 | Month 1–2 |
| Buffer / miscellaneous | R3,000–R5,000 | Throughout |
| **TOTAL** | **R37,845–R59,870** | |

**Split between founders:** Each founder contributes R19,000–R30,000. Documented as shareholder loans, repayable at first R100k revenue.

---

## Monthly Operating Costs

### Technology (Fixed + Variable)

| Service | Early Stage (0–100 users) | Growth Stage (100–1,000 users) |
|---------|--------------------------|-------------------------------|
| Supabase | $0 (free tier) → $25/month | $25/month (Pro) |
| Vercel | $0 (hobby) → $20/month | $20/month (Pro) |
| Resend (email) | $0 (free) → $20/month | $20/month |
| GitHub | Free | Free–R75/month |
| Domain renewal (amortised) | ~R50/month | ~R50/month |
| Claude API | $50–200/month | $200–800/month |
| **Technology subtotal** | **~R2,500–6,000/month** | **~R5,500–17,000/month** |

### Business (Fixed)

| Item | Monthly Cost (ZAR) |
|------|-------------------|
| Accountant / bookkeeping | R2,000–R3,500 |
| Business bank account fees | R0–R250 (TymeBank free) |
| Business insurance (professional indemnity) | R800–R1,500 |
| Xero accounting software | R499 |
| Marketing (content production, social tools) | R3,000–R8,000 |
| Miscellaneous admin | R1,000 |
| **Business subtotal** | **R7,299–R14,749/month** |

### Total Monthly Fixed Costs
**Early stage:** ~R10,000–R20,000/month
**Growth stage:** ~R15,000–R35,000/month

---

## Break-Even Analysis

**Break-even = monthly fixed costs ÷ gross margin per subscriber**

| Scenario | Monthly Fixed Costs | Gross Margin/Sub | Break-Even Point |
|----------|---------------------|------------------|-----------------|
| Conservative | R45,000 | R580 | **78 subscribers** |
| Base | R35,000 | R620 | **57 subscribers** |
| Lean (founders suppress marketing spend) | R20,000 | R640 | **32 subscribers** |

**Target:** Break-even by November–December 2026 (Month 6–7 post-launch).

---

## Conservative Revenue Projections (ZAR)

### 2026 Projections

| Period | Active Subscribers | MRR | Notes |
|--------|--------------------|-----|-------|
| Months 1–3 (build) | 0 | R0 | Pre-revenue |
| Month 4 (beta pilot) | 5–10 | R3,995–R7,990 | Early Pioneer price R1,249 each (once-off) |
| Month 5 (Early Pioneer) | 10–30 | R7,990–R23,970 | First 100 at 50% off |
| Month 6 (soft launch) | 30–80 | R23,970–R63,920 | Waitlist converted |
| Month 7 | 60–100 | R47,940–R79,900 | Break-even zone |
| Month 8–9 | 100–150 | R79,900–R119,850 | Post break-even growth |
| Month 10–12 | 150–250 | R119,850–R199,750 | Approaching Year 2 targets |

**Q4 2026 ARR target:** R1.2M–R2.4M (100–200 subscribers at R799/month × 12)

### 2027 Projections

| Quarter | Subscribers | MRR | ARR |
|---------|-------------|-----|-----|
| Q1 2027 | 250–400 | R199,750–R319,600 | R2.4M–R3.8M |
| Q2 2027 | 400–600 | R319,600–R479,400 | R3.8M–R5.7M |
| Q3 2027 | 600–800 | R479,400–R639,200 | R5.7M–R7.7M |
| Q4 2027 | 800–1,000 | R639,200–R799,000 | R7.7M–R9.6M |

**Year 2 revenue:** R6M–R10M ARR (ZAR)
**Year 2 profitability:** Strong — costs grow slower than revenue at this scale.

### 2028 Projections (International Expansion)

| Scenario | Subscribers | ARR |
|----------|-------------|-----|
| Conservative | 2,000 ZAR + 500 USD | ~R19M + ~$270k = ~R24M total |
| Base | 3,000 ZAR + 1,500 USD | ~R29M + ~$810k = ~R44M total |
| Strong | 2,500 ZAR + 3,000 USD | ~R24M + ~$1.6M = ~R54M total |

---

## Claude API Cost Model (Critical — Directly Scales with Users)

### Per Pioneer Per Month

| Usage | Cost (USD) | Cost (ZAR at R19/USD) |
|-------|-----------|----------------------|
| Blueprint generation (1 per 90 days) | $0.30–0.80 | R5.70–R15.20 |
| ANCESTRA (avg 20 msgs/day × 30 days, with caching) | $1.50–9.00 | R28.50–R171 |
| Product Scanner (avg 5 scans/day × 30 days) | $0.75–3.00 | R14.25–R57 |
| **Total per subscriber per month** | **$2.55–12.80** | **R48–R243** |
| **Average (realistic mid-usage)** | **~$4.50** | **~R85** |

### At Scale

| Subscribers | Monthly Claude Cost | % of Revenue (Sovereign Monthly R799) |
|-------------|--------------------|-----------------------------------------|
| 100 | ~R8,500 | ~10.6% |
| 500 | ~R42,500 | ~10.6% |
| 1,000 | ~R85,000 | ~10.6% (R799k revenue vs R85k cost) |
| 5,000 | ~R425,000 | ~10.6% |

Claude API costs scale linearly with users — **well within sustainable unit economics** at R799/month revenue per subscriber. Gross margin stays ~88% even at 5,000 subscribers.

### Cost Control Levers (if needed)
1. Prompt caching on ANCESTRA (already built) — reduces repeat system prompt costs by ~70%
2. Rate limiting (already built) — hard cap on ANCESTRA + Scanner
3. Model downgrade option: `claude-haiku-4-5` for Scanner verdicts if margins compress
4. Cache Blueprint-derived context (already built via protocols table)

---

## Funding Strategy

### Phase 1: Bootstrap (Now → Break-Even)
- Target: reach 60–80 subscribers before any external capital
- Capital needed: R38k–R60k (founders' own capital, documented as shareholder loans)
- Timeline: Month 0–7

### Phase 2: Pre-Seed (If Needed — Post-Traction)
- Trigger: growth rate requires marketing spend beyond founder capacity, OR hiring needed before revenue covers it
- Amount: R500k–R2M
- Source: Cape Town angel network, friends and family, wellness industry angels
- Terms: SAFE note or convertible note preferred (avoids valuation debate at early stage)
- Use of funds: Content/marketing acceleration, first hire (Community Manager), practitioner tier build

### Phase 3: Seed Round (Year 2 — If Scaling)
- Trigger: 500+ subscribers, proven LTV:CAC, international demand emerging
- Amount: R5M–R15M
- Source: 4Di Capital, Knife Capital, Endeavor SA, or US pre-seed funds for AI health
- Use of funds: International expansion (Paddle live, USD pricing), team building (3–5 people), infrastructure upgrade

### Government Funding (Non-Dilutive)
Apply for these before any equity round — they don't dilute:
- **SEDA** (seda.org.za) — grants and loan facilitation for early-stage businesses
- **SEFA** — loan funding for small enterprises
- **DTI/dtic** — technology company incentives
- **National Empowerment Fund** — if B-BBEE criteria met (evaluate when company registered)

---

## Tax Provisions

| Tax | Rate | Action |
|-----|------|--------|
| Corporate Income Tax | 27% of taxable profit | Set aside in savings account from first revenue |
| VAT | 15% | Register when turnover exceeds R1M/year. Consider voluntary registration earlier if significant input tax credits |
| PAYE/UIF/SDL | PAYE: marginal; UIF: 2% total; SDL: 1% | Register when first employee hired |

**Cash flow rule:** Transfer 27% of every revenue receipt to the business savings account immediately. Do not wait until year-end to provision.

---

## Key Financial Metrics — Monthly Dashboard

Track these every month from first revenue:

| Metric | Formula | Target by Month 12 |
|--------|---------|-------------------|
| MRR | Active subscribers × ARPU | R120k+ |
| ARR | MRR × 12 | R1.4M+ |
| Net MRR Growth | (New MRR − Churned MRR) / Prior MRR | >15%/month |
| Churn Rate | Cancelled subs / Active subs | <8%/month |
| LTV | ARPU / Churn Rate | >R6,000 |
| CAC | Total acquisition spend / New subs | <R800 |
| LTV:CAC | LTV / CAC | >10:1 |
| Gross Margin | (Revenue − COGS) / Revenue | >80% |
| Claude API as % Revenue | API spend / Revenue | <15% |
| Runway | Cash balance / Monthly burn | >6 months always |
