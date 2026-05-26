# Phase 1 — Foundation

**Status:** Not started
**Goal:** Working auth, full database schema with RLS, onboarding questionnaire that saves to the DB, and an end-to-end Blueprint generation pipeline (submit → async Claude generation → email → dashboard redirect).

Nothing built in this phase is throwaway. Schema, RLS, and the generation pipeline are foundation — they cannot be migrated later without data loss risk.

---

## Deliverables Checklist

### 1. Project Scaffold
- [ ] `npx create-next-app@latest` — TypeScript, Tailwind, App Router, no src-dir, `@/*` import alias
- [ ] Install core dependencies (see below)
- [ ] Configure Tailwind with IHT base tokens (colours, fonts — functional only, not polished)
- [ ] Set up environment variable files (`.env.local.example` committed, `.env.local` gitignored)
- [ ] Initialise git repository

**Dependencies to install:**
```
@supabase/supabase-js @supabase/ssr
@tanstack/react-query @tanstack/react-query-devtools
zod
resend
@anthropic-ai/sdk
```

### 2. Supabase Setup
- [ ] Create Supabase project (do this in the Supabase dashboard)
- [ ] `supabase init` in project root
- [ ] `lib/supabase/client.ts` — browser client (`createBrowserClient`)
- [ ] `lib/supabase/server.ts` — server client (`createServerClient` with cookie handling)
- [ ] `middleware.ts` — auth session refresh + route protection (redirect unauthenticated users from `/dashboard/*` and `/onboarding` to `/login`)

### 3. Database Schema
Run all migrations via `supabase db push` or the Supabase dashboard SQL editor.

