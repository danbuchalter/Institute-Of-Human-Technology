# Phase 5 — AI Product Scanner

**Status:** Not started
**Prerequisite:** Phases 1–2 complete (Blueprint in DB needed for verdict context).

**Build order note:** Phase 3–5 order may be adjusted based on pioneer pilot feedback from Phase 2. Build the phase that addresses the highest-friction pilot finding first.

**Goal:** Point your phone at anything. Get an instant Ancestral Intelligence verdict. The scanner applies the pioneer's specific Blueprint — blood type, ancestry, eating style, intolerances, health goals — to every product. The same food may be Approved for one pioneer and Not Approved for another.

---

## Deliverables Checklist

### 1. Scanner UI
Route: `/app/(dashboard)/dashboard/scanner/page.tsx`

- [ ] On mobile: camera capture button (using `<input type="file" accept="image/*" capture="environment">`)
- [ ] On desktop: drag-and-drop or file picker
- [ ] Image preview before submission (allow retake/cancel)
- [ ] "Scan Product" submit button → shows loading state ("Consulting Ancestral Intelligence...")
- [ ] Rate limit counter visible: "You have [N] scans remaining today"

### 2. Scanner API Route
`/app/api/scanner/analyse/route.ts` (POST, authenticated, multipart/form-data)

Steps:
1. Authenticate — reject if not logged in
2. Check rate limit: 20 scans/day per user
3. Validate image: max 10MB, accepted types (jpeg, png, webp)
4. Upload image to Supabase Storage (private bucket `scan-images`, path: `{user_id}/{timestamp}.jpg`)
5. Fetch pioneer's Blueprint from DB
6. Build scanner prompt via `lib/claude/scanner-prompt.ts`
7. Call Claude API with vision (pass image as base64 or URL) — model: `claude-sonnet-4-6`
8. Parse verdict (approved / not_approved), explanation, alternative suggestion
9. Save to `scan_results`
10. Return result to client
11. Log event to `audit_log`: `product_scanned`

### 3. Scanner Prompt (`lib/claude/scanner-prompt.ts`)
Takes a `Blueprint` + image. Returns structured verdict.

**Prompt structure:**
```
You are the Ancestral Intelligence Scanner. You apply a pioneer's specific Blueprint to every product they scan.

[Pioneer's Blueprint context]
Blood Type: [type]
Ancestry: [ethnicity + lineage]
Eating Style: [style]
Intolerances: [list]
Health Goals: [physique_goal + health_priorities]
Never List: [foods]
Gut Health: [score]

Analyse the product in this image. Read every ingredient. Cross-reference against this pioneer's Blueprint.

Return a JSON object:
{
  "product_name": "string",
  "verdict": "approved" | "not_approved",
  "explanation": "Full biological and ancestral explanation (2-4 sentences). Name specific ingredients and why they are compatible or incompatible with this pioneer's blood type, ancestry, and health goals.",
  "alternative_suggestion": "string | null (suggest a better alternative if not approved)"
}

Rules:
- Be specific about which ingredients are the problem
- Reference the pioneer's blood type and ancestry in your explanation
- No generic health advice — this verdict is specific to THIS pioneer
- If the product has a barcode or label text visible, read it
- If the image is unclear: return verdict "not_approved" with explanation "Image unclear — please retake"
```

**Output schema:** Structured JSON output enforced via Claude's `tool_use` or `json_mode`.

### 4. Verdict Display
- [ ] Large APPROVED (green) or NOT APPROVED (red) verdict — unmissable
- [ ] Product name auto-detected (shown as subheading)
- [ ] Full explanation text
- [ ] Alternative suggestion (if not approved) shown in a separate card
- [ ] "Scan Another Product" button
- [ ] "Save to History" (auto-saved, this is just a visual affordance)

### 5. Scan History
Route: `/app/(dashboard)/dashboard/scanner/history/page.tsx`

- [ ] List of all past scans (from `scan_results`) in reverse chronological order
- [ ] Each entry: product name, verdict badge, scan date, thumbnail
- [ ] Tap to expand: full explanation + alternative
- [ ] Filter by: All / Approved / Not Approved

### 6. Storage Security
- [ ] Supabase Storage bucket `scan-images`: private (no public access)
- [ ] Images accessed via signed URL generated server-side (30-minute expiry)
- [ ] User can only access their own images (enforced by path `{user_id}/...`)
- [ ] Images older than 90 days auto-deleted via Supabase Storage lifecycle policy

---

## Data Hooks
- [ ] `useScanProduct()` — mutation: POST to `/api/scanner/analyse`, returns verdict
- [ ] `useScanHistory()` — fetches `scan_results` for current user, paginated

---

## Verification

- [ ] Scan a product label (e.g. sunflower oil bottle) → "NOT APPROVED" verdict with specific explanation
- [ ] Scan an approved product (e.g. sea salt) → "APPROVED" with explanation referencing the pioneer's Blueprint
- [ ] Two different test users scan the same product → potentially different verdicts (depends on their Blueprints)
- [ ] 21st scan in one day → rejected with clear rate-limit message
- [ ] History page shows all past scans, filter works
- [ ] Image file of 11MB → rejected before upload
- [ ] `npx tsc --noEmit` — 0 errors

---

## Git & PR

When all Verification items above are checked:

1. **Branch:** `git checkout -b phase-5/scanner` (from updated `main` after Phase 4 merge)
2. **Commit as you go:** `feat(phase-5): scanner upload + Supabase Storage`, `feat(phase-5): scanner API route + Claude vision`, `feat(phase-5): verdict display + scan history`, etc.
3. **Before pushing:** `npx tsc --noEmit` (0 errors)
4. **Push:** `git push -u origin phase-5/scanner`
5. **Run `/security-review`** — focus on the file upload path: verify file type validation, size limits, user-scoped storage paths. File upload is a common attack surface.
6. **Run `/review`** — fix all findings before PR
7. **Manual content check:** Scan the same product as two different pioneers (different blood types) — verify the explanations differ and each references the pioneer's specific Blueprint
8. **Open PR:** Title = `Phase 5 — AI Product Scanner`
9. **PR body:** what was built, link to this plan file, confirmation that Verification checklist is complete, include sample scan results (approved + rejected) as evidence
10. **Review + approve** (both founders)
11. **Squash merge to `main`** → delete branch
