# Framework 06 — Legal & Compliance

**Institute of Human Technology (Pty) Ltd** | Confidential — Founders Only | Updated: May 2026

---

## Legal Status Tracker

| Document | Status | Deadline | Responsible |
|----------|--------|----------|-------------|
| Company registration (CIPC) | NOT DONE | May 2026 | Both founders |
| Business bank account | NOT DONE | May 2026 | Both founders |
| Shareholders Agreement | NOT DONE | BEFORE any revenue | Both founders + attorney |
| Privacy Policy | NOT DONE | Before any pioneer data collected | Both founders + attorney |
| Terms of Service | NOT DONE | Before public launch | Both founders + attorney |
| Medical Disclaimer | NOT DONE | Before public launch | Both founders + attorney |
| Income Tax registration (SARS eFiling) | NOT DONE | Within 60 days of incorporation | Both founders |
| Trademark — "Ancestral AI" + ΛI mark | NOT DONE | Month 1–2 | Both founders |

**Nothing launches until all items above are complete.** Data collection without a Privacy Policy is illegal. Revenue without a Shareholders Agreement creates catastrophic founder dispute risk.

---

## Company Registration

### Step 1 — Name Reservation
- Portal: bizportal.gov.za → "Reserve a Name"
- Search: "Institute of Human Technology"
- Fee: R50
- Reservation valid: 6 months

### Step 2 — Register Company
- Entity type: Private Company (Pty) Ltd
- Company name: Institute of Human Technology
- Fee: R175
- Timeline: 5–10 business days
- MOI: Standard CoR15.1A template

**Information required:**
- Registered South African physical address
- Both directors' full names, SA ID numbers, nationality, residential address
- Director contact email addresses

**Documents needed:**
- Certified copy of each director's South African ID
- Proof of residential address (utility bill or bank statement, < 3 months old)

**Outcome:**
- Company Registration Number
- Certificate of Incorporation (CoR 14.3) — required for everything else

### Steps After Registration (Sequence)

| Action | Where | Deadline |
|--------|-------|----------|
| Open business bank account | TymeBank / Capitec | Within 30 days |
| Register for Income Tax | SARS eFiling (efiling.sars.gov.za) | Within 60 days |
| Register for VAT | SARS eFiling | When annual turnover exceeds R1M |
| Register for PAYE/UIF/SDL | SARS eFiling | When first employee hired |
| Sign Shareholders Agreement | Commercial attorney | Before first revenue |

---

## Shareholders Agreement — Non-Negotiable Clauses

Draft with a commercial attorney. Cost: R8,000–R15,000. Worth every rand.

| Clause | What it covers | Why it matters |
|--------|---------------|----------------|
| Equity split | 50% Jeffrey, 50% Daniel | Documented, unambiguous |
| Founder roles | Vision Lead vs Technology Lead | Defines decision authority |
| 4-year vesting, 1-year cliff | Both founders vest over 4 years | Protects against one founder leaving early with full equity |
| IP assignment | All IP created for IHT belongs to the company | Prevents either founder claiming ownership of the platform |
| Decision thresholds | What requires unanimous vs majority consent | Prevents deadlock on operational decisions |
| Restraint of trade | Founders cannot compete for 2 years post-exit | Protects IHT's business after any departure |
| Drag-along / tag-along | Rights on share transfers | Standard investor protection |
| First right of refusal | On share sales | Prevents unknown third parties acquiring shares |
| Deadlock resolution | Mediation → arbitration mechanism | Prevents company paralysis if founders disagree |
| Shareholder loan repayment | Pre-revenue capital contributed by each founder | Protects founder capital contributions |

**The vesting cliff means:** If either founder leaves within the first year, they leave with 0% equity. After 1 year, vesting begins at 25% of their total allocation, then 1/36th per month for the following 3 years.

---

## Privacy Policy — Key Requirements

