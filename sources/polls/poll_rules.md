# Poll benchmark: rules for which polls count (Amendment 6 §19.4)

Written by Claude (AI) from the author's decisions, October 26, 2026, **before any poll was judged**. A second version the same day, also before any call, added who counts as one pollster, the tie rule, and the clarifications under section A. These rules make §19.4's registered criteria concrete: independent, not self-selected, fielded after the ballot language existed, about this measure, two-way share, each pollster's latest poll by Nov 2. They change none of them. Two points go beyond §19.4's text and are recorded as the author's decisions: how "latest" interacts with the rules (section B), and the tracing requirement (rule 5). Applied to every row of `data/benchmarks/polls_final.csv`, including the polls added on Nov 2.

**Judged blind:** every rule concerns the pollster, the sample, the timing or the wording, never the result. The drafting script never loads the Yes, No or undecided columns. The author's review sheet leaves them out, and asks for the rule 1–4 calls **before** any release is opened by hand (rule 5), since a release shows its numbers.

## A. The five rules

1. **Independent.** Not sponsored, paid for or conducted for a campaign, a party, or an advocacy group or official that has **taken a public side on this measure**. The question is whether the sponsor took a side on this measure, not what kind of organization it is.
   - **News outlets:** a news outlet's poll is independent **even if its editorial board endorsed a side** on the measure (the author's decision). Newsroom polls are published whatever the result, which is the problem this rule guards against.
   - Universities and nonpartisan pollsters polling on their own account are independent. So is an advocacy group or think tank polling a measure it has not taken a public side on. Any doubt is flagged.
2. **Not self-selected.** A probability sample, or a recognized opt-in online panel with weighting (e.g. YouGov). Polls anyone can choose to answer (fair booths, website or social-media polls) do not count.
3. **Fielded after the ballot language existed** (§19.4's wording, made concrete). The language exists from the date the measure's ballot title or text was first officially fixed: for a legislative referral, the legislature's final passage; for an initiative, the official title and summary (or filed text) under which it circulated. Later rewrites (e.g. a court-ordered title) don't move the date. Rule 4 covers whether the question is still about the measure.
   - *In practice:* fieldwork that began on or after the measure **qualified** (dates in `measures_qualified_*.csv`) certainly passes, because the language existed by then. A poll whose fieldwork began before qualification is flagged, and the earlier title date is looked up.
4. **About this measure.** The question names the measure (its number or ballot title) **or** describes its main provision (what it would do), judged against the ballot title in our measures files. A question about the general issue or policy area does not count; neither does one about a different version (e.g. an earlier bill).
5. **Traced to the pollster's own release.** The numbers and dates are checked against the pollster's or sponsor's own release, report, topline or crosstabs. A newspaper or station reporting its own poll counts as the release. A row that can't be traced (no release found, or a release only on a blocked site that the author doesn't check by hand) is **not traced** and does not qualify. Its numbers stay in the file for the record.

### Clarifications, applied the same way to every row (the author's decisions, Oct 26, before any call)

- **Rule 1, undisclosed sponsor:** fails. Independence has to be shown, not assumed, and an unnamed sponsor can't be shown to be independent.
- **Rule 1, what "taken a side" means:** the sponsor publicly supported or opposed **this measure**, for example through an endorsement or a contribution to a committee for or against it. Funding or conducting a poll is not taking a side.
  - *Clarified Oct 30, 2026 (the author's decision, before the step 2 browser check of the Oct 30 rows; the author had already seen the results of rows decided Oct 26-27, including A036 and A001-A007):* a sponsor has taken a side if it publicly supported or opposed the measure through an endorsement, a contribution to a committee, or a statement in its own name: a position on its website, a press release, testimony on its behalf, or an officer stating the organization's position. Bylined pieces by staff or fellows, articles in an affiliated publication, and personal contributions don't count unless presented as the organization's position.
  - *Same date:* a poll by an outlet owned by an organization other than a news organization (e.g. a think tank, advocacy group, party or campaign) is judged as that organization's poll under this line; the news-outlet exemption doesn't apply.
- **Rule 2, undisclosed method:** in this order:
  - (a) If the release doesn't state the sampling method, check the pollster's standing methodology page. If that describes a probability sample or a weighted panel, the poll passes on that basis.
  - (b) If there is still nothing, an **established** pollster passes unless there is evidence the sample was self-selected. **Established** means any of:
    - the organization is an AAPOR Transparency Initiative member;
    - it is rated by a major pollster-ratings source;
    - it has a published standing methodology page describing how it samples.
  - (c) A pollster that isn't established fails.
- **Rule 4, questions described only generally:**
  - a description that states the measure's **main provision** passes;
  - one that names only the **policy area** fails;
  - if the wording isn't available at all (neither quoted nor described in the release), rule 4 can't be judged, so it **fails**.

## B. Which poll per pollster (the author's decision)

- **Who is "a pollster":** the organization responsible for the questionnaire and methodology that releases the poll.
  - **Panel vendors:** a vendor that only supplies the sample or panel (e.g. YouGov for a university poll) is not the pollster.
  - **Several sponsors:** a firm that designs and runs polls for several sponsors (e.g. SurveyUSA for different TV stations) is one pollster, whoever sponsored each poll.
  - **Joint polls:** two firms fielding a poll together count as one pollster, under the lead (first-named) firm.
  - Each row's pollster is recorded in the `pollster_id` column.
- For each pollster and measure, the poll that counts is the pollster's **latest poll that meets rule 4** (about this measure), with fieldwork ending by **Nov 2, 2026**.
- **Ties** (two such polls ending on the same date): the poll whose fieldwork **started later** counts; if the start dates also tie, the **larger sample**; if the sample sizes also tie, the tied polls' two-way shares are **averaged** into that pollster's single figure.
- **If that poll fails rule 1, 2, 3 or 5, the pollster is out for that measure.** There is no fallback to an earlier poll: falling back would turn the rule into "latest traced poll" and put stale numbers in the average.
- The qualifying polls' two-way shares, Yes ÷ (Yes + No), are averaged with equal weight across pollsters (§19.4; done by the analysis code).

## C. Which number, when a release reports several

- **Population:** likely voters if reported; otherwise registered voters; otherwise all adults, flagged.
- **Sample:** the full sample, never a subgroup or region.
- **Question version:** if a release asks two versions (e.g. the ballot title, and a short description), use the one closest to the actual ballot wording.
- **Leaners:** the release's headline numbers. If it reports with and without leaners pushed, use the version it presents first; any doubt is flagged.

## D. Process

1. **Tracing (helper agents, done Oct 26):** the verbatim question, sample type, sponsor, dates and numbers per release (`polls_traced_A.csv`, `polls_traced_B.csv`), and each polled measure's qualification date.
2. **Draft (Claude):** for every row, the rule 1–4 calls and a one-line reason, by a script that never reads the result columns. It then marks each pollster's latest rule-4 poll per measure; only those need rule 5. Rows needing judgment are flagged.
3. **Review (the author), in this order:**
   - (a) rules 1–4 for the flagged rows, on a sheet without results;
   - (b) only then, for the latest rows that are untraced because their release is on a blocked site, open the release in a browser and check the numbers (rule 5, a mechanical comparison).
   - The author's calls are final and recorded in the file.
4. **Nov 2:** new polls since Oct 26 go through the same steps. `polls_final.csv` is committed before polls close on Nov 3.
