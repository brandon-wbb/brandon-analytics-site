# Brandon Basketball Analytics — design-only content blueprint
Independent editorial/layout proposal • based on the December 13 closure package
Status: content layout proposed for user approval. This is not production acceptance or authorization to connect data.

## Design rules
Keep the strongest V8 AI Studio visual foundation, not the paused V9 styling. Use authentic athletics branding, a light background, condensed athletic headings, tabular numbers, integrated portraits, rich but selective gradients, subtle texture and directional lighting, restrained shadows, editorial composition, and meaningful team and outcome colours. Use real asset slots with neutral placeholders, not invented athlete images. The interface must be clean before decorative effects are added.
Each overview has a compact header, one lead analytical visual, at most two or three supporting modules, and a small dynamic takeaway area only when a qualified finding exists. Use actual page routes, contextual tabs, local filters and expandable evidence; do not stack all tabs into a single scrolling page. Tables can paginate. Keep no-data states compact. Never show internal research IDs, development status, data plumbing, or this document's instructions in the product.
Every chart has a readable unit, consistent scale, accessible labels, and a direct path to the supporting records. Preserve observed vs estimated vs hypothetical distinctions. Do not imply absent defender tags mean open shots. Do not create fixture forecasts, fine-zone ranks, or substitution prescriptions without the required approval.
Design with clearly labeled historical example data or synthetic placeholders; never connect the warehouse or expose provider keys or excluded identities. Do not implement analytical formulas in the design prototype.

## Exact page organization

### Teams
**Entry:** Directory → Team profile. All 17 school cards; Brandon featured once. Select a school to open the profile. Compact cinematic logo/record banner with team-specific branding.

| Tab | Canonical features | What to show |
|---|---|---|
| Overview | TM01 | Record, traditional totals/averages, pace and offensive/defensive ratings, Four Factors, one team-versus-conference comparison, dynamic strengths/areas to improve. No duplicate full charts. |
| Roster | TM02 | Portrait roster cards, season and returner filter, verified position/height/jersey and player links. |
| Tendencies | TM03; TM01 | Action frequency and efficiency, observed offensive/defensive shot charts with local filters; historical forecast versus past action share with date. Future fixture forecasting withheld until verified schedule/inference exists. Show no forecast if unavailable. |
| Matchups | TM04 | Opponent spotlight (portrait, position, height, shot areas, common plays); choose up to 3 defenders; aligned portrait comparison for direct attempts and similar shooters, distinct counts and outcomes. Optional area/action filters and evidence drawer. Coach chooses matchup; no automated ranking or unsupported fit labels. |

### Players
**Entry:** Directory → Player profile. Portrait cards; searchable team, season and position filters. Profile has cinematic player banner, a compact box-stat strip and clearly scoped findings.

| Tab | Canonical features | What to show |
|---|---|---|
| Overview | PL01; PL03; PL04 | Season totals/averages, recent performance, role or development finding when supported. Link season history; do not invent transfer/eligibility. Limited-minute observations include actual minutes and comparable opportunities. |
| Shooting | PL05; SH03 | Shot chart with nearby filters, shot difficulty, expected vs actual points, personalized shot value where modeled, location/mechanic/guard splits. |
| Offense & Defense | PL05; PL07 | Separate players starting plays from finishing plays; compare same-role peers. Recorded defensive shots separate from team defense on court. Expand evidence, never infer passer or assignment. |
| Playing Together | PL06 | Choose teammate. Compare with/without in the same games, separate offense and defense. Show game-weighted and recorded-play-weighted views, counts, sensitivity. Do not rank a strength when they disagree. Role change within close score situations is a separate measure. |
| Game Log & History | PL02; PL04 | Full sortable game log and verified season history; DNP, absent and published minute precision distinct. |

### Rotations
**Entry:** All games / specific game selector. Timeline first for selected game; All Games shows an actual season summary. Portrait rows, separate minutes and +/−, quarter boundaries; scoring margin optional overlay, off by default.

