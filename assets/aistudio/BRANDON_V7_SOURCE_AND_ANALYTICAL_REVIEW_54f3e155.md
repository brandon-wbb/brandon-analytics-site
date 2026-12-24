# Brandon Basketball Analytics — V7 source review and design requirements

**Status:** Independent review of the two December 13 exports; not production or rendered visual acceptance.

## Evidence reviewed

- `BRANDON_A09_CONNECTED_RESEARCH_AND_EDITORIAL_REVIEW.zip`: 99 SHA-256 manifest entries independently checked successfully. Reviewed the source projection, connected research, model source, editorial library and canonical feature map.
- `brandon-bobcats-—-women's-basketball-analytics.zip`: ZIP CRC check passed; inspected React/TypeScript application, nine page modules, shared components, static data generators, design and feature register. No browser build or rendered interaction test was performed here. The export has no dependency lockfile or installed dependencies. The screenshots from earlier iterations are not proof of the latest build.
- All nine pages exist. The site remains an illustrative prototype. A claim of coverage in its register is not evidence of a correct production calculation.

## 1. Independent calculations and coaching conclusions

Computed directly from the research CSVs, not from the prose report:

| Check | Result | Scope |
|---|---|---|
| Official fixtures | 424 paired games, 848 sides, no duplicate season/game/team keys; all points-minus-points-allowed match margins | Three regular seasons |
| Scoring bridge | 844 rows, max absolute bridge residual ~1.42e-14 points | Two 2025–26 fixtures absent from the bridge, not zero |
| Shot model arithmetic | 3,865 unique shot keys; max expected-points residual 6e-8, max difficulty residual 1.11e-16 | Selected Brandon and opponent shots, not entire conference model |
| Brandon shot count | Fewer than opponents in 8/10 games | 2026–27 regular |
| Brandon shooting | Lower eFG% in 9/10 games; conversion component worse than attempt component in 7/10 | Same 10 games |
| Brandon ORB and turnovers | Fewer player offensive rebounds in 7/10; more turnovers in 6/10 | Same 10 games |
| Modeled shots | Brandon 371 actual vs 456.19 expected on 566 shots; opponents 628 vs 582.71 on 681 | Eligible sample with player exclusions; not full official score |
| Guarding | 828/1,247 current modeled attempts unlabeled, 210 open, 209 guarded | Never interpret unlabeled as open |

### A. Two different types of losses need different coaching responses

One Alberta game: Brandon had a +8.37 percentage-point eFG advantage but a −30 FGA, +20 TOV and −12 offensive-rebound difference. The attempt-volume component was −28.71 points and the conversion component +10.71. A generic 'shoot better' message would miss the problem in that game. The other Alberta game had both poor conversion and fewer opportunities. The current MacEwan win had +9 attempts and better opportunity count despite a lower eFG. Use game-specific diagnosis, never assume the season pattern occurred in every fixture.

**Website:** Games → Recap → Where the points came from; Offense → Overview → Where scoring breaks down. One waterfall and a compact comparison of FGA, turnovers and offensive boards; link through to the relevant game or shot evidence. No automatic causal or tactical claim.

### B. Three-point gap is volume and conversion, not just percentage

In the current modeled sample, Brandon made 37/166 threes (22.3%) for 111 points; opponents made 88/280 (31.4%) for 264. That's a 153-point difference in modeled three-point scoring, not the full official game margin. For twos, Brandon made 130/400 (32.5%) for 260; opponents 182/401 (45.4%) for 364. Brandon's rim-area attempts underperformed the model in nine of ten games, whereas corner threes were below expected in five of ten despite a sizable aggregate gap. Prioritize repeatable rim finishing; investigate corner shooting separately instead of describing it as a uniform game-by-game problem.

**Website:** Shooting → Shot Quality & Difficulty: actual/expected points by area with shot count and games below expectation. Show frequency, opportunity quality and conversion separately. Offer a drill-down to attempt dots, not three different duplicated cards. Keep whole-box and model-only calculations separate.

