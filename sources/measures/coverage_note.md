# Coverage: which Nov 3, 2026 statewide ballot measures the study includes, and why

Recorded Oct 20, 2026, for the write-up; updated Oct 22, 2026, when the conditional states were settled. Every open item is now settled (see "Settled after Oct 20").

## The universe

Two independent national lists agree: **145 statewide ballot measures in 39 states** are on the Nov 3, 2026 ballot.
- Ballotpedia, per-state counts: `docs/state_scan/sources/ballotpedia_nov2026_counts.csv`.
- MultiState, measure list: `docs/state_scan/sources/multistate_nov2026.tsv`.

The other **11 states have no statewide measure on the Nov 3 ballot**: Connecticut, Delaware, Illinois, Maine, Mississippi, New Jersey, New York, Oregon, Pennsylvania, South Carolina and Texas.

## What the study covers

| Sample | States | Measures |
|---|---|---|
| Original study (pre-registered Oct 16) | CO 14, MO 5, LA 10, VA 3 | 32 |
| Tier 1 extension (Amendment 2) | CA 14, MA 9, WA 3, FL 3, GA 3, NC 3, MD 3, TN 3, IA 1, WY 1 | 43 |
| Tier 2, committed (Amendment 4) | AL 4, AR 4, HI 2, ID 3, IN 2, KS 1, KY 1, MN 1, ND 2, NE 4, NH 1, NM 7, RI 5, SD 4, UT 2, VT 2, WI 3, WV 1 | 49 |
| Tier 2, conditional (included: all six were built and checked by Oct 21, before the Mon Oct 26 cutoff) | AZ 8, OK 2, MT 3, MI 2, NV 2, OH 1 | 18 |
| **All included** | **38 states** | **142** |

**Rhode Island and Hawaii** (7 measures) have fewer than 10 county units. They are used in the statewide tests (H5/H6, level error) but not in the geography tests (H1–H3, H8). The rule was set Oct 20, before any Tier 2 data were built.

## The 3 measures not included, and why

1. **Alaska, both measures (2).** Alaska has no counties. Results are reported by precinct within 40 House Districts, and district-level absentee, early and question-ballot rows cannot be split exactly into its boroughs. The study's unit is the county, so Alaska cannot be included. See `docs/state_scan/verify/west.md`, "AK".
2. **Idaho, HB 932 (1).** This is an advisory question: a non-binding gun-policy question with six answer choices. The study's rule, set for the original study and kept for every extension, excludes advisory-only questions. Idaho's three binding measures are included.

## How "every possible measure" was established

- **Verification.** Every state with a measure that was not in the original study or Tier 1 was verified on Oct 20 against sources actually opened (`docs/state_scan/verify/`, `SUMMARY.md`). The check covered the 2026 measures, county units, past measures with county results, and the availability of covariates.
- **No state was dropped for being hard to reach.** Sites that refuse scripts were handled by the author's downloads. Where a state's own results site was down (North Dakota) or a legislature site blocked access (West Virginia), alternatives were searched before anything was given up.
- **Exclusions inside included states** follow pre-set rules. They are recorded in `data/curated_build_t2/exclusions.csv` and `docs/preregistration_decisions.md`:
  - advisory questions;
  - local-option questions, e.g. NH's HB 1300, adopted town by town;
  - past measures with no certified county data (KY 2018; KS 2016 and 2019);
  - a past measure invalidated before its vote (HI 2018).

## Settled after Oct 20

- **North Dakota (2 measures): settled Oct 20.** The results site returned, and all 21 past measures were built.
- **West Virginia (1 measure): settled Oct 20.** All 8 past measures and their ballot texts were built.
- **The six conditional states (18 measures): settled Oct 21, all included.** AZ, OK and MT were built and checked on Oct 20, and MI, NV and OH on Oct 21; all six were assembled into Tier 2 and their model-transcribed values spot-checked by the author with no differences. The Mon Oct 26 readiness rule depended only on data readiness, never on any forecast or result. Tier 2 is therefore 67 measures in 24 states (60 in the geography tests, with RI and HI out), and the study 142 measures in 38 states.