**Migration 001 — Core tables:**
```sql
-- Enums
create type blood_type_enum as enum ('O+','O-','A+','A-','B+','B-','AB+','AB-','Unknown');
create type hd_type_enum as enum ('Generator','Manifesting Generator','Projector','Manifestor','Reflector');
create type blueprint_status_enum as enum ('pending','generating','complete','failed');
create type scan_verdict_enum as enum ('approved','not_approved');

-- pioneer_profiles
create table pioneer_profiles (
  user_id uuid primary key references auth.users(id) on delete cascade,
  -- Frequency layer (names)
  first_name text not null,
  middle_name text,
  last_name text not null,
  nickname_alias text,
  -- Biological layer
  gender text,
  blood_type blood_type_enum,
  eye_colour text,
  hair_colour text,
  -- Ancestral layer
  ethnicity text,
  maternal_lineage text,
  paternal_lineage text,
  grandparental_region text,
  -- Astrological layer
  birth_date date not null,
  galactic_signature jsonb, -- {kin, seal, color, power, tone, toneName, tonePower, full} — auto-calculated from birth_date
  -- Energetic layer
  hd_type hd_type_enum, -- NULL unless pioneer has had an official HD reading — never derive or guess
  -- Biometric layer
  height_cm numeric,
  weight_kg numeric,
  activity_level text,
  training_style text,
  physique_goal text,   -- lose_fat | lean_out | maintain | lean_muscle | max_muscle
  sleep_quality integer check (sleep_quality between 1 and 10),
  sleep_duration numeric,
  libido_score integer check (libido_score between 1 and 10),
  stress_level integer check (stress_level between 1 and 10),
  gut_health text,
  chronotype text,
  health_conditions text[],
  health_goals text[],
  eating_style text,    -- ancestral | carnivore | ketogenic | omnivore | pescatarian | vegetarian | plant_based | bodybuilder | standard_high_carb
  intolerances text[],
  food_aversions text[], -- foods pioneer will not eat (aversions ≠ intolerances); Claude substitutes ancestrally-equivalent alternatives
  alcohol text,
  relationship_status text,
  occupation text,
  children text,
  children_count integer,
  children_detail jsonb,      -- JSON array: [{label, age, gender}] — used to name children individually in protocols
  spiritual_practice text,
  modality_access text[],
  morning_routine text,
  additional_notes text,
  health_priorities text[],
  -- New fields from Sessions 21-22
  nationality text,           -- flag-emoji + label format e.g. "🇿🇦|South African"
  birth_time text,            -- optional HH:MM
  spirit_animal text,         -- free-text + 61-species datalist
  smoking_vaping text,        -- none | smoke | vape | both | quitting
  body_notes text,            -- supplements/medications/diagnoses (separate from additional_notes)
  foundations text,           -- comma-separated early-life imprints (15-chip multi-select)
  phone_night text,           -- airplane_room | airplane_bedside | normal_room | normal_bedside | under_pillow | on_body
  menstrual_cycle text,       -- conditional on Female: regular_strong | regular_painful | irregular | absent | perimenopausal | postmenopausal | pregnant_postpartum
  body_signal text,           -- exhaustion | anxiety | numbness | bloat | pain | weakness | grief | restlessness | hunger | ready
  sacred_element text,        -- earth | water | fire | air | ether
  hermetic_principles text,   -- comma-separated list of up to 3 Kybalion principles
  hd_questions_json jsonb,    -- 4 diagnostic questions (always collected, even when verified reading present)
  gk_shadow text,             -- "Shadow Pattern Under Pressure" (form label — no Gene Keys jargon): overcontrol | avoidance | people-pleasing | overthinking | burnout | withdrawal | perfectionism | self-doubt
  gk_lifework_key integer,    -- Claude-DERIVED from DOB + birth city — form input removed (Session 24, Daniel found confusing); DB column remains populated by blueprint generator
  gk_venus_key integer,       -- Claude-DERIVED from DOB + birth city — form input removed (Session 24); DB column remains populated by blueprint generator
  -- Geographic layer
  city text,
  country text,
  latitude numeric,
  longitude numeric,
  -- Meta
  questionnaire_completed_at timestamptz,
  questionnaire_version integer default 1,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- blueprints
create table blueprints (
  id uuid primary key default gen_random_uuid(),
  user_id uuid unique not null references auth.users(id) on delete cascade,
  pioneer_code text unique,
  status blueprint_status_enum not null default 'pending',
  ancestral_alias text,
  resonance_colour_hex text,
  resonance_thz numeric,
  life_path_number integer,
  starseed_primary text,
  starseed_secondary text,
  starseed_origin text,         -- combined starseed paragraph
  warrior_lineage text,
  galactic_signature jsonb,     -- {kin, seal, color, power, tone, toneName, tonePower, full}
  name_frequency_analysis jsonb,
  soul_journey text,
  warriors_creed text,
  daily_decree text,
  blueprint_kodex text,         -- full blueprint narrative output
  token_count integer,          -- logged for cost tracking
  raw_output jsonb,
  error_message text,
  generated_at timestamptz,
  generation_model text,
  created_at timestamptz default now()
);

-- protocols
create table protocols (
  user_id uuid primary key references auth.users(id) on delete cascade,
  blueprint_id uuid references blueprints(id),
  meal_plan jsonb,
  training_programme jsonb,
  sovereign_schedule jsonb,
  sleep_protocol jsonb,
  cellular_purification jsonb,  -- 12 hormesis modalities
  hormone_protocol jsonb,       -- triggered: age ≥30 OR libido ≤7
  mindset_protocol jsonb,
  immune_protocol jsonb,        -- static, always visible
  movement_catalogue jsonb,     -- static, 6 colour-coded categories
  toxin_protocol jsonb,
  supplement_stack jsonb,
  never_list jsonb,
  ancestral_ritual text,
  nine_pillars jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- daily_logs
create table daily_logs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  log_date date not null,
  checklist jsonb default '{}',   -- 12 activation items: boolean map
  gratitudes text[],
  journal_entry text,
  manifestation text,
  goal text,
  mantra text,
  biometrics jsonb,               -- {energy, sleep, mood, hunger}: 1-10 sliders
  workout jsonb,                  -- {am_session, pm_session, intensity, feel}
  body_metrics jsonb,             -- {weight_kg, waist_cm, feel}
  voice_rite jsonb,               -- 7-step completion state
  meal_log jsonb,                 -- {am_done: bool, pm_done: bool, am_rating: 1-5, pm_rating: 1-5, am_swap: text, pm_swap: text}
  training_log jsonb,             -- {am_done: bool, pm_done: bool}
  pioneer_score_delta integer default 0,
  created_at timestamptz default now(),
  unique(user_id, log_date)
);

-- pioneer_meta — per-pioneer persistent meta (start date, dash card visibility)
create table pioneer_meta (
  user_id uuid primary key references auth.users(id) on delete cascade,
  start_date date,           -- protocol generation date, stored once and never overwritten
  pioneer_score integer default 0,
  streak integer default 0,
  xp integer default 0,
  dash_card_settings jsonb   -- JSON visibility toggles per card: {"card_id": true/false}
);
alter table pioneer_meta enable row level security;
create policy "Users manage own meta" on pioneer_meta for all using (auth.uid() = user_id);

-- pioneer_scores
create table pioneer_scores (
  user_id uuid primary key references auth.users(id) on delete cascade,
  total_score integer default 0,  -- max 100/day: Activation(40%) + Biometric(40%) + Streak(20%)
  xp integer default 0,           -- cumulative XP for level tiers
  current_streak integer default 0,
  longest_streak integer default 0,
  milestones_unlocked text[] default '{}',
  last_updated date
);

-- ancestra_conversations
create table ancestra_conversations (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  messages jsonb[] default '{}',
  session_started_at timestamptz default now(),
  last_message_at timestamptz default now()
);

-- scan_results
create table scan_results (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  product_name text,
  scan_image_url text,
  verdict scan_verdict_enum,
  explanation text,
  alternative_suggestion text,
  scanned_at timestamptz default now()
);

-- waitlist
create table waitlist (
  id uuid primary key default gen_random_uuid(),
  email text unique not null,
  name text,
  signed_up_at timestamptz default now(),
  converted_to_user_at timestamptz
);

-- audit_log
create table audit_log (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  event text not null,
  metadata jsonb,
  created_at timestamptz default now()
);

-- monthly_evolutions
create table monthly_evolutions (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  month date not null,            -- first day of month
  answers jsonb,                  -- 7-question monthly re-generation answers
  evolution_content text,         -- generated evolution protocol
  generated_at timestamptz,
  created_at timestamptz default now(),
  unique(user_id, month)
);

-- integration_path
create table integration_path (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  day integer not null check (day between 1 and 30),
  phase integer not null,         -- 1–5 (6 days per phase)
  tasks_completed jsonb default '{}',
  completed_at timestamptz,
  xp_earned integer default 0,
  created_at timestamptz default now(),
  unique(user_id, day)
);

-- tribe_posts
create table tribe_posts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  content text not null,
  likes integer default 0,
  created_at timestamptz default now()
);
```