### C. Pace is not a synonym for quick offensive decisions

Research package provides two scope-specific estimates: 85.592 per 40 over 10 games (rank 1), 84.245 over eight stricter games (rank 4). These are estimated possessions, not observed tempo or shot-clock speed. The broader estimate is the normal display, with its coverage and optional stricter comparison. Turnovers, fewer offensive rebounds and free throws influence the formula. The package's stronger matched comparison (same game, quarter, score band and previous change of control) changes quick-minus-longer scoring difference from −0.277 to −0.026 points per traced trip, and turnover-share gap from +26.0 to +2.7 percentage points. Duration is determined after the play: turnovers can make plays short. Do not recommend slowing the team down. Drill into start types; include all eligible starts when calculating early-loss probability. Grade outlets, resets, and first decision in film. Source turnover wording often generic; do not infer a passing error or press.

**Website:** Offense → Play Types → Quick Plays (one duration comparison; switch to what happened in first 7 seconds after a rebound/made basket/free throw/turnover). Defense → Turnovers & Transition → next opponent trip, total and quick follow-up separately. Canada West → Pace vs scoring efficiency scatter with real matched scope. Link to supporting events.

### D. Other useful coaching leads from the research (reported, not all independently re-derived)

- Shot creation: separate first recorded player, explicitly recorded assist and shooter; first actor is not necessarily the passer or creator. Compare the quality of shots and actual finishing independently. Shand/Clark example demonstrates similar expected value but different finishing. Do not infer unrecorded passes.
- Defensive recovery: compare opponents' scoring after turnovers and after rebounds; compare against earlier comparable opponent actions. High ball-screen delivery split deserves film review but does not prove a failed assignment or that passing itself causes better results.
- Offensive rebounds: compare boards and what happened before control ended; distinguish points on trips containing an offensive rebound from certified second-chance points. Test crash/safety roles using staff film notes.
- Playing time: earlier later-stretch quality gap weakens when matching the same zone; current matched repeat is very small. Show observed periods and timing bounds, no optimal minutes, fatigue, or guaranteed rest effects.
- Home/away: same-opponent vs observed vs qualified strength adjustment, not causal venue effect. Margin adjustment passed reported held tests; adjusted pace did not.
- Scoring trial: the research's +1.20 points/game from avoiding two turnovers and +0.84 from improving original rim shots are conditional arithmetic, not predictions. They can combine only with disjoint opportunities; do not stack overlapping sliders.

## 2. Critical source-code findings (production blockers; prototype is illustrative)

