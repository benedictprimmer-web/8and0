# 8and0 — Current Session Handoff

_Snapshot for picking up in a new chat. Last updated: 2026-07-10._

> ⚠️ **Multiple agents share this checkout.** `~/8and0` is the primary worktree;
> `~/8and0-pixel-celebrations` is a second worktree with `main` checked out
> (which is why `git checkout main` in `~/8and0` fails — that's expected).
> Before starting: `git fetch`, check `gh pr list`, keep changes focused.

## Just shipped — Phase 10 (ratings + eras + legends), on `main`

Merged to `main` (`9ebf96d`), branch `feat/phase10-ratings-and-eras`. Full spec:
[`PHASE10_BUILD_BRIEF.md`](./PHASE10_BUILD_BRIEF.md); summary in
[`ideas.md`](./ideas.md#phase-10-all-time--legends-mode). What landed:

- **A — 2026 ratings fixed.** 83% were fabricated from club strength (England
  had 22 players rated 85+). Now real FIFA 22 ratings, age-adjusted toward EA
  potential; curated stars kept. `scripts/backfill-2026-ratings.mjs`,
  `scripts/audit-ratings.mjs --ci`.
- **B — Historical rosters.** `public/data/historical-players.json` (1,056
  starting-XI players, 2014/18/22) + `historical-teams.json` (elo from mean XI
  rating). `scripts/build-historical-data.mjs`, `audit-historical-ratings.mjs`.
  Sources: jfjelstul/worldcup (rosters) + eddwebster FIFA 15/18/22 mirror.
- **C — Legends.** `src/game8/legends.ts` — 27 all-time greats with EA Icon peak
  ratings. Last Dance picker widened 3 → 27.
- **D1 — Era selector.** 2014/18/22/2026 on the setup screen. `Era` type threads
  through `types.ts`/`draft.ts`/`simulate.ts`; `buildEightZeroData` picks the
  pool per era. 8-match structure unchanged.
- **D2 — Dream Team ("All-Time").** `buildAllTimeData` in `data.ts` merges all
  eras + legends into one nation-keyed spin pool; faces the 2026 field.

**Data pipeline** (all under `scripts/`, cache raw pulls to
`data-quality/raw/`, gitignored). Regenerate: `node scripts/backfill-2026-ratings.mjs --write`
then `node scripts/build-historical-data.mjs`. Rating source is a swappable CSV
— a fresher FC26 export drops in via `--edition`.

## Next up — Chemistry ideas (requested, NOT started)

The goal: make **Club Chemistry** reward football knowledge across legends and
history, not just same-club players in the same era.

### Current chemistry mechanic (read first)

`src/game8/chemistry.ts` → `calculateChemistry(picks)`:
- Groups your XI by **exact `player.clubName`** string.
- Each club with k of your players adds `(k-1) * 0.5` OVR, summed, **capped at 3**.
- Wired via the "Club Chemistry" modifier → `calculateTeamRatings(picks, chemistry)`
  in `src/game8/ratings.ts`. UI reads it in `EightZeroGame.tsx`.
- Every pick already carries a `clubName`: 2026 from `players.json`, historical
  from the era's FIFA snapshot, legends from `legends.ts` `club` (single club).

### Idea 1 — Legends get a chemistry boost

Legends already link via their single `club` (Zidane → "Real Madrid"). Wanted:
legends contribute **more** chemistry — e.g. a legend in a club link counts
double, or a legend adds a flat bonus, or legends have a higher per-link value.
Open design Qs: flat vs multiplier? Should a lone legend give anything, or only
when they link? Keep the overall cap or raise it for legend links?

### Idea 2 — Career-club chemistry (old players who shared a club "before")

Today chemistry only sees a player's **single snapshot club**. Wanted: two
players who played for the same club **at any point in their careers** should
link — e.g. Zidane (Juventus + Real Madrid) links with a Juventus player.

Data implication — need **career clubs per player**, not one snapshot:
- **Legends**: hand-author a `careerClubs: string[]` in `legends.ts` (Zidane =
  [Bordeaux, Juventus, Real Madrid], etc.).
- **Historical/2026 players**: a player's club **differs across FIFA editions**
  (15/18/22 + 2026) — union those to derive career clubs for free. Could add a
  `build-career-clubs.mjs` that cross-references a player across the cached FIFA
  editions and emits a `careerClubs` list.
- **Club-name normalization matters**: "Bayern München" vs "Bayern Munich" vs
  "FC Bayern" must fold together, or cross-era links silently miss. Add a club
  canonicaliser (like the nation one in `data.ts` `NATION_CANON`).

Suggested approach: extend `calculateChemistry` to match on a set of career
clubs (any overlap = a link), gate the richer behaviour so it can't over-inflate
(the cap already helps), and decide how career-club links stack with legend
boosts (Idea 1). Ship behind the existing "Club Chemistry" modifier — no new toggle.

## How to verify (no sandboxed preview for this repo)

- `npm run build` (tsc app + api + vite), `npm run lint` (max-warnings 0),
  `npm test` (vitest). Then a dev smoke: `npm run dev -- --port 5183 --strictPort`
  and drive it via a real browser (claude-in-chrome), not the sandboxed preview.
- Keep the sim **deterministic** — seeded RNG only, no `Math.random()`.
- Any new chemistry logic needs a `*.test.ts` (see the `describe` blocks in
  `src/game8/game8.test.ts`).

## Workflow

Branch off `main`, one focused change per PR (`gh pr create`), Co-Authored-By
trailer on commits, generated-with line on PR bodies. Because work is parallel,
`git fetch` + `gh pr list` before you start.
