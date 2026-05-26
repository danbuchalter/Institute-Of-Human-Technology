# Framework 07 — Operations & Company Setup

**Institute of Human Technology (Pty) Ltd** | Confidential — Founders Only | Updated: May 2026

---

## Founder Roles & Responsibilities

### Jeffrey Tsoutsos — Founder & Vision Lead
**Primary ownership:**
- IHT philosophy, content, and protocol accuracy
- Pioneer relationships and community
- Marketing, social media, and content creation
- Sales — all Practitioner partnerships
- The IHT Roundtable (monthly pioneer community call)
- Product vision and feature prioritisation
- All Claude prompt review and content quality sign-off
- Spokesperson — all interviews, podcasts, media

**Shared with Daniel:**
- Major product decisions
- Pricing changes
- Legal documents
- Hiring decisions
- Investor term sheets

### Daniel Buchalter — Co-Founder & Technology Lead
**Primary ownership:**
- Platform architecture and all technical decisions
- All development (phases 1–7 of build plan)
- Security and data protection
- Infrastructure and DevOps
- Claude API integration and prompt engineering (technical implementation)
- Third-party integrations (Supabase, Vercel, Resend, Peach Payments, Paddle)
- Technical onboarding of contractor developers (when hired)

**Shared with Jeffrey:**
- See above

### Decision Framework

| Decision Type | Authority |
|---------------|-----------|
| Platform technical architecture | Daniel (lead), Jeffrey (input) |
| IHT content and protocol rules | Jeffrey (lead), Daniel (input) |
| Major product features | Both — unanimous |
| Pricing (any change) | Both — unanimous |
| Legal documents | Both — unanimous |
| Marketing campaign (< R5k spend) | Jeffrey |
| Marketing campaign (R5k–R20k spend) | Jeffrey (lead), Daniel (input) |
| Marketing campaign (> R20k spend) | Both — unanimous |
| Hiring | Both — unanimous |
| Contractor engagement (< R10k) | Either founder |
| Contractor engagement (> R10k) | Both — unanimous |
| Investor term sheets | Both — unanimous |

---

## Banking Structure

### Accounts Required

| Account | Bank | Purpose |
|---------|------|---------|
| Business Current Account | TymeBank or Capitec (early stage) | Day-to-day: receive revenue, pay expenses |
| Business Savings Account | Same bank | Tax provisions (27% corporate + VAT buffer) |

**When to upgrade:** Move to FNB Business Evolve when monthly transactions exceed R50,000 and Xero integration is needed for international currency accounts.

### Cash Flow Rules
1. Transfer **27% of every ZAR revenue receipt** to Business Savings immediately — corporate tax provision
2. Transfer **15% of every ZAR revenue receipt** to Business Savings — VAT provision (once VAT-registered)
3. **Never spend tax provisions** — they belong to SARS
4. International USD revenue: repatriate to ZAR within 30 days (SARB FinSurv requirement). Use FNB or Nedbank forex account.

### Signatories
- Both founders are signatories on all accounts
- Either founder can operate the current account independently up to R50,000
- Both founders required for: transfers > R50,000, opening/closing accounts, adding third-party signatories

---

## Accounting & Tax

### Accounting Software: Xero
- Set up from Month 1
- Connect to business bank account (auto-imports transactions)
- Chart of accounts set up by accountant
- Invoice templates created
- VAT tracking enabled from registration
- Shared access: both founders + appointed accountant

### Appointed Accountant
**When to appoint:** Month 1 (before first revenue)
**What they handle:** Monthly bookkeeping, VAT returns, provisional tax submissions, annual financial statements, tax return
**Cost:** R1,500–R3,000/month (SA registered accountant or tax practitioner)
**Requirements:** SAICA or SAIPA registered. Experience with digital/tech startups. Comfortable with Xero.

### Tax Calendar

| Event | When | Amount |
|-------|------|--------|
| Income Tax registration | Within 60 days of incorporation | Free |
| First provisional tax payment | 6 months after financial year start (28 Aug if FY ends 28 Feb) | 50% of estimated annual tax |
| Second provisional tax payment | 12 months after financial year start (28 Feb) | Remaining estimated tax |
| Annual tax return | Within 12 months of FY end | — |
| VAT return (once registered) | Bi-monthly | 15% of taxable turnover |

### Expense Categories (Xero Chart of Accounts)
- Technology & Infrastructure (Supabase, Vercel, Claude API, Resend, domains)
- Legal & Professional (attorney fees, trademark, accounting)
- Marketing & Content (social tools, ad spend, design)
- Office & Admin (insurance, miscellaneous)
- Travel (business travel for partnerships, events)
- Salaries (once hiring begins)
- Shareholder loan repayments

---

## Hiring Plan

### Phase 1: Founders Only (Month 0–10)
Both founders handle all functions. No employees. Contractors used for specific tasks (design, legal).

**Contractor guidelines:**
- All contractors must sign an Independent Contractor Agreement with IP assignment clause
- Pay via invoice, not salary (contractor is responsible for own tax)
- Use for: graphic design, video editing, legal, accounting, specific tech tasks
- Never use contractors for core platform development without Daniel's direct oversight

### Phase 2: First Hire — Community Manager (Month 8–10)
**Role:** Pioneer Support & Community Manager
**Responsibilities:** Pioneer Tribe moderation, support inbox, monthly Roundtable organisation, testimonial collection, social media assistance
**Salary:** R15,000–R22,000/month
**Employment type:** Full-time employee (register for PAYE/UIF/SDL before first salary)
**Hiring criteria:** Has personally experienced the Blueprint and believes in IHT philosophy. Pioneer, not just employee.