| ID | File / approximate lines | What the code actually does | Required action |
|---|---|---|---|
| B1 | `src/App.tsx` 25–40, 150–205 | Defaults to 2025–26; season/competition/split aren't passed to Rotations or Lineups, and competition isn't passed to Offense/Defense. | Use a common selection contract for every page; unsupported scopes show empty states. Default to latest approved season with data. Preserve selection on navigation. |
| B2 | `src/pages/OffensePage.tsx` 63–88; `DefensePage.tsx` 52–65 | Hard-coded home/away adjustments (+3.1/−2.9, −2.4/+2.8), static conference data. | Replace with actual filtered rows at integration; no fake offsets; scope-aware demo fixtures only. |
| B3 | `src/components/DefensiveMatchupPlanner.tsx` 50–94 | Fallback derives PPP from FG%, invents similar-player differences (+0.8 FG% and +0.02 PPP), uses position to assign actions, and substitutes 2025–26 if selected season empty. | Remove fallback inference. Only show documented observations for selected opponent and season. No sample? Show no recorded evidence and allow staff selection. Do not build real calculations in AI Studio. |
| B4 | `src/data/playersData.ts` 1807–1867 | Personalized zone shot counts derived from preset position shares and minimum fake attempts; percentages derived from positional defaults. | Use a consistent illustrative shot fixture or withhold; production uses actual event rows and A06 prior-based predictions. Never call these generated numbers observed performance. |
| B5 | `src/data/gamesAndShootingData.ts` 1491–1640 | Fabricated denominators via floors, fixed reference ratings, arbitrary score-state offsets and sample-window weights; fallback includes unavailable measures and manufactured leave-one-out range. | Keep visual five-bar design; replace with validated A07 profile service and metric-specific denominators. For demo use internally consistent fixtures; no synthetic sample floors or unsupported comparisons. |
| B6 | `src/components/ShotDifficultySection.tsx` 65–110, 258–272; `ShootingPage.tsx` 310–320 | Re-adjusts expected FG by difficulty tier; assigns 28/51/74 as difficulty values; description claims defender proximity. Difficulty section filters only season/player and offense, not all current controls. | Use same shot probability for difficulty and quality; difficulty = 100×(1−p), expected points = p×shot value. Consistent filtering and nulls; no measured proximity claims. |
| B7 | `src/data/gamesAndShootingData.ts` 270–411 | Generates seeded illustrative shot events across seasons. | Production must read calibrated coordinates from archived source joins, not generated events. Real team-specific courts and consistent heat scales. |
| B8 | `src/pages/CanadaWestPage.tsx` 484–535 | Treats 2026–27 as future, asserts only early Brandon exhibition games exist, shows older data. | Remove false season message; current research has 84 played regular fixtures. Never silently show older data for a selected season. Preserve leader design. |
| B9 | `src/pages/GamesPage.tsx` 199–234 | Fixed three takeaways, chooses top Game Score and action PPP without threshold, claims on-court differential. | Reserve space for 0–3 approved engine findings tied to game/scope; ordinary stats separate. No forced headline. |
| B10 | `src/pages/OffensePage.tsx` 83–89 | Adds three constant-gain sliders with no event-level overlap accounting. | Simplify to one trial at a time; current vs conditional points, assumptions and baseline. Only combine verified nonoverlapping changes. |
| B11 | `src/pages/TeamsPage.tsx` 781–799 | Defaults missing forecast evidence to 8 games, 540 plays and a 2025 date. | No invented fallback; actual pregame date, past-only data, historical replay distinguished from forthcoming forecast. Live/upcoming model pipeline remains integration work. |
| B12 | `src/App.tsx` 83–126 | Reviewer bar duplicates all nav items and displays Confirmed Layout badges. | Hide reviewer controls from normal product; only one nav and a discreet prototype indicator. |
| B13 | `src/components/DefensiveMatchupPlanner.tsx` 203–250, 324–343 | Opponent picker sourced from conference ranking entries rather than complete roster; saved plans in component memory keyed by name. | Full roster-season selector; durable staff plan store later keyed by IDs, context, data version. No name-only joins. |
| B14 | `src/data/rotationsDetailedData.ts` static tables and `RotationsPage.tsx` | Static 14-game season patterns and workload charts; fixed positive chart domains may clip real negative net ratings. | Genuine season/fixture scope, data-driven axis, timing confidence, no fake representative game; qualified individual timing only. |

The current frontend is suitable for visual prototyping only. It is not safe to deploy by swapping a few arrays. During A09.1 remove all synthetic fallbacks, unify player IDs with the verified bridge (19 Brandon aliases to 10 research identities), apply both approved player exclusions across every serving path, retain official team/game totals, use actual assets, and separate complete official stats from eligible player-facing analytical subsets.

## 3. Page-by-page final visual structure

Keep accepted layouts, portrait banners, real logo styling, shot court, ranking aesthetic, lineup cards. Use concise overview + deliberate tabs + expandable evidence. Each main view should show one leading visual and a few essential metrics, not repeat all subsequent tabs. At desktop, aim for one or two screenfuls of primary content; this is a design guideline, not a rigid height cap. No further layout options required unless a specific design problem warrants them.

