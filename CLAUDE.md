# CLAUDE.md — AI Cafe Finder (v2 rebuild)

## What this project is
A portfolio project: an AI-enriched cafe finder for Cherry Hill, Haddonfield and
Collingswood, NJ. The pitch vs. Google Maps: attribute-based search ("quiet,
outlets, open late, good for working") with explainable matches ("why this cafe"),
backed by measured AI quality — not just "an app with AI in it."

v1 (git tag `v1-supabase`, schema archived in `docs/v1/schema.sql`) used Next.js +
Supabase/PostGIS + Google Places. v2 is a rescope so the live site costs $0 and
needs zero maintenance to stay up. Accounts, friends and check-ins are dropped.

## Hard constraints
- Every external service must be free with **no credit card, no subscription**.
- The deployed site must keep working indefinitely with no one touching it.
  No hosted database, nothing that pauses or expires.
- Never commit Google-derived data. The v1 CSV exports live outside the repo on
  purpose; don't copy them in. All v2 cafe data comes from OpenStreetMap.
- Secrets are server-only. `GEMINI_API_KEY` must never get a `NEXT_PUBLIC_` prefix
  or reach the browser.

## v2 architecture
- **Data source:** OpenStreetMap via the Overpass API (free, no key). One query,
  cache the raw response to disk, set a descriptive User-Agent, don't hammer it.
- **Region bounding box (approximate, verify on a map and adjust):**
  south 39.86, west -75.09, north 39.96, east -74.94
  (Overpass order: `(south,west,north,east)`). Center City Philly along PATCO
  may be added later — keep the region config in one place.
- **AI enrichment:** Gemini (AI Studio free tier, a Flash model) run **offline**
  in a script, never at page load. Cache results per OSM id so reruns don't
  re-call the API. Throttle to stay under free-tier rate limits.
- **Database:** SQLite file built by a script and shipped with the deploy
  (read-only at runtime). Geo search = bounding-box prefilter in SQL + exact
  haversine distance in TypeScript, then `matchScore` ranking in TypeScript.
  Check how the SQLite driver behaves on Vercel serverless (native binaries,
  file tracing — e.g. `outputFileTracingIncludes`) before committing to one;
  a WASM driver (sql.js) is an acceptable fallback.
- **Natural-language search:** a server route sends the user's query to Gemini
  and gets back structured filters as JSON. If Gemini fails or the quota is hit,
  fall back to a keyword parser. The site must never break because of the AI.
- **Map:** MapLibre GL + OpenFreeMap tiles (free, no key). Keep OSM/OpenFreeMap
  attribution visible.
- **Hosting:** Vercel Hobby, connected to this GitHub repo. Not set up for this
  repo yet; connect it once v2 builds cleanly.

## Tag vocabulary (start here, adjust with the user)
Fixed set, each value `yes | no | unknown`: `wifi`, `outlets`, `quiet`,
`laptop_friendly`, `outdoor_seating`, `open_late`, `good_for_groups`.
Prefer `unknown` over guessing. Keep the prompt, schema and model name in one
module so evals are reproducible.

## Metrics (the reason this project exists — build measurement in from day one)
1. **Baseline coverage:** % of cafes with each attribute filled from raw OSM
   tags, computed BEFORE any AI runs. Save it; it can't be recovered later.
2. **Coverage lift:** same numbers after enrichment.
3. **Tag accuracy:** precision/recall per tag against a hand-labeled eval set
   (`data/eval/labels.json`, 50–100 cafes, labeled by the user). The user labels
   blind — don't show model tags for eval cafes before labeling is done.
4. **Query parsing accuracy:** ~40 natural-language queries with expected
   filters; measure Gemini parse accuracy and fallback catch rate. Run in CI
   against recorded responses (no live API calls in CI).
5. **Performance/cost:** p95 search latency, Lighthouse score, bundle size,
   $0/month.
Write results to `docs/metrics.md` via scripts, never by hand.

## Suggested pipeline layout
- `scripts/fetch-osm.ts` → `data/raw/osm-cafes.json`
- `scripts/coverage.ts` → coverage report (baseline and post-enrichment)
- `scripts/tag-cafes.ts` → `data/tags.json` (cached Gemini output)
- `scripts/build-db.ts` → `data/cafes.db`
- `scripts/eval-tags.ts`, `scripts/eval-queries.ts` → metrics

## Migration from v1 (do in phases, stop and show the user after each)
1. Fetch OSM data + baseline coverage report. Show counts and samples.
2. Tagging script on a small sample (~10 cafes) first; confirm with the user
   before tagging everything.
3. Build SQLite + search logic + tests.
4. Swap the frontend: remove the Supabase client, map → MapLibre/OpenFreeMap.
5. Natural-language search + fallback + query eval.
6. Remove v1 leftovers: `scripts/lib/places.ts` (+ test), `supabase/`,
   Supabase deps and env vars. Rewrite `ci.yml` (lint, test, build, evals on
   recorded data); delete or replace `cd.yml` (Vercel deploys on push).
   Remind the user to delete the old Supabase GitHub secrets.
7. README: v1 → v2 architecture story, metrics, live link.

## Lessons carried over from v1
- `tsx` scripts don't auto-load `.env.local`; use `config({ path: '.env.local' })`.
- LLMs wrap JSON in markdown fences even when told not to — keep the
  `extractJson` strip and validate the parsed shape (e.g. with zod).
- CI builds need `NEXT_PUBLIC_*` vars in the build step's `env` block.
- Fully automated AI tagging with no checks was v1's weak spot; v2's eval set
  is the fix.

## Working style
- The user is a new grad building this to learn and for their resume: explain
  non-obvious decisions briefly, and prefer simple, readable code.
- Run tests and the relevant script after changes; don't claim something works
  without running it.
- Ask before any step that calls a paid-looking or rate-limited API at scale.