Must be drafted before any pioneer data is collected. POPIA (Protection of Personal Information Act) is the applicable South African law. GDPR applies to EU residents.

### What Must Be Covered

| Section | Content Required |
|---------|-----------------|
| Data controller | Institute of Human Technology (Pty) Ltd, registered address, contact email |
| What data is collected | Name, email, birth date, health/biometric data (eating style, sleep, health conditions etc.) |
| Why it's collected | To generate the Pioneer Blueprint Kodex and provide the IHT platform services |
| Legal basis | Consent (explicit, at signup) |
| How it's stored | Supabase (PostgreSQL), hosted on infrastructure in South Africa / EU |
| Who it's shared with | Anthropic (for Claude API calls — data processed to generate Blueprint). Resend (email delivery). No selling of data. |
| Retention period | Active account + 2 years after account closure, then deletion |
| Pioneer rights | Right to access, right to correction, right to deletion ("right to be forgotten") |
| Health data handling | Health conditions, blood type, biometrics treated as special category data — never logged in server logs, never shared with third parties |
| International transfers | Claude API data processed by Anthropic (US entity) — covered under Anthropic's GDPR/POPIA data processing terms |
| Contact for data requests | privacy@[domain].com |

### POPIA-Specific Requirements
- Appoint an Information Officer (one of the founders initially)
- POPIA Manual publicly available (can be a page on the website)
- Data subjects (pioneers) must be able to request deletion of all their data
- Health data is special category — requires explicit, specific consent (not bundled with T&Cs)
- Data breach notification: POPIA requires notification to the Information Regulator and affected persons within a reasonable time

---

## Terms of Service — Key Clauses

Must exist before public launch.

| Clause | What it says |
|--------|-------------|
| Service description | What IHT provides — the Blueprint, ANCESTRA, dashboard, protocols |
| Educational purpose | IHT is for educational/informational purposes only — not medical advice |
| Medical disclaimer (in full) | See below — must be prominent and unambiguous |
| User obligations | Pioneer must be 18+, provide accurate information, not misuse the platform |
| Intellectual property | IHT owns all platform IP. Pioneer owns their own data. |
| Subscription and billing | Billing cycles, cancellation policy, refund policy |
| Refund policy | Blueprint generated (process started) = no refund. Blueprint not yet generated = full refund within 24 hours. Monthly subscription = pro-rata refund within 7 days of any billing cycle start. Annual = pro-rata refund within 30 days. |
| Limitation of liability | IHT is not liable for health outcomes resulting from protocol application |
| Termination | IHT can suspend accounts that violate T&Cs |
| Governing law | Republic of South Africa |
| Dispute resolution | Cape Town courts have jurisdiction |

---

## Medical Disclaimer (Non-Negotiable)

**Must appear:**
- On the pricing/landing page (above fold)
- At the end of every Blueprint and protocol document
- In the footer of every dashboard page
- In the Terms of Service
- In the Privacy Policy introduction
- In every email that contains protocol content

**Exact wording (do not change without legal review):**
> "The Pioneer Blueprint Kodex and all IHT protocols are for educational and informational purposes only. They do not constitute medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional before making changes to your diet, exercise, or supplement routine. IHT is not liable for any health outcomes resulting from the application of these protocols."

**For serious conditions** (cancer, autoimmune, chronic illness): ANCESTRA should offer ancestral wisdom and then explicitly recommend consulting Jeffrey Tsoutsos (as an IHT consultation, not a substitute for medical care) or a qualified healthcare professional.

---

## Intellectual Property

### What IHT Owns
- The ΛI logomark and "Ancestral AI" brand name
- The Pioneer Blueprint Kodex structure and framework (19-section architecture)
- The 8-layer data model
- The IHT content rules and protocol architecture (protein calculators, meal frequency rules, etc.)
- The ANCESTRA AI companion framework and system prompt architecture
- All platform source code (assigned to company via IP clause in Shareholders Agreement)

### Trademark Registration