| Page | Keep | Reorganize / add | Remove or move to details |
|---|---|---|---|
| Teams | Directory, Brandon spotlight, cinematic profiles | Overview: record, scoring profile, strengths. Roster: full school-season roster. Tendencies: historical vs forecast action share plus Brandon defense, labeled comparison courts. Matchups: one opponent spotlight, up to three selected defenders, compact comparison with evidence, save staff choice. | Duplicated rank, generic team intro, forecast placeholders, inferred position defense tags. |
| Players | Portrait grid, filters, cinematic banner | Overview: essential stats and real findings. Shooting: difficulty and personalized value. Play Types: first/last roles and explicit assists. Playing Together: matched with/without comparison. Game Log and Season History. Include role opportunities as evidence-led suggestions, not minute instructions. | Long continuous profile, duplicated metrics, arbitrary 'best pair' or role claims, prior-season fallback. |
| Rotations | Editorial timeline and game selector | Overview: timeline for a specific game, season usage otherwise. Playing Time: team/player, continuous/cumulative, actual vs expected shooting with counts. Rest & Return: post-return performance by rest period. Bench Usage: per-40 production, Q4 and conference workload, contextual trial evidence. | Margin overlay off by default. No invented fatigue, optimal time or pointless redistribution tool. |
| Lineups | Headshot cards and comparison | Main categories; separate score-state and size. Balanced: five bars, real eligible measures and comparative sample. Changing One Player: same-core evidence and supporting games. | Repetitive labels, fabricated index or missing measures. Keep small samples visible but separate. |
| Offense | Compact gradient header, selected scoring-first layout | Overview: points deficit waterfall, Four Factors, 1–3 findings. Play Types: volume vs efficiency, quick play/first decision, opponent benchmarks. Shot Creation: three roles (first player / recorded assist / shooter), actual vs expected by action. Turnovers: frequency and cost. Simulator: one conditional trial at a time. | Intro copy, repeated charts, unverified passed-to link, multiple overlapping sliders. |
| Defense | Compact matching header, opponent-actions-first | Overview: most meaningful scoring problems and strengths. Opponent Actions: frequency, total points and efficiency; high ball-screen split plus earlier opponent comparison. Shot Defense: shot quality vs finishing and recorded matchups. Turnovers & Transition: next control sequence by start, compact film queue; rebounding and recovery evidence. | All tabs repeated on overview, red-heavy panels, inferred assignments and generic cause text. |
| Shooting | Spatial court and beside-court filters | Chart / Shot Quality & Difficulty / Personalized Shot Value / Compare as distinct views. Frequency, conversion and expected points use the same shots. Difficulty distribution plus who makes hard shots. Zone shortfall and recurring game evidence. | Long all-in-one page, repeated explanation, artificial tier adjustments, comparisons with no attempts. |
| Games | Schedule table and recap-first | Recap: score, key dynamic findings, scoring bridge and essential flow. Box Score, Shooting, Lineups & Rotations, Game Plan as tabs or compact linked details. Home vs Away separate directory tab, with observed/same-opponent/qualified adjusted. | Fixed takeaways, long duplicated game page, false win probability at unsupported clock points, notes mixed with immutable stats. |
| Canada West Stats | Leader visual, ranking bars, tables, scatter | Team/player selectors and compact metric categories; official standings, pace/efficiency, shooting zones, play types, workload, comparable/winning styles. Show counts, scope and selected team's rank. | Stale year message, 42-player limitation in real system, redundant top button strips. |

## 4. All 39 canonical features — coverage obligations

Use backend `editorial/WEBSITE_CAPABILITY_VISUALIZATION_MAP.csv` as ID authority, not the AI Studio invented F01–F39 register. Crosswalk IDs; do not renumber the backend registry. All 39 have a home, even if a capability is evidence-only or withheld:

- **Teams:** TM01 team stats; TM02 roster/season continuity; TM03 opponent forecast; TM04 matchup planner.
- **Players:** PL01 season stats; PL02 game logs; PL03 limited-minute roles; PL04 season history; PL05 shooting/offense/defense; PL06 teammate comparison; PL07 play-type role comparison.
- **Rotations:** RT01 timeline; RT02 time/rest; RT03 bench trial (do not restore pointless simulator; evidence/conditional staff trial only if useful and validated); RT04 Q4/workload.
- **Lineups:** LU01 exact and smaller groups; LU02 verified size/position; LU03 changing one player; LU04 balanced categories.
- **Offense:** OF01 play sequence; OF02 turnover risk and cost; OF03 bounded simulator.
- **Defense:** DE01 opponent shot quality/actions; DE02 recorded matchups; DE03 rebounds/transition.
- **Shooting:** SH01 court; SH02 quality/difficulty/above expected; SH03 personalized selection.
- **Games:** GM01 results/box; GM02 scoring runs; GM03 saved plan; GM04 venue.
- **Canada West:** CW01 standings/team stats; CW02 player leaders; CW03 winning styles; CW04 zones; CW05 play types; CW06 efficiency and pace; CW07 workload.

Additional connected insights (pace and shot-budget, first decision, finishing by zone, defensive recovery and three separate creation roles) belong within those existing features, not five new main pages. No need to increase the count. The dynamic engine should route by team, game, player, scope, and relevant feature, with click-through supporting IDs and no-finding state. A backend report alone is not proof this works in frontend.

## 5. Independent wording corrections

The final proposed library is much clearer, especially the two-level explanations. Model source confirms inputs: shot value, zone, guarding label, motion type, first and last actions, delivery tag, short-clock flag; basket distance, squared distance, absolute lateral location and depth. No continuous defender proximity or current score. A first action is not a proven pass. Use the following exact editorial direction, with detail only on demand:

| UI source wording | Replacement / behavior |
|---|---|
| `Estimated make difficulty ... defender proximity` | **Shot Difficulty:** How hard a shot is to make. We look at past shots taken from similar spots, whether the shooter was guarded, and whether they shot off the catch or dribble, when recorded. In the info panel add how the play started and ended, whether a delivery was recorded, the late-clock tag, and all other verified inputs. A shot with a 30% chance of going in has 70% difficulty. Guarding may be unknown. |
| Shot quality | **Shot Quality:** The average points a shot like this is worth, based on its chance of going in and whether it is worth two or three points. Example: a three made 40% of the time is worth 1.2 points on average. |
| Personalized shot value | **Shot Value for This Player:** Estimated points from a shot after taking into account how this player has made or missed earlier two- and three-point shots. Small samples are pulled toward the general estimate. |
| Above expected | **Points Above or Below Expected:** Points actually scored minus the points expected from those same shots. |
| Pace | **Pace:** Estimated number of possessions each team has in a 40-minute game. A possession is a trip with the ball. Explain FGA + turnovers + 0.44×FTA − player ORB, average teams, adjust for overtime in details. Not measured speed. |
| `How Often We Use Each Play vs. Points per Play` | **Play Frequency and Scoring** (axes: Share of recorded plays; Points per recorded play). |
| `How the Shot Was Created: Play Sequence Flow` | **How Plays Lead to Shots** (first recorded player; recorded assist, if any; shooter). |
| `Offensive Practice Scenario Simulator` | **Scoring Simulator**. Conditional, one change at a time unless opportunity ledger supports combining. |
| `Recorded Individual Matchup Contests` | **Shots Defended**. Recorded defender on those shots, not proof of assignment or complete defensive responsibility. |
| `High Ball-Screen Breakdown: Handler Scoring vs. Passes Out` | **High Ball Screens** (Ball handler / Following a recorded pass, only if pass evidence supports it; otherwise recorded delivery vs no recorded delivery). |
| `Reserve Production & Short-Stretch Performance` | **Bench Performance**. |
| `Starter Rest Minutes Covered by Reserves` | **Bench Minutes and Starter Rest**. Descriptive overlap, no causal claim. |
| `Small-Sample Pooled` | **Adjusted for Small Samples**. Info: fewer opportunities mean the estimate is closer to the team comparison. |
| `Top Performer Evidence` / `Highest-Yield Action` | Remove fixed takeaway slots; use actual finding-specific titles. |
| `Pts Off Turnovers Edge` | **Points After Turnovers**. |
| `Conference Feed Scope Notice` | Short factual scope note, e.g. 'No regular-season games available for this selection.' No old-season substitution. |
| `Defensive Rebound %` | How often the team gets the rebound after its opponent misses, among recorded rebound opportunities. Do not equate this with all misses. |
| `on-court differential` | Points scored minus points allowed while the player was on the court. |