**Migration 001 continued — Indexes for scale:**
Add these after all table definitions. Without them, queries degrade linearly as rows grow — at 100k users a table scan on `daily_logs` by `user_id` is unusable.
```sql
-- pioneer_profiles, blueprints, protocols, pioneer_scores use user_id as PK → already indexed
create index idx_blueprints_status on blueprints(status);
create index idx_daily_logs_user_date on daily_logs(user_id, log_date desc);
create index idx_ancestra_conversations_user_id on ancestra_conversations(user_id);
create index idx_ancestra_conversations_last_msg on ancestra_conversations(last_message_at desc);
create index idx_scan_results_user_scanned on scan_results(user_id, scanned_at desc);
create index idx_audit_log_user_id on audit_log(user_id);
create index idx_audit_log_created_at on audit_log(created_at desc);
create index idx_waitlist_email on waitlist(email);
-- Gene Keys transit lookups (pioneer's keys highlighted on today's transit card)
create index idx_pioneer_profiles_gk_lifework on pioneer_profiles(gk_lifework_key) where gk_lifework_key is not null;
create index idx_pioneer_profiles_gk_venus on pioneer_profiles(gk_venus_key) where gk_venus_key is not null;
```

**Migration 002 — RLS policies:**
```sql
-- Enable RLS on all user-scoped tables
alter table pioneer_profiles enable row level security;
alter table blueprints enable row level security;
alter table protocols enable row level security;
alter table daily_logs enable row level security;
alter table pioneer_scores enable row level security;
alter table ancestra_conversations enable row level security;
alter table scan_results enable row level security;

-- pioneer_profiles: user owns their row
create policy "Users manage own profile" on pioneer_profiles
  for all using (auth.uid() = user_id);

-- blueprints: user reads their own; no client-side inserts (server only)
create policy "Users read own blueprint" on blueprints
  for select using (auth.uid() = user_id);

-- protocols: user reads their own
create policy "Users read own protocols" on protocols
  for select using (auth.uid() = user_id);

-- daily_logs: user manages their own
create policy "Users manage own daily logs" on daily_logs
  for all using (auth.uid() = user_id);

-- pioneer_scores: user manages their own
create policy "Users manage own score" on pioneer_scores
  for all using (auth.uid() = user_id);

-- ancestra_conversations: user manages their own
create policy "Users manage own conversations" on ancestra_conversations
  for all using (auth.uid() = user_id);

-- scan_results: user manages their own
create policy "Users manage own scans" on scan_results
  for all using (auth.uid() = user_id);

-- waitlist: anyone can insert, no one can read via client
create policy "Anyone can join waitlist" on waitlist
  for insert with check (true);
alter table waitlist enable row level security;
```

