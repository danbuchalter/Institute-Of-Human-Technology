# Phase 6 — Frontend Polish & Design System

**Status:** Not started
**Prerequisite:** Phases 1–5 functionally complete. All features work before design polish begins.

**Goal:** Apply the final IHT visual identity across all pages. Every pioneer's dashboard feels uniquely theirs — their Resonance Colour is the visual signature that threads through their whole experience.

**Design tokens are confirmed** — see the Design Tokens section in `CLAUDE.md`. Nothing in Phases 1–5 is coupled to the design system, so Phase 6 applies the final visual identity without rework of previous phases.

---

## Brand Identity — RealΛI

Master brand is **RealΛI** (read "Real AI" — Ancestral Intelligence — strategic reframe of "AI"). Tagline: *"You are the technology."*

**Two-tier mark system:**
- **Λ (bare lambda)** — icon mark. ~65° apex, uniform monoline, square caps, no crossbar. Used at favicon scale, App Store icon, Pioneer Card top-left, ANCESTRA chat avatar, Decoder loading state. White on black, or cyan with drop-shadow glow on dark surfaces.
- **RealΛI (wordmark)** — Cinzel uppercase 3.5px tracking. Λ replaces the "A" between "Real" and "I". Cyan accent on Λ + final I. Used in nav, hero lockups, Blueprint cover, footer/credit lines.
- **Sovereign Glyph (content seal)** — gold hexagonal ring + vertical/horizontal axes + cyan-white heart core. Reserved for content provenance: Pioneer Card, Blueprint cover, Day-30 Certificate. Marks "this is your authored ancestral artefact."

**Modern tech-feel layer:**
- `lamGlitch` keyframe animation — RGB channel split — cyan glow resolution, 0.55s, plays once on mount in hero brand block
- `decodeLamPulse` — same glitch loop applied to Λ during the "decoding your biological source code" loading state
- `scanLines` — animated 1.6s linear cyan scanline pattern overlay during AI processing states (decoder, ANCESTRA think states)
- Cyan = AI/decoder/processing signal · Gold = ancestral/pioneer/content signal

---

## Design System Tokens

### Colours (base — CSS custom properties + Tailwind config)
```css
--k: #0f172a;       /* Deep navy — primary dark / page background */
--w: #ffffff;       /* White */
--cy: #00c8b4;      /* IHT Teal — primary accent */
--gold: #b8860b;    /* Ancestral Gold — secondary accent */
--pu: #7c3aed;      /* Purple — spiritual/breath elements */
--gr: #16a34a;      /* Green — success/nature */
--rd: #dc2626;      /* Red — warning/error */
--grey5: #f8fafc;   /* Light page background variant */
--grey4: #e2e8f0;   /* Borders */
--grey3: #cbd5e1;   /* Secondary borders */
--grey2: #94a3b8;   /* Muted text */
--grey: #64748b;    /* Secondary text */
--cy-l: rgba(0,200,180,.1);
--gold-l: rgba(184,134,11,.1);
--pu-l: rgba(124,58,237,.1);
```

```js
// tailwind.config.ts
colors: {
  iht: {
    navy: '#0f172a',
    teal: '#00c8b4',
    'teal-light': '#33d6c4',
    gold: '#b8860b',
    'gold-light': '#d4a017',
    purple: '#7c3aed',
    green: '#16a34a',
    red: '#dc2626',
    'grey-5': '#f8fafc',
    'grey-4': '#e2e8f0',
    'grey-2': '#94a3b8',
    grey: '#64748b',
  }
}
```

### Fonts
```
Hero / display headings: Cinzel Decorative (landmark titles — Ancestral Alias, Pioneer Code)
Section headings: Cinzel (all other headings — NOT Playfair Display)
Body: Inter (readable body text, UI)
Protocol output body: Lora (long-form protocol and soul journey text)
Timestamps / code / hex values: JetBrains Mono
```
Load via `next/font/google`. Note: Playfair Display is NOT used — all headings use Cinzel or Cinzel Decorative.

### Resonance Colour (per-pioneer dynamic)
The pioneer's `resonance_colour_hex` is used as a CSS custom property (`--resonance`) set on the dashboard root. All components reference `var(--resonance)` for:
- Top resonance bar across dashboard header
- Pioneer Score bar fill
- Checklist completion tick colour
- Streak number text
- Milestone unlock modal background (20% opacity)
- ANCESTRA message bubble border