Keep 1–2 sentences only where needed. Use common basketball terminology and explicit units. Long calculations, denominators, coverage and examples belong in accessible info controls. Missing is not zero. Do not conflate points per shot, field-goal percentage, effective FG%, points per recorded play and points per possession. Review actual rendered copy once the real language engine is connected; this is a targeted static-source editorial review, not proof that every live string is accepted.

## 6. Final development and acceptance sequence

**AI Studio V7 now:** reorganize these views and showcase the research relationships. Preserve brand, accepted layouts and directories; no complete redesign. Implement only coherent demo interactions; keep actual integration contracts explicit. Update coverage crosswalk with canonical IDs and real prototype status. Hide reviewer controls. Do not introduce production models, private data, paid APIs or new subscriptions. Do not send backend archives containing raw data; attach this document plus A07 spec. The next exported source should include a scope-aware data adapter boundary (demo now, real later) and a list of unsupported features, not fake 'complete' claims.

**Then:** review actual rendered pages, only key changed sections and functionality; verify all routes, season filters, no-data states, chart labels, keyboard and responsive behavior. Export code on user approval. Codex A09.1/A09.4 connects real IDs, assets, data, validated models, dynamic findings and approved language; upcoming forecasts, timing tiers, identity normalization and exclusion checks are mandatory. Verify actual numerical results against independently queried rows at A10. No deployment until explicit approval; existing V24 remains intact.

## 7. Reproduction snippets

Run from extracted research directory with pandas. These snippets reproduce selected independent checks rather than calling the supplied verification script:

```python
import pandas as pd
f = pd.read_csv('data/fixtures.csv')
m = pd.read_csv('data/margin.csv')
s = pd.read_csv('data/shot.csv')
assert not f.duplicated(['season','game','team']).any()
assert (f.groupby(['season','game']).size() == 2).all()
assert (f.points-f.points_allowed == f.margin).all()
assert not s.duplicated(['season','game','event_id']).any()
assert (m.recalc_volume+m.recalc_conversion+m.recalc_free_throws-m.actual_margin).abs().max() < 1e-8
assert (s.value*s.qualifier_tree-s.opportunity_points).abs().max() < 1e-6
assert (1-s.qualifier_tree-s.difficulty).abs().max() < 1e-8
b = m.query('season=="2026-27" and team=="brandon"')
o = m.query('season=="2026-27" and opponent=="brandon"')
j = b.merge(o[['game','player_oreb','eFG']], on='game', suffixes=('','_opp'))
print((j.fga<j.opp_fga).sum(), (j.tov>j.opp_tov).sum(), (j.player_oreb<j.player_oreb_opp).sum(), (j.eFG<j.eFG_opp).sum())
print((j.recalc_conversion<j.recalc_volume).sum())
x = s.query('season=="2026-27"').copy()
x['side'] = x.team.eq('brandon').map({True:'Brandon', False:'Opponents'})
print(x.groupby(['side','value']).agg(attempts=('value','size'), makes=('fgm','sum'), actual=('fg_points','sum'), expected=('opportunity_points','sum')))
```

Remaining limits: No independent re-training of the models, no raw-provider reconciliation beyond the supplied exports, no full UI runtime or rendered testing, no certification of all individual insights. These checks and source findings are sufficient for a targeted final prototype revision, not production release.
