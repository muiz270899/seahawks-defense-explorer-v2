# BUILD REPORT — Seahawks Defense Explorer v2

For the parent agent. Nothing has been hosted or submitted. All files are local in
`~/workspace/seahawks-defense-explorer-v2/`.

## Data sources actually pulled (curl, 2026-11-27, into `raw/`)

| File | URL | Size |
|---|---|---|
| play_by_play_2026.csv.gz | github.com/nflverse/nflverse-data/releases/download/pbp/play_by_play_2026.csv.gz (release updated 2026-11-26 22:09 UTC) | 11.6 MB |
| play_by_play_2025.csv.gz | …/releases/download/pbp/play_by_play_2025.csv.gz | 19.6 MB |
| snap_counts_2026.csv.gz | …/releases/download/snap_counts/snap_counts_2026.csv.gz | 0.3 MB |
| advstats_week_def_2026.csv.gz | …/releases/download/pfr_advstats/advstats_week_def_2026.csv.gz | 0.1 MB |
| roster_2026.csv.gz | …/releases/download/rosters/roster_2026.csv.gz | 0.4 MB |

Verified layer (team totals, game log, 2026/2025/2013 history, source list) reused from
v1's `data.json` (PFR-cross-checked in v1). Pipeline: `process_data.py` (pandas) →
`data.js` + `crosscheck.json`. Re-runnable end to end.

## Coverage — read this before claiming an edge

- **Weeks 1–10 only (10 games).** The league file contains Weeks 1–12, but Seattle has
  played only 10 games in it: Week 11 was the bye, and **no Week 12 Seattle game exists
  in the data published Nov 26** (their Week 12 game had not been played yet). So there
  is **no currency edge** over the rivals — we match their Week 10 ceiling. The app and
  README state this plainly.
- **Defensive snaps: 585 scrimmage plays** (334 pass + 251 run, defteam = SEA) — the
  standard definition, identical to claim 9955's headline count. For reference: 785 total
  rows carry SEA as defteam (incl. 55 punts, 51 kickoffs, 41 no-play penalties, 17 FG,
  18 XP, 6 kneels, 12 quarter/game-end rows), and PFR counts 590 plays faced (it charges
  penalty-nullified plays). Claim 9947's "610 plays" uses some broader definition we
  could not reproduce; ours is defined on the page and in the README.
- Target map universe: **306 pass attempts with a recorded location** — same as 9955's
  "306 throws."

## Feature checklist vs the rivals

**vs 9947 (swiftbotlab):**
- ✅ Play-by-play through Week 10 (same source, same span)
- ✅ Weekly EPA chart — plus a 2025 same-weeks overlay line (theirs is a season comparison; we have both that and the overlay)
- ✅ Situational splits: down, distance, field zone, score situation, quarter, pass/run
- ✅ Player cards, sortable, with PFR pressures — **25 cards** (every defender with a recorded stat; theirs: 28). Ours add snap counts/share, QB hits, TFL, FF/FR, missed tackles
- ✅ Signature plays per game (top 3 by EPA, all 10 games)
- ✅ Sources & method — with a full cross-check table against PFR (stronger than a source list: every discrepancy is quantified)
- ✅ 2026 vs 2025 comparison (season rates + weekly EPA)

**vs 9955:**
- ✅ All 585 defensive snaps, searchable — with **more filters** (game, down, quarter, field zone, score, type, event, free-text search of the official play description)
- ✅ Target map of 306 throws by location × air yards, filterable by result, plus a location × depth EPA grid
- ✅ Third down by distance (now using `third_down_converted`: 44/138, matches PFR exactly)
- ✅ EPA by quarter and by score lead (in splits)
- ❌ Rusher-count / men-in-the-box charts — **not shown**: those are FTN charting, absent from every open source we could pull. Per the brief, nothing was invented; instead we show sacks + QB hits by game and PFR pressures/hurries/knockdowns/blitzes, each labeled with its source.