**File at:** trademarks.cipc.co.za

| Mark | Classes | Fee |
|------|---------|-----|
| "Ancestral AI" | Class 9 (software), Class 42 (technology services), Class 44 (health services) | R590 × 3 = R1,770 |
| ΛI logomark | Class 9, Class 42, Class 44 | R590 × 3 = R1,770 |

**Total filing fees:** R3,540 (CIPC fees only, attorney drafting additional)
**Timeline:** 12–18 months for registration
**File early** — trademark priority is based on filing date, not registration date.

### Copyright
Platform source code, Blueprint Kodex structure, ANCESTRA system prompt, and all original written content are automatically protected by South African copyright law from creation. No registration required.

### Ensuring IP Stays with the Company
- Shareholders Agreement IP assignment clause covers founders
- All contractor work must include IP assignment in contract: "All work product created under this agreement is the exclusive property of Institute of Human Technology (Pty) Ltd."
- Never use contractors without a signed contract with IP assignment. Not even for small jobs.

---

## POPIA Compliance Checklist

IHT processes special category data (health conditions, blood type, biometrics). This requires extra care.

| Control | Implementation | Status |
|---------|---------------|--------|
| RLS on all database tables | auth.uid() = user_id — users can only see their own data | Built in Phase 1 |
| No health data in server logs | Health conditions, blood type, biometrics stripped from all log statements | Built in Phase 1 |
| Explicit health data consent | Separate checkbox at questionnaire health step | Required at build |
| Data deletion capability | "Delete my account and all data" option in account settings | Required at build |
| Data export capability | "Download my data" option in account settings | Required at build |
| Information Officer appointed | One of the founders until first operations hire | Before launch |
| POPIA Manual published | Available on website | Before launch |
| Breach notification process | Documented: who does what within 72 hours of discovering a breach | Before launch |
| Anthropic data processing agreement | Review Anthropic's enterprise DPA to ensure POPIA compliance for Claude API calls | Before launch |
| Supabase DPA | Review Supabase's data processing agreement | Before launch |

---

## Data Breach Response Protocol

If a breach is discovered:

1. **Within 1 hour:** Founders notified immediately. Platform access restricted if necessary.
2. **Within 24 hours:** Scope assessed. What data? Which users? How many?
3. **Within 48 hours:** Root cause identified. Patch deployed or access revoked.
4. **Within 72 hours:** Notify Information Regulator (South Africa) if personal data of any pioneer is involved.
5. **Within 72 hours:** Notify affected pioneers by email. Be transparent. Explain what happened and what was done.
6. **Post-incident:** Full post-mortem. Add to security hardening log.

**Contact for Information Regulator:** inforeg.org.za

---

## Insurance

| Type | Why | When |
|------|-----|------|
| Professional Indemnity | Covers legal claims arising from protocol advice causing alleged harm | Before public launch |
| Cyber Liability | Covers costs of data breach — notification, legal defence, regulatory fines | Before public launch (optional early, required at 500+ subscribers) |
| Directors & Officers | Covers founder personal liability for company decisions | Year 2 if seeking investment |

**Provider options (SA):** Santam, Outsurance Business, Discovery Business Insurance.
**Professional Indemnity cost estimate:** R800–R1,500/month for a digital health platform.

---

## International Compliance (From Month 8+)

When selling to EU/UK/US:

| Regulation | Applies | Required |
|------------|---------|---------|
| GDPR (EU/UK) | Any pioneer in EU/UK | Privacy Policy with GDPR-specific rights. Data Processing Agreement with Supabase + Anthropic. |
| CCPA (California) | California residents | "Do Not Sell My Data" option. Not urgent until US marketing spend starts. |
| FTC Health Claims | US market | All US-facing marketing must comply with FTC guidance on health claims. No disease cure claims. |

**Paddle as Merchant of Record** handles international tax compliance (VAT, GST) — no additional action needed for payment compliance in international markets.
