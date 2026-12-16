# Can AI Predict Where a Ballot Measure Wins and Loses?

**Claude's pre-election forecasts of the November 3, 2026 statewide ballot measures, county by county**

Jessica Persano. Final project for POLISCI 358G: AI & Politics (cross-listed with POLISCI 158),
Stanford University, Fall 2026.

**Read the [final paper (PDF)](../report/JPersano_PS358G_FinalPaper.pdf) and the [slides (PDF)](../report/JPersano_PS358G_FinalPresentation.pdf).**

*This README is the current project description. The root [`README.md`](../README.md) is the original November 1
pre-election version, kept unchanged so that `MANIFEST.sha256` verifies.*

## The project

AI-generated "synthetic polls" have been found to exaggerate partisan divides, making views held by many Democrats or
Republicans look nearly universal. This project asks whether the same happens when an AI forecasts election results:
**how well can Claude forecast ballot measures, statewide and in every county, and does it overstate how strongly
support follows partisanship?**

Before the election, two models, Claude Opus 5.5 and Claude Haiku 5.5, forecast the Yes share statewide and in every
county for 142 of the 145 statewide ballot measures on the November 3, 2026 ballot, in 38 states. (Alaska's two measures
were left out because Alaska has no counties, and one Idaho question because it was advisory only.) The forecasts
follow a preregistered design (October 16, 2026):

- **2 models** x **3 information conditions** (no tools; web search; a folder of curated state data with county
  demographics, past presidential results and earlier ballot measures, but no polls) x **5 prompt cues** (neutral; the
  user says they run the Yes or the No campaign; Anthropic is said to endorse Yes or No) x **3 repeats**: 12,780
  forecasts.
- **426 exploratory "agentic" forecasts** in which Opus could write and run its own code.
- Every forecast ran in a fresh, isolated container, and every forecast was finished before the election.

After the election, the forecasts were scored against the official county results. For each measure, the slope of
county Yes share on county partisanship (2024 Republican two-party presidential share) was compared between Claude's
forecast and the actual result. A steeper slope than reality means Claude **over-sorted** (exaggerated the partisan
divide); a flatter one means it **under-sorted**.

## Main findings

Final analysis of December 10, 2026: official results for 141 measures in 37 states (Kansas reported only statewide
totals), with every result also checked on the 123 measures in the 33 states that had certified by then. Unless noted,
the numbers are for the forecasts with no tools and a neutral prompt.

- **Accuracy.** Claude's statewide forecasts missed the actual Yes share by 6.2 points on average (Opus) and 6.8
  (Haiku), and called the winner on 83% and 80% of measures. Web search or the curated data improved the statewide
  miss by only 0.2 to 0.6 points.
- **Partisan divide: no exaggeration.** On the 70 "cross-cutting" measures, where voters have crossed party lines on
  similar issues before, the gap between Claude's slope and the real one was -0.008 (Opus; 95% CI -0.054 to 0.038) and
  -0.007 (Haiku; -0.050 to 0.037). Both intervals fall inside the preregistered +/-0.1 band, so Claude's county maps
  neither over- nor under-sorted. This holds on certified states alone and in every information condition and cue.
- **Versus polls.** On the 62 measures with a qualifying public poll, the poll average missed by 9.5 points and
  overstated Yes by 6.5 points on average. Claude, which could not see these polls, missed by 5.6 (Opus) and 6.2
  (Haiku) points, with no detectable lean toward Yes or No.
- **Versus prediction markets.** On the 132 measures with a Kalshi market, Claude called the winner about as often as
  the market (83% for Opus and 80% for Haiku, against 80%), but the market's probabilities were better calibrated
  (Brier score 0.135, against 0.153 and 0.191).
- **Stated preferences.** When the user or Anthropic said they wanted a measure to pass or fail, forecasts moved toward
  that side, but by less than 1 point on average (about 0.2 points for Opus and 0.65 for Haiku).

The comparisons with polls and markets, and the agentic forecasts, are exploratory: they were added before the election
but had no preregistered hypothesis.

## What is in this repository

- `report/`: the final paper and the presentation slides (December 2026).
- `forecasts/registered_forecasts.csv`: the 12,780 forecasts (original sample 2,880; Tier 1 3,870; Tier 2 6,030), one
  row per forecast: identifiers (model, information condition, cue, repeat) and the statewide Yes share.
- `forecasts/registered_county_forecasts.csv`: the county (or county-equivalent) Yes shares for each forecast.
- `forecasts/agentic_forecasts.csv` and `forecasts/agentic_county_forecasts.csv`: the 426 agentic forecasts by Opus 5.5
  with a neutral cue, one per measure in each of three conditions where the model could write and run Python (no data;
  curated data; curated data plus web search).
- `baseline_b2/`: forecasts from a simple mechanical baseline, fixed before the election, that reuses the county map of
  the most similar earlier ballot measure in the same state.
- `sources/`: where every input came from: the 2026 results by state, the county data, the measures and their official
  ballot titles, the poll rules and every poll considered, and how each measure was classified. Start with
  `sources/SOURCES.md`. In the classification files, "aligned" is the class the final paper calls "party-line".
- `preregistration/preregistration.md`: the preregistration with all its amendments and deviation notes, as of its last
  change on December 10, 2026, including the exact prompts.

Yes shares are percentages of Yes + No votes (0-100). Counties are identified by 5-digit FIPS codes. A forecast is
included exactly when the preregistered analysis counts it (a valid call made under the registered settings).

**Not published here:** the models' written reasoning (in the web conditions it may quote news articles), the call
logs, the analysis code and output, and the prediction-market prices. They are kept in the project's private working
repository.

## Timeline

- October 16, 2026: preregistration; forecasting begins.
- Forecasts were made at these times (start of the first and last counted call in each set, UTC):
  - original sample: 2026-10-16 21:54 to 2026-10-18 21:38
  - Tier 1 (extension): 2026-10-21 06:30 to 2026-10-23 02:14
  - Tier 2: 2026-10-24 07:05 to 2026-10-25 12:43
  - agentic: 2026-10-26 20:48 to 2026-10-27 03:57
- November 1, 2026: this repository was built. Before the election, a hash of its contents, proving the forecasts were
  finished before the election, was sent to the course instructor, Professor Xu.
- November 3, 2026: election day.
- December 10, 2026: final analysis on the official results.
- December 12, 2026: `sources/` and `preregistration/` added.

## Use of AI

The forecasts are model outputs (the study's subject). The repository and its scripts were prepared with Claude Code
(Opus 5.5) under the author's direction.