### 4. Auth Pages
- [ ] `/app/(auth)/signup/page.tsx` — email + password signup, redirect to `/onboarding` after email verify
- [ ] `/app/(auth)/login/page.tsx` — email + password login, redirect to `/dashboard` if profile complete, `/onboarding` if not
- [ ] `/app/(auth)/verify-email/page.tsx` — "Check your inbox" holding page
- [ ] `/app/(auth)/reset-password/page.tsx` — password reset flow

All forms validated client-side with Zod. Never show raw Supabase error messages to users.

### 5. Onboarding Questionnaire
Route: `/app/onboarding/page.tsx`
Multi-step form — state held in React (not URL params). Each step saves progress to `pioneer_profiles` (upsert) so the user doesn't lose data on refresh.

**Step 0 — Threshold (initiation page before wizard)**
Full-screen sacred entry page before the form wizard. 4 woven invitations shown in sequence. Single CTA enters Step 1. Dismissed via `sessionStorage` flag so it does not re-block on tab switches.

**Steps:**
| Step | Title | Key Fields |
|------|-------|-----------|
| 0 | Threshold | Sacred initiation screen (no fields) |
| 1 | Who You Are | first_name, middle_name, last_name, birth_date, birth_city, nationality (124-option), birth_time (HH\|MM split), gender, blood_type, eye_colour, hair_colour, ethnicity, maternal_lineage, paternal_lineage, grandparental_region, occupation, relationship_status, children_count + children_detail, foundations (15-chip), additional_notes ("Your Story") |
| 2 | Your Body | city/country (lat/long), height_cm, weight_kg, activity_level, training_style, physique_goal, eating_style, intolerances (multi-chip), food_aversions (multi-chip, ~75 foods — separate from intolerances), gut_health, health_conditions, libido_score (slider), sleep_quality (slider), sleep_duration, stress_level (slider 1–10), chronotype, alcohol, smoking_vaping, phone_night, menstrual_cycle (conditional on Female), body_notes ("Body Notes") |
| 3 | Your Life | health_goals, health_priorities, life_goals, spiritual_practice, morning_routine, body_signal (10-chip) |
| 4 | Your Design | hd_questions_json (Q1–Q4, always primary) + hd_type verified dropdown (supplementary), hermetic_principles (3-cap multi-select), **Shadow Pattern Under Pressure** dropdown (gk_shadow — no Gene Keys jargon in label), galactic_signature (read-only auto-calc cards: Solar Seal + Galactic Tone), sacred_element (5-chip), spirit_animal (free-text + datalist), resonance_colour_hex, Generate button. Note: gk_lifework_key and gk_venus_key form inputs REMOVED — Claude derives both from DOB + birth city |