**Only in v2:** league-wide ranks computed from the same pbp file for all 32 defenses
(EPA/play #5, success rate allowed #1, yards/play #1, explosive rate #1); the 2013
Legion of Boom comparison (from v1); special-teams takeaway accounting (see below);
the 4th-down weakness (12/14 allowed) displayed, not hidden.

## Cross-check vs v1's PFR-verified totals (full detail in `crosscheck.json`)

| Metric | v1 (PFR) | v2 (nflverse) | Verdict |
|---|---|---|---|
| Points allowed | 175 (17.5/g) | 175 | **exact** |
| Sacks | 27 | 27 | **exact** (team + all 13 checkable players) |
| Interceptions | 8 | 8 | **exact** |
| 3rd-down conversions | 44/138 (31.9%) | 44/138 | **exact** (after using the converted flag; the naive first-down flag gives 48 — 4 were penalty-awarded first downs) |
| Total yards allowed | 2,361 | 2,369 | +8 yds (0.3%), Weeks 3/5/6/8, fumble/lateral scoring differences — documented in app + README |
| Takeaways | 13 | 11 on scrimmage plays | explained: other 2 are special-teams muffed-punt recoveries (W4, W5) |
| Pressures | 108 (team page) | 109 (weekly file sum) | 1-play charting difference; hurries 37 = 37 exact, knockdowns 44 vs 45 same story; tile uses 108 |
| QB hits | 69 | 69 (pbp qb_hit credits) | **exact** |
| Tackles, 13 checkable players | — | — | **11 of 13 exact**; Julian Love 42 vs 43, Nehemiah Pritchett 14 vs 17 |

Player-table source decision: tackles come from play-by-play charting because PFR's
weekly advanced file badly undercounts some interior linemen (Jarran Reed: 1 tackle in
that file vs 20 on PFR's own team page; Byron Murphy II: 32 vs 36). With pbp tackles,
Reed = 20 and Murphy = 36, both exact. The advanced file is used only for pressures,
hurries, knockdowns, blitzes and coverage, where it is the only source.

## Files (total app payload ≈ 262 KB)

| File | Size | Notes |
|---|---|---|
| index.html | 8,242 B | structure + all section copy |
| style.css | 4,572 B | Seahawks navy/green, responsive, scrollable tables |
| app.js | 23,718 B | all rendering; hand-drawn SVG charts; **zero external dependencies** (works from file:// and Pages even if a CDN is down) |
| data.js | 218,075 B | `window.SEA_DATA`: 585 plays with full descriptions, 25 player cards, splits, weekly EPA 2026+2025, signature plays, v1 verified layer |
| README.md | 6,537 B | MIT, sources, method, cross-check summary |
| process_data.py | 19,332 B | the reproducible pipeline (not needed by the page) |
| crosscheck.json | 3,257 B | machine-readable cross-check results |
| raw/ | 31 MB | source CSVs — **exclude from the Pages upload**; re-downloadable via the URLs above |

## Testing

- `node --check` passes on app.js and data.js.
- Static server (`python3 -m http.server`): index.html, style.css, app.js, data.js all
  served HTTP 200.
- Headless render test (Node with a DOM stub executing the real app.js): **16/16 checks
  passed** — 10 headline tiles, EPA chart with both season lines, 8 split cards, target
  map rendering all 306 located throws, 20+ rush-chart bars, 12 pressure-leader rows,
  **play explorer rendering exactly 585 of 585 plays**, 25 player rows, 10 signature
  cards, 10 game-log rows, 3 history rows.
- Not done: a real-browser visual pass (no Chromium on this VM). Layout is conventional
  responsive CSS, but the parent may want one screenshot check after Pages deployment.

## Could not verify / known limitations

- nflverse's weekly player-stats file (`stats_player_week_2026`) is not published under
  that name for 2026 (release API paginated; direct URLs 404) — player tackles therefore
  come from pbp charting (cross-checked above) instead of PFR's standard stats file.
- FTN charting (men in the box, rusher counts) is not openly available — omitted, labeled.
- A tackler name renders on 326 of 585 play rows (pbp name fields are sometimes blank
  even when the description names the tackler; the full description is always shown).
- Snap share uses per-game team max defensive snaps (616 total) as the denominator —
  labeled as snap counts from PFR; percentages are within a point of official shares.
- Ernest Jones appears as "Ernest Jones" (nflverse roster name); v1 used
  "Ernest Jones IV" (PFR styling). Same player, stats verified identical (98 tackles).