### Phase 3: Second Hire — Content Creator (Month 10–12)
**Role:** Short-Form Video Creator
**Responsibilities:** Instagram Reels, TikTok, YouTube Shorts — filming, editing, publishing. Works closely with Jeffrey.
**Salary:** R12,000–R18,000/month
**Employment type:** Employee or long-term contractor (depends on tax advice)
**Hiring criteria:** Proven track record of producing viral health/wellness content. Understands IHT aesthetic.

### Phase 4: Year 2 Hires
| Role | When | Salary (ZAR/month) |
|------|------|--------------------|
| Junior Full-Stack Developer | Q1 2027 | R25,000–R40,000 |
| Operations / Finance Manager | Q2 2027 | R20,000–R30,000 |

**Employment requirements (before first employee):**
1. Register for PAYE/UIF/SDL on SARS eFiling
2. Obtain UIF reference number
3. Draft employment contract (standard SA LRA-compliant contract)
4. Set up payroll processing (Xero Payroll or PaySpace)

---

## Technology Infrastructure Ownership

### Accounts (All Under Company Email)

| Service | Account Email | Who Manages |
|---------|--------------|-------------|
| Supabase | company@[domain].com | Daniel |
| Vercel | company@[domain].com | Daniel |
| Anthropic API | company@[domain].com | Daniel |
| GitHub | organisation account | Daniel (admin), Jeffrey (member) |
| Resend | company@[domain].com | Daniel |
| Peach Payments | company@[domain].com | Both (Daniel technical, Jeffrey commercial) |
| Paddle | company@[domain].com | Both |
| Domain registrar | company@[domain].com | Daniel |
| Xero | company@[domain].com | Both + accountant |

**Critical rule:** No service account should use a personal Gmail or personal email. All service accounts must be under company email. This ensures business continuity if a founder leaves.

### Credentials Management
- All production credentials in environment variables (never in code)
- Password manager: 1Password Business or Bitwarden Business — shared vault for both founders
- Any contractor accessing a system gets a separate account with least-privilege access
- Contractor access revoked immediately on contract completion

### Backup & Business Continuity
- Supabase: Daily automatic backups enabled (Pro plan)
- GitHub: Primary repository. Both founders have maintainer access.
- If Daniel is unavailable: Jeffrey has read access to the codebase and all credentials
- Document all "bus factor" single points of failure quarterly

---

## Operational Cadences

### Daily (Each Founder)
- Check support inbox: respond within 24 hours
- Check Pioneer Tribe: moderate, engage
- Review platform errors (Vercel/Supabase logs): catch issues before pioneers do

### Weekly
- **Monday:** Weekly review call (30 min) — what shipped, what's blocked, priorities
- **Friday:** Weekly metric review — MRR, subscriber count, churn, Claude API cost
- Review and respond to all pioneer support tickets

### Monthly
- **Week 1:** Profit & loss review with accountant
- **Week 2:** IHT Roundtable (Jeffrey leads pioneer community call)
- **Week 3:** Content planning for following month
- **Week 4:** Product roadmap review — what gets built next
- Review Pioneer Tribe for recurring feature requests or content themes
- ANCESTRA conversation summary review — what are pioneers asking about most?

### Quarterly
- Financial review: revenue vs projections, unit economics check
- Legal review: any new compliance requirements?
- Security review: run /security-review on any new features added in the quarter
- Pricing review: is current pricing still optimal?
- Infrastructure review: are we on the right Supabase/Vercel tier for current load?
- Marketing review: CAC, LTV, referral rate — what's working?
- Blueprint quality review: generate 2 test Blueprints (carnivore + omnivore) and manually verify content rules

### Annually
- Full financial year review with accountant
- Tax return submission
- Shareholders Agreement review: any amendments needed?
- Team structure review: is the current team structure optimal for next year?
- Product strategy review: what gets built in the next 12 months?

---

## Customer Support Structure

### Month 0–8: Founders Handle Support
- **Inbox:** support@[domain].com → forwards to both founders
- **SLA:** Respond within 24 hours on business days
- **Jeffrey:** Handles content/protocol/philosophy questions and pioneer relationship issues
- **Daniel:** Handles technical/platform/billing issues
- **Tone:** Personal. Warm. Pioneers are not tickets.

### Month 8+: Community Manager Handles Tier 1
- Tier 1 (Community Manager): General inquiries, billing questions, basic protocol questions, account issues
- Tier 2 (Founders): Complex protocol questions, serious complaints, refund disputes, anything requiring authority

### Support Channels
| Channel | Response Time | Who Handles |
|---------|--------------|-------------|
| support@[domain].com | 24 hours | Founders → CM from Month 8 |
| Pioneer Tribe (in-app) | 48 hours | CM + community self-support |
| ANCESTRA (protocol questions) | Instant (AI) | ANCESTRA handles first line |
| WhatsApp (Early Pioneer group) | Best effort | Jeffrey personally |

### Refund Policy (Operational)
| Situation | Policy |
|-----------|--------|
| Blueprint not yet generated, < 24 hours | Full refund |
| Blueprint generated | No refund (product delivered) |
| Monthly subscription, within 7 days of billing | Full refund |
| Monthly subscription, after 7 days | Pro-rata refund at sole discretion |
| Annual subscription, within 30 days | Pro-rata refund |
| Annual subscription, after 30 days | No refund (can cancel for end of term) |
| Technical failure prevented Blueprint generation | Full refund, always |

---

## B-BBEE Status

- Startup with turnover under R10M = Exempt Micro Enterprise (EME) — automatically Level 4
- If 51%+ Black-owned at any time: automatically Level 2
- Certificate from SANAS-accredited verifier: R2,000–R5,000/year (obtain when pursuing corporate clients or government contracts)
- File this under "nice to have, get when needed" — not urgent for early stage consumer product