**SmartTypeahead component:** All multi-chip fields (ancestry, intolerances, food_aversions, foundations, body_signal, etc.) use the `SmartTypeahead` ES5 module — replaces native `<datalist>` entirely. Single + multi modes. Keyboard nav (↑↓ Enter Esc Backspace). Free-text option. Alphabetical sort with sortKey override. API: `SmartTypeahead.create({mountId, hiddenId, options, multi, allowFreeText, alphabetical, placeholder})` · `setValue` · `clear` · `flagInvalid`.

**Ancestry fields — multi-mode:** `ethnicity`, `maternal_lineage`, `paternal_lineage`, `grandparental_region` are all multi-chip typeahead — pioneers can layer e.g. "Greek + Lithuanian + Spartan" as chips. `grandparental_region` uses REGION_OPTS (~110 entries: 36 macro-regions + ~75 ancestral cities in "City (Country)" format to avoid comma collision in chip rendering).

**Step circles clickable:** Steps 1–4 circles are clickable. Backward jumps are always free. Forward jumps walk through the same gating as the Next button (`jumpToStep(n)`).

**Mandatory-field rule:** Every questionnaire field is required by default. Only fields explicitly labelled "(optional)" can be left blank. Protocol generation must hard-block if any non-optional field is empty (toast names missing field). Currently optional: nickname_alias, birth_time, maternal_lineage, paternal_lineage, grandparental_region, gk_shadow, spirit_animal. Note: gk_lifework_key and gk_venus_key are NO LONGER form fields (Claude-derived).

On submit:
1. Upsert final `pioneer_profiles` row (mark `questionnaire_completed_at`)
2. Call `POST /api/blueprint/generate`
3. Redirect to `/onboarding/decoding`

**Blueprint queue note:** The fire-and-forget Edge Function invocation works for moderate load. At ~50k users it needs replacing with a proper queue (Supabase Queue / `pg_boss` / Inngest) for retries, backpressure, and visibility. This is a Phase 7 upgrade — the schema doesn't change, so it's additive. Document the current limit clearly so it's not a crisis decision later.

### 6. Blueprint Generation Pipeline
**`/app/api/blueprint/generate/route.ts`** (server-side Next.js route):
- Authenticated route (reject unauthenticated)
- Check: user doesn't already have a complete Blueprint (rate limit: 1 per 90 days)
- Create `blueprints` row with `status: 'pending'`
- Invoke Supabase Edge Function `blueprint-generator` (async, fire-and-forget)
- Return `{ blueprint_id, status: 'pending' }`
- Log event to `audit_log`: `blueprint_generation_requested`

**`/supabase/functions/blueprint-generator/index.ts`** (Edge Function):
- Receives `{ blueprint_id }`
- Fetches `pioneer_profiles` for that user
- Calls `lib/claude/blueprint-prompt.ts` to build the 8-layer synthesis prompt
- Calls `claude-opus-4-7` with structured JSON output schema
- Parses response → saves to `blueprints` + `protocols`
- Updates `blueprints.status = 'complete'`
- Sends email via Resend: subject = `Your Blueprint is ready, [Ancestral Alias]`
- Logs event: `blueprint_generation_complete`
- On error: sets `blueprints.status = 'failed'`, saves `error_message`