| Tab | Canonical features | What to show |
|---|---|---|
| Overview | RT01 | Timeline or season summary, bench/start minutes and timing coverage; no invented intervals. |
| Playing Time | RT02; RT04 | Choose player/team and metric. Continuous and cumulative minutes separate; actual vs expected scoring, turnovers and shot difficulty; counts and timing tiers. Fourth-quarter comparisons, earlier minutes and score state. |
| Rest & Return | RT02; RT04 | Bench time in game-clock minutes; first two minutes back; compare rest bands and next-day games. Use eligible paired shots, with incomplete timing visible. |
| Bench Usage | RT03; RT04 | Observed bench contribution, minutes, role evidence, conference workload. No minute redistribution slider, fatigue score, or guaranteed playing-time advice. RT03 withheld as a scenario, not hidden as an unfinished control. |

### Lineups
**Entry:** Combinations. Keep the approved lineup-card aesthetic and headshots. Category selector; two-to-five-player sizes, score-state and sample filters.

| Tab | Canonical features | What to show |
|---|---|---|
| Browse | LU01; LU02 | Scoring, Defense, Shooting, Rebounding, Ball Security, Balanced. Cards show members, relevant outcome, games and recorded plays. Only verified size/positions filter; no invented role labels. |
| Compare | LU03; LU04 | Select two combinations; align five category bars and shared-player portraits. Same-four comparisons use matched games, separate offense/defense denominators. Balanced profile uses approved 70/30 index and separate full/partial coverage tiers; small-sample adjustment and leave-one-game sensitivity in details. |

### Offense
**Entry:** Scoring opportunities first. Compact navy feature header with offensive rating, pace and rank. No long introductory text.

| Tab | Canonical features | What to show |
|---|---|---|
| Overview | OF01; OF02; GM02 | Scoring difference waterfall (shot attempts, points per shot, free throws), Four Factors, one meaningful finding. Preserve free throws as a strength where supported. |
| Play Types | OF01; PL07 | Frequency vs effectiveness chart, selected action detail, same-role player comparison, recorded play sequence. Do not count plays as complete possessions. |
| Shot Creation | OF01; SH02 | Compare which plays lead to higher-value shots; expected vs actual, first recorded player and shooter, assists separately. Quick vs longer recorded trips with turnover comparison and matching caveat. Show opportunity quality and finishing separately. |
| Turnovers | OF02 | Turnovers by type, lost shot opportunities, opponent scoring afterward; clear time-window denominator. No assumption that no recorded steal means dead ball. |
| Scoring Simulator | OF03 | One staff-selected change at a time. Baseline, conditional difference, fixed opportunities and explicit trade-offs. No guarantee, no overlapping gains. |

### Defense
**Entry:** Opponent actions first. Compact matching premium header. One useful opponent scoring visual and concise dynamic findings.

| Tab | Canonical features | What to show |
|---|---|---|
| Overview | DE01; DE03 | Defensive rating, opponent shooting and rebounding, highest scoring impact by action. Do not repeat detailed tabs. |
| Opponent Actions | DE01 | Frequency, points per recorded play, total points, conference comparison. High ball-screen handler scoring versus scoring after a recorded pass where supported. |
| Shot Defense & Matchups | DE02; DE01 | Opponent shot chart, expected vs actual, recorded defender outcomes, selected action/area and game filters. Separate team defense on court from recorded shots defended. |
| Turnovers & Transition | DE03; OF02 | Main chart of verified points after changes of control. Only include supported starts and comparable windows; separate turnover/steal categories. Rebounding opportunities and compact plays-to-review drawer. No giant repeated film cards. |

### Shooting
**Entry:** Dedicated shooting workspace. Use the preferred spatial court treatment and exact coordinates. Clear Shots / Heatmap / Zones modes, local sidebar filters and comparable colour scales.