Never use the resonance colour for body text (accessibility) or as large solid background fills.

---

## Deliverables Checklist

### 1. Tailwind Config
- [ ] Add IHT colour tokens (above)
- [ ] Add font families (Cinzel Decorative, Cinzel, Inter, Lora, JetBrains Mono)
- [ ] Add IHT-specific component classes via `@layer components` (`.iht-card`, `.iht-btn-primary`, `.iht-btn-ghost`)
- [ ] Set resonance colour CSS variable on dashboard layout wrapper

### 2. Global Styles & Typography
- [ ] `app/globals.css` — IHT base styles, custom scrollbar (dark), selection colour (gold)
- [ ] Heading hierarchy: `h1` → Cinzel Decorative 48px, `h2` → Cinzel 32px, `h3` → Cinzel 24px
- [ ] Body: Inter 16px, line-height 1.6
- [ ] Pioneer Code / hex values: JetBrains Mono 13px

### 3. Component Library (build only what's needed)
- [ ] `IHTCard` — dark card with subtle border and optional gold top accent bar
- [ ] `IHTButton` — primary (gold fill), ghost (gold outline), danger
- [ ] `ResonanceColourSwatch` — colour block with hex + THz label
- [ ] `VerdictBadge` — APPROVED (green) / NOT APPROVED (red) pill
- [ ] `PioneerScoreBar` — filled bar in resonance colour
- [ ] `ChecklistItem` — animated tick with strike-through on completion
- [ ] `MilestoneModal` — full-screen celebration overlay in resonance colour
- [ ] `Skeleton` — dark skeleton loaders for all data states
- [ ] `StreakCounter` — flame emoji + day count
- [ ] `LambdaMark` — inline SVG Λ icon (used everywhere the icon mark appears); props: size, colour, glow
- [ ] `RealAIWordmark` — RealΛI wordmark with inline Λ SVG; props: size, variant (dark/light)
- [ ] `SovereignGlyph` — gold hex + axes + cyan heart SVG; for Pioneer Card, Blueprint cover, Day-30 Certificate only
- [ ] `DecoderLoadingScreen` — 10-second branded ritual: phases 0–7s, countdown 7→3/8→2/9→1/10→DECODED; animated Λ pulse + scanline overlay; stream buffered until 10s elapsed AND content available
- [ ] `ThresholdPage` — full-screen initiation screen with 4 woven invitations, IHT mark top-left, RealΛI mark top-right
- [ ] `NinePillarsCover` — full-width cover/manifesto section displayed above the 9 Pillars grid; contains: AI brand mark (Λ + I lettermark) top-left, celestial divider (moon/sun/stars SVG) centred, manifesto copy; gold-on-navy treatment
- [ ] `PillarGlyph` — 9 individual SVG line-glyphs (one per pillar), rendered in gold-tinted circles; used as pillar identifiers on cover and pillar pages
  - Pillar 1 Light: sun rays glyph
  - Pillar 2 Air: wind wave glyph
  - Pillar 3 Water: water drop glyph
  - Pillar 4 Food: flame/nourishment glyph
  - Pillar 5 Environment: tree/roots glyph
  - Pillar 6 Movement: lightning bolt glyph
  - Pillar 7 Mindset: eye/third-eye glyph
  - Pillar 8 Community: interlocked circles glyph
  - Pillar 9 Spirituality: pineal/diamond glyph

### 3b. Blueprint Display — Section Order
When rendering the decoded Blueprint:
- **YOUR NATIONAL FLAME** appears after Warrior Lineage, before Human Design — not in Pillar 9
- **Pillar 5 Environment** renders with `### ` subheadings: HOME CAVE / ENVIRONMENTAL TOXIN EXCLUSION LIST / CELLULAR PURIFICATION & HORMESIS / OCCUPATION ADAPTATION
- **Pillar 2 Air** renders HEPA H13+ as a dedicated 5th protocol bullet (not embedded in a paragraph)
- All Blueprint `### ` headings must render as actual heading tags (not bold text) — use `remark`/`react-markdown` with heading component overrides

### 4. Page-Level Redesigns
Apply design system to every page built in Phases 1–5:

- [ ] Auth pages (signup, login, verify-email, reset-password) — minimal, dark, centred card layout
- [ ] Onboarding questionnaire — step indicator in gold, progress bar, clean step cards
- [ ] Blueprint decoding screen — animated pulsing resonance colour orb, "The Decoder is reading your Blueprint..."
- [ ] Pioneer Dashboard — full redesign with resonance bar, serif Alias, all widgets styled
- [ ] ANCESTRA chat — message bubbles, resonance colour for pioneer bubble border, ANCESTRA avatar
- [ ] Protocols Tab — tabbed interface, styled day cards for meal/training plans
- [ ] Pillars pages — emoji headers matching Netlify prototype, styled content blocks
- [ ] Journal / Akashic Log — clean writing interface, muted background
- [ ] Progress Map — timeline with resonance colour dots
- [ ] Scanner — large camera icon, verdict card with bold colour

### 5. Navigation
- [ ] Persistent sidebar (desktop) / bottom nav bar (mobile) matching the 13-item nav from the Netlify prototype
- [ ] Nav items: Home · Protocol · 9 Pillars · Origins · Manifestation · Knowledge · Research · Technology · Ancestry · Daily Hub · Guide Chat · Account · Pricing
- [ ] Active state: gold left border (sidebar) / gold dot (mobile)
- [ ] Resonance colour used as the active indicator colour

### 6. Animations (Framer Motion)
- [ ] Blueprint sections fade in with stagger on dashboard first load
- [ ] Checklist item tick: spring scale animation on completion
- [ ] Pioneer Score: number count-up animation
- [ ] Milestone modal: full-screen sweep in resonance colour
- [ ] Page transitions: fade between dashboard sections
- [ ] Decoding screen: pulsing orb animation

### 7. PWA Setup
- [ ] `app/manifest.ts` (Next.js 15 App Router web manifest) — name: "RealΛI", short_name: "RealΛI"
- [ ] `public/icons/` — app icons at 192×192, 512×512 using the bare Λ mark (white stroke on pure black background)
- [ ] `next-pwa` or manual service worker for offline shell caching
- [ ] "Add to Home Screen" prompt on mobile (after 3rd visit)
- [ ] Splash screen: pure black background (`#000000`), white Λ mark centred
- [ ] `apple-mobile-web-app-title`: "RealΛI"
- [ ] Theme colour: `#0f172a` (deep navy)

### 8. Responsive Audit
Test all pages at:
- [ ] 375px (iPhone SE)
- [ ] 390px (iPhone 14)
- [ ] 768px (iPad)
- [ ] 1024px (iPad landscape / small laptop)
- [ ] 1280px (desktop)
- [ ] 1920px (large desktop)

No horizontal scroll at any breakpoint. Touch targets minimum 44×44px.

### 9. Accessibility Audit
- [ ] WCAG AA contrast on all text/background combinations (gold on dark = ✓, resonance colour on dark = verify per pioneer)
- [ ] All interactive elements keyboard accessible
- [ ] Focus indicators visible
- [ ] `aria-label` on icon-only buttons
- [ ] Screen reader test on dashboard and ANCESTRA chat

---

## Verification

- [ ] Log in as two different pioneers → dashboards show two different Resonance Colours throughout
- [ ] Install as PWA on iOS + Android → works correctly
- [ ] All pages responsive at 375px, no overflow
- [ ] WCAG contrast checker passes on gold/dark and cream/dark pairs
- [ ] Lighthouse score: Performance ≥ 85, Accessibility ≥ 90, Best Practices ≥ 90
- [ ] IHT Teal and Ancestral Gold both pass WCAG AA contrast on navy background
- [ ] `npx tsc --noEmit` — 0 errors

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout -b phase-6/design-system` (from updated `main` after Phase 5 merge)
2. **Commit as you go:** `feat(phase-6): tailwind config + design tokens`, `feat(phase-6): component library`, `feat(phase-6): page redesigns`, `feat(phase-6): animations + PWA`, etc.
3. **Before pushing:** `npx tsc --noEmit` (0 errors)
4. **Push:** `git push -u origin phase-6/design-system`
5. **Run `/review`** — fix all findings before PR
6. **Manual Lighthouse audit:** Performance ≥ 85, Accessibility ≥ 90, Best Practices ≥ 90
7. **Open PR:** Title = `Phase 6 — Frontend Polish & Design System`
8. **PR body:** what was built, link to this plan file, Lighthouse scores, screenshots of dashboard at 375px and 1280px
9. **Review + approve** (both founders — design sign-off required from both)
10. **Squash merge to `main`** → delete branch