**`/lib/claude/blueprint-prompt.ts`**:
- Takes a `PioneerProfile` object
- Returns the full system prompt + user message for the 8-layer synthesis
- Structured output schema defines all Blueprint fields (alias, colour, warrior_lineage, soul_journey, protocols, etc.)
- Uses Claude prompt caching on the static layer descriptions (biological, ancestral, frequency, etc.)
- `body_notes` wired into prompt (supplements/medications)
- `foundations` wired into prompt (early-life imprints for ancestral root-cause)
- `phone_night` wired into prompt (EMF/sleep protocol flag)
- `menstrual_cycle` wired into prompt (hormonal architecture for female pioneers)
- `body_signal` wired as protocol opener (protocol opens by acknowledging this directly)
- `sacred_element` wired into spiritual practice + naming
- `hermetic_principles` wired into blueprint card
- `spirit_animal` generates dedicated YOUR SPIRIT ANIMAL subsection in Pillar 9 (3-4 lines of symbolism through lineage/element/starseed — never generic)
- `nationality` generates YOUR NATIONAL FLAME subsection (2-3 lines of country virtues + struggles + how pioneer carries the flame forward)
- `hd_questions_json` always collected; when verified `hd_type` is also present, Type is PRIMARY and Q1-Q4 weave in as colour for daily expression

**Galactic Signature note:** The `galactic_signature` field is auto-calculated from `birth_date` using the 260-day Tzolkin/Dreamspell calendar (reference: July 26 2023 = Kin 1). It is displayed in the form as two read-only cards (Solar Seal + Galactic Tone) — never editable. IHT is the authority; no external verification link is needed.

See `.claude/skills/blueprint-generation/SKILL.md` for the full prompt architecture.

### 7. Blueprint Decoding Screen
Route: `/app/onboarding/decoding/page.tsx`
- Protected: redirects to `/login` if not authenticated
- Subscribes to `blueprints.status` via Supabase Realtime
- Shows 10-second branded decoding ritual: phases 0–7s → countdown 7→3 (at 7s) → 8→2 → 9→1 → 10→DECODED
- Stream content buffered until BOTH conditions met: 10s elapsed AND content available (`tryReveal()` checks both)
- Decode phases displayed sequentially with IHT brand animations
- On status = `complete` + 10s elapsed: reveal Blueprint / redirect to `/dashboard`
- On status = `failed`: show error + retry option
- If user navigates away and comes back: check status and handle all states

### 8. Waitlist Page
Route: `/app/waitlist/page.tsx`
- Simple email + name form
- Inserts to `waitlist` table (anon insert policy)
- Thank you confirmation shown inline (no redirect)
- No auth required

---

## Verification

- [ ] `npx tsc --noEmit` — 0 errors
- [ ] Sign up with a test email → verify email → redirected to `/onboarding`
- [ ] Complete all 4 steps of questionnaire (after Threshold page) → `pioneer_profiles` row exists in DB
- [ ] Blueprint generation Edge Function triggers → `blueprints` row updates to `complete`
- [ ] Email received with Ancestral Alias in subject line
- [ ] Realtime subscription on decoding screen fires → redirects to `/dashboard`
- [ ] Log in as User A, query `blueprints` for User B's user_id via client → empty result (RLS works)
- [ ] `npm audit` — 0 high/critical vulnerabilities

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout main && git pull && git checkout -b phase-1/foundation` (create at start of phase)
2. **Commit as you go** after each section: `feat(phase-1): pioneer_profiles migration + RLS`, `feat(phase-1): auth pages`, `feat(phase-1): blueprint generation pipeline`, etc.
3. **Run types:** `supabase gen types typescript --local > src/types/database.ts` — commit the generated file
4. **Before pushing:** `npx tsc --noEmit` (0 errors) + `npm audit` (0 high/critical)
5. **Push:** `git push -u origin phase-1/foundation`
6. **Run `/security-review`** — focus on RLS migration files and all auth routes. Fix every finding before PR.
7. **Run `/review`** — fix all findings before PR
8. **Run `/ultrareview`** on the PR — this is the highest-risk phase; most important review in the build
9. **Open PR:** Title = `Phase 1 — Foundation`
10. **PR body:** what was built, link to this plan file, confirmation that Verification checklist is complete
11. **IHT Content Review:** Generate a test Blueprint — verify carnivore pioneer gets zero vegetables, protein targets use actual body weight, no "10,000 years" in output
12. **Review + approve** (both founders)
13. **Squash merge to `main`** → delete branch