| Tab | Canonical features | What to show |
|---|---|---|
| Shot Chart | SH01 | Team/player, offense/defense, season, game, opponent, point value and available recorded shot attributes. Five broad source areas for reliable rankings; exact plotted shots where available. No unsupported finer three-zone ranks. |
| Shot Difficulty | SH02 | Difficulty distribution (model-estimated miss chance), actual vs expected on the same shots, difficulty vs shot-making scatter and player ranking. Explain what the model measures; show unknown guard classification separately. |
| Personalized Shot Value | SH03 | General expected points vs player-specific expected points from prior shooting, with smaller-sample adjustment; comparison by supported areas. Not a guaranteed improvement. |
| Compare | SH03; SH01 | Two selected players or teams, aligned courts and shared filters/heat scales, attempts, actual/expected/difficulty and zone differences only when each has attempts. |

### Games
**Entry:** Schedule → Recap. Schedule matrix, latest game feature, opponent logos and result/venue labels. Home vs Away accessible directly from directory.

| Tab | Canonical features | What to show |
|---|---|---|
| Recap | GM02; GM01 | Score banner, quarter results, clear scoring margin timeline with correct final margin, scoring breakdown and up to three meaningful findings. Do not force a takeaway. |
| Box Score | GM01 | Both complete teams' boxes, team totals separate, DNP/absent/minute precision clear. |
| Shooting & Plays | GM02; SH01; OF01; DE01 | Game-specific courts and action efficiency, turnover consequences and supported event links. |
| Lineups & Rotations | GM02; RT01; LU01 | Selected game's qualified timeline and groups, without making missing time appear exact. |
| Game Plan | GM03 | Read-only preparation and evidence links; no fake save button. Durable notes and permissions deferred until authorized write path. |
| Home vs. Away | GM04 | Home/away/neutral/unresolved groups, all/wins/losses, team, player, actions, shots and lineups. Same opponents and qualified schedule-adjusted margin; no unsupported adjusted pace. |

### Canada West Stats
**Entry:** Leaderboard first. Preserve the approved rankings aesthetic: featured leader, team marks, gradient bars, portraits, compact sortable tables. Show Brandon's rank without duplicate decorations.

| Tab | Canonical features | What to show |
|---|---|---|
| Standings & Teams | CW01; CW06 | Official standings separate from calculated rankings; team totals, efficiency, pace and Four Factors. Same season/competition/tier for all comparisons. |
| Players | CW02 | Traditional and advanced player rankings, team/position and minimum games/minutes selectors. |
| Shooting | CW04 | Five verified broad areas, frequency, accuracy, shot difficulty and shooting above expected for qualified model cohorts; no ranking unmodeled 2024–25 as zero. |
| Play Types | CW05 | Offensive and defensive action frequency and effectiveness; separate denominators, comparable qualification. |
| Playing Styles | CW03 | Interactive pace/efficiency and other numeric comparison axes. Identify peers from measured values; no unstable categorical team identities. |
| Workload | CW07 | Published minutes, bench and top-five concentration, next-day comparisons; separate exact timing tiers and coverage. |

## Cross-page acceptance requirements
- Global season options: 2024–25, 2025–26, 2026–27; regular season default, postseason and exhibition explicitly separate. Preserve filters on return to directory; no silent earlier-season fallback.
- Overview versus detail: check rendered pages at laptop width; remove duplicate sections, use one lead chart per tab, support pagination and expandable evidence. Preserve readable tables and controls on smaller screens.
- All 39 canonical feature IDs map above. RT03 deliberately withheld; GM03 read-only; TM03 historical forecasts and clearly labeled research only until an approved upcoming fixture exists. Model availability, timing and other conditional requirements remain governed by the metric registry. No approval inferred from a visual placeholder.
- User-facing language: use the independent editorial patch as the first authority for its covered labels; do not expose technical/internal strings from the original library. Remaining text requires editorial review.
- AI Studio is responsible for visual presentation only; Codex later connects approved components to verified metric IDs and data. No frontend implementation, data import, deployment, or production promotion is authorized by this blueprint.

## Analytical acceptance references

See the 39-row feature contract for control scope, evidence, fallback and language IDs. The Proposed Master Language Library supplies the definitions, expandable explanations and missing-data wording. It requires editorial approval. See the filter contract before exposing interactive controls.


## Independent visual review instructions — final design pass

This is a visual brief, not a backend development assignment. Start with the preserved V8 AI Studio export, not the paused V9 local review. Maintain the selected directory/profile layouts. Design only with labeled illustrative records and neutral portraits/logo slots if authentic assets are not present. Do not upload or connect the local analytics databases.

- Compare the current rendering with the earlier preferred design. Preserve the cinematic team/player banners, schedule matrix, portrait grid, lineup cards, editorial rotation bars, court design and Canada West rankings. Repair regressions rather than creating a generic dashboard.
- Each overview should have a short header, one lead visual, two or three supporting sections and optional meaningful takeaways. Details belong in their named tabs or expandable panels. Do not combine every tab into one long scrolling page.
- Use actual team colours and functional result colours. Apply gradients, radial light, texture, portrait layering, soft shadow, jersey-number or logo watermarks only where they help. Use strong athletic headings, readable statistical text, consistent spacing and restrained borders.
- Matchups: a compact opponent spotlight, portrait-led aligned comparison for up to three selected defenders, and expandable evidence. Keep the coach's selection explicit. Do not show fake suitability rankings or fill gaps with guessed numbers.
- Rotations: single-game editorial timeline first; season patterns on All Games; selectable outcome charts for time on court, rest and bench contribution. Do not draw exact timing where it is unavailable. Scoring margin overlay is optional. No bench-minute redistribution slider.
- Offense: scoring-difference waterfall first; keep shot attempts, scoring per shot and free throws separate. Put quick-play turnover comparisons and shot creation versus finishing in the appropriate detailed tabs. The scoring simulator may show a clearly illustrative single-change comparison, never a prediction.
- Defense: opponent action comparison first; separate points after turnovers/transition from shot defense; event examples in a compact drawer instead of repeating large cards.
- Shooting: maintain the large clean court with filters beside it. Show difficulty, expected points, actual points and player-specific expected points separately. Do not imply a hard shot is automatically a bad shot. Shared scales in comparison mode.
- Use semantic outcomes and restrained comparison colors; no red/yellow warning wall. All charts have readable units, honest axes, sample counts where useful, no fake precision, no comparison when a group has no attempts.
- Real insight destinations must have reusable display slots. The current revised candidate runtime only recalculates three insight families; other reviewed findings are historical or await full filter-safe integration. Use labeled examples, not invented findings. Design existing analytical tools as interactive with example inputs, not as production-certified calculations.
- Upcoming opponent forecast, fine-zone ranks, exact minutes for games without verification, automatic substitution recommendations and real saved coaching notes are not production-ready. Preserve their appropriate design context and clean fallback without displaying fake results or fake save actions.
- Review the rendered desktop and mobile views. Capture representative screenshots for every primary page and the key interactive tools, and list changed files. Syntax/build success alone is not visual acceptance.
- Do not expose canonical IDs, these instructions, status codes, technical pipeline language or internal research names in the visible site.

## Independent editorial overrides for key user-facing metrics

Use the titles and concise explanations below. Put expanded explanations behind an information control; do not display every explanation permanently. Where exact model labels are missing, display Unknown rather than assuming open or unguarded.

### Shot Difficulty
How hard a shot is to make, based on past results from similar shots: where they were taken, whether they were guarded and how the shot was created, when recorded.

**Information control:** A difficulty of 60% means shots like this are estimated to miss 60% of the time. The model uses distance and position on the court, two- or three-point value, recorded guarding, shooting motion, the first and final recorded plays, how the ball reached the shooter and a recorded short-clock label. Missing labels stay unknown. It does not use the shooter’s identity or measure defender distance.

### Shot Quality
How many points a shot is worth on average, based on its chance of going in and whether it is worth two or three points.

**Information control:** The general model estimates how often similar shots go in, using the shot difficulty factors. Multiply that chance by two or three. A three-pointer with a 40% chance of going in is worth 1.2 points on average. This is not the actual result of the shot.

### Personalized Shot Value
How many points a shot is worth on average for this player, based on the type of shot and her shooting results in earlier seasons.

**Information control:** Start with the general chance of making the shot. Adjust it using the player’s past results overall and separately on twos and threes. Players with fewer past attempts receive smaller adjustments. Multiply by the shot value.

### Shooting Above Expected
How many more or fewer points a player or team scored than we would expect from the same shots.

**Information control:** Add the expected points for the selected modeled shots and subtract that total from the actual points scored on exactly those attempts. For example, 12 points scored on shots worth 10 expected points is +2.

### Pace (estimated)
About how many times each team gets the ball to begin a possession in a 40-minute game. More possessions generally mean a faster game.

**Information control:** Estimate each team’s possessions using field-goal attempts minus player offensive rebounds plus turnovers plus 0.44 times free-throw attempts. Average both sides, adjust for overtime and average the eligible games.

### Turnover Rate (box estimate)
How often the ball is turned over compared with estimated chances to score.

**Information control:** Divide turnovers by field-goal attempts plus turnovers plus 0.44 times free-throw attempts. This is not turnovers divided by the pace estimate.

### Offensive Rebound %
Of the rebounds players collect after our missed shots, how many our team gets.

**Information control:** Our players’ offensive rebounds divided by their offensive rebounds plus opposing players’ defensive rebounds. Rebounds credited only to the team are excluded.

### Two Most-Used Plays
The percentage of recorded plays made up by the team’s two most-used play types.

**Information control:** Add the counts for the two most-used play types and divide by all eligible recorded plays.

### Scoring From Other Players
Points scored by everyone except the two leading scorers entering that game.

**Information control:** Identify the leading two scorers from earlier games. Subtract their points from the verified team score.

### Who Starts the Play
Which player was listed first on recorded plays that ended with a teammate taking a shot.

**Information control:** This does not identify the passer or prove who created the opening. Show credited assists separately.

### Shot Quality by How the Ball Reached the Shooter
Compare expected points on similar shots with and without a recorded label for how the ball reached the shooter.

**Information control:** Match shots by game, area, point value, starting play and score situation. A missing label does not mean no pass occurred. Keep this comparison in supporting evidence, not a main headline.

### Shooting Results by How the Ball Reached the Shooter
Compare actual points scored on those same matched groups of shots.

**Information control:** Use the same matching as the shot-quality comparison. Do not infer a pass or assist from a missing or present label. Keep this comparison in supporting evidence.

### Team Scoring Together vs. Apart
How many points the team scores per 100 recorded plays with the two players together, compared with the selected player on court without her teammate.

**Information control:** Use games containing both groups. Show an average that gives each game equal weight and a second result that gives each recorded play equal weight. When the direction changes between methods or after removing one game, show “No clear advantage in these games.”

### Team Defense Together vs. Apart
How many points opponents score per 100 recorded plays with the two players together, compared with the selected player on court without her teammate.

**Information control:** Use the same comparison rules as team scoring. Lower is better, but this is a team result, not a measure of one player’s individual defense.

### Response After an Opponent Scoring Run
How the team’s scoring margin changes in the next 90 seconds of game time after an opponent run.

**Information control:** Use verified score and clock records. Compare similar game and score situations with and without the recorded run. Do not attribute the change to a timeout or substitution.

## Editorial safeguards for dynamic findings

- Use team- or player-specific names from a verified record, not hardcoded claims.
- Example scoring takeaway: “We took fewer shots than our opponents. The box-score breakdown shows that extra turnovers and fewer offensive rebounds account for much of that gap.” Only display this when the supporting calculation qualifies. It is an accounting explanation, not proof of cause.
- Example teammate takeaway: “No clear advantage in these games.” Show both comparisons when they disagree.
- When no meaningful finding exists, omit the takeaway area or show a compact neutral state. Do not pad it with routine facts.
- Keep evidence available on click. Do not rename a metric in a way that changes its units or denominator.
