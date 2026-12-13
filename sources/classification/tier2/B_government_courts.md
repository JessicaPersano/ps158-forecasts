# Cross-cutting classification, Tier 2 measures: executive, legislature and courts (12 measures)

Draft prepared by Claude (AI) for the author's review, Oct 20, 2026

Every class, lean code and precedent match below is a proposal for the author to accept, change or reject. The rules applied are the pre-registration's "Cross-cutting rule" (`docs/preregistration.md`) and the author's Tier 1 rulings (`docs/ext_classification/REVIEW.md`, sections 6-7; `docs/preregistration_decisions.md`, "Extension classification decisions" 1-14):
- narrow test: same mechanism **and** same target, in either direction;
- a bundled precedent counts if it contains the mechanism; a 2026 bundle is classified by its main part (the first-listed item, as for MO-A6 and MA-Q9);
- lean comes **only** from party backing (sponsors' party, party-line or bipartisan roll calls, the governor's or a state party's position). Interest groups never count. No party position found = N (the I-1491 ruling). Never coded from the result;
- strict no-precedent reading.

HI-Question1 is in the statewide tests only (Hawaii has fewer than 10 county units), but it is classified here because the bias tests use the class.

## How the test was applied

- **Sweep.** The full wikitext of Wikipedia's [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures), [2017](https://en.wikipedia.org/wiki/2017_United_States_ballot_measures), [2018](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures), [2019](https://en.wikipedia.org/wiki/2019_United_States_ballot_measures), [2020](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures), [2021](https://en.wikipedia.org/wiki/2021_United_States_ballot_measures), [2022](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures), [2023](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures) and [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) ballot-measure pages (downloaded Oct 20, 2026) was keyword-searched for each mechanism (terms in each note). The [2025 page](https://en.wikipedia.org/wiki/2025_United_States_ballot_measures) is outside the 2016-2024 window and is used only for sensitivity notes. "None found" means none on those pages.
  - **Note:** the 2022 page uses a different table layout (bulleted titles, no state column per row), so a one-line-per-measure index built from these pages drops 2022 entirely. The 2022 page was searched directly in its raw wikitext.
- **In-state candidates.** Every row of `data/curated_t2/{NM,WI,KY,NE,AL,IN,NH,HI}/past_measure_titles.csv` was read. Rows are cited as (ST mNN, yes %).
- **Presidential winners.** From the state results tables on Wikipedia's [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election), [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) and [2024](https://en.wikipedia.org/wiki/2024_United_States_presidential_election) presidential-election pages (downloaded Oct 20). The ones used here: MI 2020 Biden; NH 2020 Biden; NM 2016 Clinton; HI 2024 Harris; AL 2020 Trump; IA 2024 Trump; AR 2020 Trump; ND 2020 Trump; CO 2024 Harris.
- **Sites refused (treated as blocked, not retried by any other route):** sos.nh.gov (403), nmindepth.com (403), capitol.hawaii.gov (403), legiscan.com (403). gc.nh.gov, ballotpedia.org, wvlegislature.gov and elect.ky.gov were not tried (already blocked). One news.ballotpedia.org article was opened.

## 1. Summary table

L/R/N = liberal / conservative / neutral. "not coded" = lean not needed, because another precedent already decides the class.

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| NM-ConstitutionalAmendment1 | Bills the governor does not act on become law (end of the pocket veto); veto messages | none (LA Am. 1, 2023, governor's deadline to act on bills, dropped: a different mechanism) | — | **no precedent** | no | medium-high |
| WI-Q1 | Governor's partial veto may not create or raise a tax or fee | none | — | **no precedent** | no | high |
| KY-ConstitutionalAmendment1 | No pardons or commutations in a window around the gubernatorial election | none under the strict reading. *Alternative:* AL Am. 3 (2022, AL, passed 81.89%, Trump-2020), notice required before a death-sentence commutation | alt: not coded | **no precedent** (alternative: cross-cutting if AL Am. 3 is N) | no | medium |
| NE-CA1 | Length of state-legislative term limits (two to three consecutive terms) | MI Prop. 1 (2022, MI, passed 66.45%, Biden-2020), a bundle with legislative term limits; AR Issue 2 (2020, AR, passed 55.38%, Trump-2020); ND Measure 1 (2022, ND, passed, Trump-2020) | N; not coded; not coded | **cross-cutting** | no | high |
| NM-ConstitutionalAmendment4 | A salary for legislators, capped at state median household income | none (MN Am. 1 2016 and OR M116 2024 create pay-setting bodies: a different mechanism) | — | **no precedent** | no | medium |
| AL-A1 | Main part: how a Lieutenant Governor vacancy is filled (here by election in the first two years of a term) | IA Am. 2 (Nov 2024, IA, passed 81.05%, Trump-2024): the new governor appoints a Lieutenant Governor when the office falls vacant on succession | N | **cross-cutting** (alternative: no precedent) | possible | medium |
| AL-A2 | Process to merge contiguous county school systems | none | — | **no precedent** | no | high |
| IN-PublicQuestion1 | Pretrial denial of bail beyond murder/treason, on proof evident plus a clear-and-convincing finding that no conditions protect the public | NM Am. 1 (2016, NM, passed 87.23%, Clinton-2016), dangerousness-based denial for any felony; AL Am. 1 "Aniah's Law" (2022, AL, passed 80.48%, Trump-2020), listed offenses; CO Am. I (2024, CO, passed 68.34%, Harris) | N (unconfirmed, snippets only); N; not re-coded (Tier 1: N) | **cross-cutting** | **likely** | high |
| IN-PublicQuestion2 | Residence rule for city and town court judges (county or nearest bordering county) | none under the strict reading. *Alternative:* TX Prop. 4 (2021, TX, passed, Trump-2020), a bundle with a Texas-residency requirement for higher-court judges | alt: not coded | **no precedent** | possible | medium |
| NH-Question1CACR13 | Abolish the constitutional office of register of probate | NH Question 1 (2022, NH, 62.88%, failed the two-thirds rule, Biden-2020): the same amendment (NH m03) | N | **cross-cutting** | possible | high |
| HI-Question1 | Deadline for the Senate to act on judicial appointments (30 to 60 days) | HI Question 2 (2024, HI, passed 70.61%, Harris-2024; HI m05), a bundle that put district-court appointments on the 30-day Senate deadline | N (no party position found; roll call not opened) | **cross-cutting** (alternative: no precedent) | possible | low-medium |
| NM-ConstitutionalAmendment3 | Nominating committees screen the governor's appointments to university boards of regents; party-switch rule for regents | none (NV Q1 2020/2024 and AL 2016/2018 trustee measures: different mechanisms) | — | **no precedent** | no | medium |

**Counts (primary):** cross-cutting 5 (NE-CA1, AL-A1, IN-PQ1, NH-Q1, HI-Q1); partisan-aligned 0; no precedent 7 (NM-CA1, WI-Q1, KY-CA1, NM-CA4, AL-A2, IN-PQ2, NM-CA3).

**Sensitivity:**
- AL-A1 if a different method of filling the vacancy (appointment vs. election) is treated as a different mechanism: 4 / 0 / 8.
- HI-Q1 if HI 2024 Q2 is not counted (its main part was the district-court appointment process, not the deadline): 4 / 0 / 8.
- KY-CA1 on the broad reading (any limit on the governor's clemency power) with AL Am. 3 coded N: 6 / 0 / 6.
- IN-PQ2 with TX Prop. 4 (2021) counted: cross-cutting if it is N or an R measure... it passed in a Trump state, so only an N coding makes it cross-cutting; an R coding makes it aligned. Lean not coded.
- No measure in this group is partisan-aligned under any reading I tested, except IN-PQ2 under the broad reading with an R coding of TX Prop. 4 (unlikely; not checked).

## 2. Per-measure notes

### New Mexico

**NM-ConstitutionalAmendment1: bills not acted on become law; veto messages required.**
- **Narrow mechanism.** The default outcome when the governor neither signs nor vetoes a bill after the session (ending the pocket veto), plus a duty to give reasons for vetoes. Target: the governor's action on bills. Main part (first-listed in the certified ballot text): bills not acted on become law.
- **Sweep terms.** "veto", "pocket", "item veto", "line-item", "partial veto", "without signature", "become law".
- **Considered and dropped:**
  - LA Amendment 1 (2023), "Gubernatorial Deadlines on Bills and Legislative Veto Sessions": the governor's deadline to act on a bill is tied to the session in which it passed ([2023 page](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures)). It changes *when* the governor must act, not what happens when the governor does nothing. Different mechanism.
  - PA Question 1 (2021): a veto-proof legislative resolution to end emergency declarations. Different target (emergency powers).
  - Veto referendums (citizen votes on laws): a different instrument that happens to carry the word "veto".
- **Proposed: no precedent.**
- **Judgment call.** If "rules on the governor's time to act on bills" is read broadly, LA 2023 Am. 1 enters. Its lean was not coded (no source opened); it passed in a Trump state, so it would make the measure cross-cutting unless coded R. I recommend the strict reading.
- **Consensus flag: no.**

**NM-ConstitutionalAmendment4: legislative salary capped at New Mexico median household income.**
- **Narrow mechanism.** Setting (here, allowing and capping) the pay level of state legislators. Target: legislators' compensation. New Mexico legislators currently receive per diem only (background; not from an opened source).
- **Sweep terms.** "salar", "compensation", "pay", "legislat".
- **Considered and dropped:**
  - MN Amendment 1 (2016): creates a board to set legislators' salaries (2016 page). Same target, different mechanism (who sets pay, not the pay level or a cap).
  - OR Measure 116 (2024): an independent commission to set certain officials' salaries (2024 page). Different mechanism, and a broader target.
  - NM Amendment 4 (2024; NM m30, 65.67%): county officers' salaries set by county commissions. Different target.
  - CA Prop. 50 (2016) and the 2022 measure suspending pay of indicted officials: suspension of pay, a different mechanism.
- **Proposed: no precedent.**
- **Judgment call.** A broad "legislative pay" reading would admit MN 2016 and OR 2024 (leans not coded). I recommend the strict reading.
- **Consensus flag: no.**

**NM-ConstitutionalAmendment3: nominating committees for university regents; party-registration rule.**
- **Narrow mechanism.** A nominating committee that gives the governor a list from which regents of state universities must be appointed (first-listed), plus student-member selection and a ban on regents who changed party registration in the prior 12 months. Target: boards of regents of state educational institutions.
- **Sweep terms.** "regent", "board of trustees", "university", "board of supervisors", "nominat".
- **Considered and dropped:**
  - NV Question 1 (2020, failed) and NV Question 1 (2024, failed): remove the Board of Regents' constitutional status. Different mechanism.
  - AL Amendment 1 (2016; AL m02, 73.43%) and AL Amendment 3 (2018; AL m18, 60.30%): composition and terms of the Auburn and Alabama trustee boards. Different mechanism (board size and districts, not a screening committee).
  - LA Amendment 1 (2020, failed): allows out-of-state at-large members on university boards. An eligibility rule, not a nominating committee. This is the closest to the party-switch rule, which is a secondary part.
  - NM Amendment 1 (2020; NM m15, 55.63%): a nominating committee for Public Regulation Commission appointees. Same device, different target. Dropped under the same-target principle (as MD 2018 Q1 was for MD-Q1 in Tier 1).
  - NM Amendment 3 (2024; NM m29, 51.41%): who chairs the Judicial Nominating Commission. Different target.
  - SD Amendment R (2016): moves technical schools out from under the Board of Regents. Different mechanism.
- **Proposed: no precedent.**
- **Judgment call.** If "nominating committee for gubernatorial appointments" is read across targets, NM 2020 Am. 1 enters (lean not coded; passed in a Biden state). I recommend the strict reading, as for MD-Q1.
- **Consensus flag: no.**

### Wisconsin

**WI-Q1: partial veto may not create or increase a tax or fee.**
- **Narrow mechanism.** A substantive limit on the governor's partial (item) veto. Target: the governor's veto power over appropriation bills.
- **Sweep terms.** "veto", "partial veto", "item veto", "line-item".
- **Considered and dropped:**
  - WI Questions 1 and 2 (Aug 2024; WI m07, 42.55%; m08, 42.47%): bar delegation of appropriation power and the governor's allocation of federal money without the legislature. Same state and political context (limits on the governor's fiscal power), but no veto mechanism. Different mechanism.
  - Wisconsin's April 2008 partial-veto amendment is outside the window.
- **Proposed: no precedent.**
- **Judgment call.** A broad reading ("limits on the governor's budget powers") would admit WI Aug 2024 Q1/Q2. Both are R-sponsored by my knowledge (not opened) and failed in a Biden-2020 state, which would make WI-Q1 aligned. I recommend the strict reading; the August 2024 questions did not touch the veto.
- **Consensus flag: no.**

### Kentucky

**KY-ConstitutionalAmendment1: no pardons or commutations around the gubernatorial election.**
- **Narrow mechanism.** A time-window prohibition on the governor's clemency power. Target: gubernatorial pardons and commutations.
- **Sweep terms.** "pardon", "commut", "clemency", "reprieve".
- **Considered:**
  - **AL Amendment 3 (2022; AL m31, 81.89%):** the governor must notify the Attorney General and the victim's family before a reprieve or commutation of a death sentence, or the act is void. Same target (the governor's clemency power), but a notice condition on one class of cases, not a time ban. Dropped on the strict reading. Lean not coded.
  - NV Question 3 (2020): meeting schedule and voting rules of the Board of Pardons Commissioners. Different mechanism (board procedure).
  - LA Amendment 1 (2018): felons barred from office unless pardoned. Different target.
- **Proposed: no precedent.**
- **Judgment call.** On a broad reading ("conditions on the governor's clemency power"), AL 2022 Am. 3 counts; it passed in a Trump state, so it gives cross-cutting unless its lean is R. Its roll call was not opened.
- **Consensus flag: no.**

### Nebraska

**NE-CA1: legislative term limit from two to three consecutive four-year terms.**
- **Narrow mechanism.** The length of state-legislative term limits. Target: state legislators. Either direction counts.
- **Sweep terms.** "term limit", "consecutive term".
- **Deciding precedent: MI Proposal 1 (2022).** A legislative referral that replaced Michigan's limits (three House terms, two Senate terms) with a 12-year total in any combination, bundled with financial disclosure. Passed 66.45% ([Wikipedia](https://en.wikipedia.org/wiki/2022_Michigan_Proposal_1)). The bundle contains the same mechanism, so it counts.
  - Lean N. The Senate roll call (No. 205) passed it 26-6: Republicans 15-5, Democrats 11-1 ([MichiganVotes](https://www.michiganvotes.org/votes/2022/senate/roll-call-205)). Majorities of both parties voted yes. Wikipedia describes the earlier initiative effort as backed by "a bipartisan group" (Duggan, D; Bolger, R). The House vote (76-28, per a search snippet) was not opened.
  - A neutral measure that passed in a Biden-2020 state is cross-cutting.
- **Others (not coded):**
  - AR Issue 2 (2020): limits of 12 consecutive years, with a return after a four-year break; passed 55.38% (2020 page).
  - ND Measure 1 (2022): an initiative limiting legislators to eight years in each chamber (and the governor to two terms); passed (2022 page).
  - MO Amendment 1 (Mar 2020, failed): executive-office term limits. Different target, dropped.
  - AZ Prop. 137 (2024): judicial terms. Different target, dropped.
- **Consensus flag: no.**

### Alabama

**AL-A1: Lieutenant Governor vacancy election; legislative officers' pay; travel approval.**
- **Main part.** The first-listed item: an election to fill a Lieutenant Governor vacancy that occurs in the first two years of a term. The pay and travel items are secondary.
- **Narrow mechanism.** How a vacancy in the office of Lieutenant Governor is filled. Target: the Lieutenant Governor.
- **Sweep terms.** "lieutenant governor", "vacanc", "succession".
- **Deciding precedent: IA Amendment 2 (Nov 2024).** When the governor's office is vacated and the Lieutenant Governor becomes governor, the new governor appoints a new Lieutenant Governor (2024 page). Passed 81.05%.
  - Same target (a vacancy in the Lieutenant Governor's office) and the same mechanism (the method of filling it); the direction differs (appointment vs. election), and "either direction counts".
  - Lean N. Per [Ballotpedia News](https://news.ballotpedia.org/2023/04/20/iowa-to-vote-in-2024-on-gubernatorial-succession-amendment/): House 63-34 and Senate 46-3 in 2022; House 81-18 (Feb 1, 2023) and Senate **50-0** (Apr 19, 2023). A 50-0 vote in a 50-member Senate means senators of both parties voted yes. No party breakdown was given.
  - A neutral measure that passed in a Trump state is cross-cutting.
- **Dropped:**
  - AZ Prop. 131 (2022): creates the office, elected on a joint ticket. Different mechanism.
  - OK SQ 798 (2018): joint ticket. Different mechanism.
  - TN 2022 acting-governor amendment and IN Public Question 1 (2024; IN m03, 53.59%): succession to the *governor's* office. Different target.
  - AL Amendment 4 (2018; AL m19, 66.13%): legislative seats left vacant late in a term. Different target.
  - MD Question 1 (2016): party affiliation preserved in vacancy appointments for AG and Comptroller. Different office.
- **Judgment call.** If an appointment rule and an election rule are treated as different mechanisms (rather than two directions of one), there is **no precedent**. I recommend counting IA Am. 2: both decide who fills a Lieutenant Governor vacancy and how.
- **Consensus flag: possible.** IA Am. 2 passed with 81%, with a unanimous Senate vote; but AL-A1 is a bundle that also lets the Legislature set its officers' pay, which can draw opposition.

**AL-A2: consolidation of contiguous county school systems.**
- **Narrow mechanism.** A constitutional procedure (impact study, protest) for merging county school systems. Target: county boards of education.
- **Sweep terms.** "consolidat", "merg", "school district", "school system", "board of education".
- **Considered and dropped:**
  - GA Amendment 1 (2016): state takeover of failing schools (Opportunity School District). Different mechanism.
  - AL Amendment 1 (Mar 2020; AL m20, 24.88%): an appointed state board. Different target.
  - AL Amendment 1 (2024; AL m40, 74.37%): Franklin County school land. Different mechanism.
- **Proposed: no precedent.**
- **Consensus flag: no.**

### Indiana

**IN-PublicQuestion1: denial of bail for any offense on a dangerousness finding.**
- **Narrow mechanism.** An exception to the constitutional right to pretrial bail. Here it reaches any offense, conditioned on proof evident and a clear-and-convincing finding that no release conditions will protect others. Target: pretrial bail (the pretrial side of the author's pretrial/post-conviction split, as for TN-A1).
- **Sweep term.** "bail".
- **Precedents:**
  - **NM Amendment 1 (2016; NM m05, 87.23%).** "Granting courts new authority to deny release on bail pending trial for dangerous defendants in felony cases" (the CSV ballot text). It is the closest match: dangerousness-based denial not tied to a list of offenses. Passed in a Clinton-2016 state.
    - Lean: probably N, but **unconfirmed**. Search snippets say SJR 1 was sponsored by Sen. Peter Wirth (D), passed the Senate 29-9 "with overwhelming Democratic support as well as several Republicans", and passed the House 69-0 (KRQE). The NM In Depth page returned 403. The Legislative Council Service's 2016 amendments guide was opened but gives no votes.
  - **AL Amendment 1 "Aniah's Law" (2022; AL m28, 80.48%).** Denial of bail for a listed set of serious offenses. Lean N: "passed the Alabama House of Representatives unanimously ... the Alabama Senate by a vote of 30–0" ([Wikipedia](https://en.wikipedia.org/wiki/2022_Alabama_Amendment_1)). A neutral measure that passed in a Trump state is cross-cutting.
  - CO Amendment I (2024, 68.34%): removes the right to bail for first-degree murder. Coded N in Tier 1 (TN-A1), not re-opened.
- **Proposed: cross-cutting.** AL 2022 Am. 1 decides it on the Tier 1 treatment. On the strictest reading (dangerousness-based denial only), NM 2016 is the only precedent, and the class then turns on its lean: N (as the snippets suggest) gives cross-cutting; L would give partisan-aligned (an L measure passing in a Clinton state).
- **Dropped:**
  - OH Issue 1 (2022) and WI Questions 1-2 (Apr 2023; WI m03, 66.55%; m04, 67.57%): the bail amount and release conditions, not denial (as in Tier 1).
  - CA Prop. 25 (2020): replacing cash bail. Different instrument.
- **Sensitivity (outside the window):** TX Prop. 3 (Nov 2025), denial of bail for listed violent or sexual felonies (61.39%); AL Amendment 1 (May 2026; AL m41, 81.58%), more offenses added to Aniah's Law.
- **Judgment call.** Is denial for "any offense on a dangerousness finding" the same mechanism as denial for "listed offenses"? I treat both as pretrial denial on a public-safety ground (the same reasoning that gave TN-A1 AL and CO). If they are split, NM 2016 alone decides; its lean should then be confirmed from a roll call.
- **Consensus flag: likely.** NM 87.2% and AL 80.5%, inside or above the 75-90% band; the same as TN-A1.

**IN-PublicQuestion2: residence of city and town court judges.**
- **Narrow mechanism.** Where judges of a local court must live (here relaxed to the county or the nearest bordering county). Target: city and town court judges.
- **Sweep terms.** "resid", "judge", "qualif".
- **Considered and dropped:**
  - TX Proposition 4 (2021): citizenship, Texas residency and experience requirements for higher-court and district judges (2021 page). A bundle that contains a residency requirement for judges, but its target is state appellate and district judges and its residency is statewide. Different target on the strict reading. Lean not coded.
  - CO 2022 measure on the new 23rd Judicial District: judges designated to the new district must establish residence there. Its main part is the designation; target is one judicial district. Dropped.
  - ND Measure 1 (2016) and MD 2022: residency of legislators. Different target.
  - KY Amendment 2 (2020; KY m02, 30.99%): district-judge terms and licensure. The residency clause in Section 122 was existing text, not changed. Different mechanism.
- **Proposed: no precedent.**
- **Judgment call.** "Judicial residency requirements" read broadly would admit TX Prop. 4 (2021). It passed in a Trump state, so it gives cross-cutting if N, aligned if R. Its lean was not checked.
- **Consensus flag: possible** (a technical, local-court housekeeping change), though there is no comparable precedent to anchor it.

### New Hampshire

**NH-Question1CACR13: eliminate the office of register of probate.**
- **Narrow mechanism.** Removing the register of probate from the constitution's list of elected county officers. Target: the register of probate.
- **Sweep terms.** "probate", "register of".
- **Deciding precedent: NH Question 1 (2022; NH m03, 62.88%).** The same amendment, with identical text for Articles 71 and 81 ("Abolish Office of Register of Probate Amendment", 2022 page). It failed: it needed two-thirds. NH went to Biden in 2020.
  - Lean N. The official 2022 ballot notes "(Passed by the N.H. House 294 Yes 43 No; Passed by Senate 21 Yes 3 No.) CACR 21" ([Waterville Valley sample ballot](https://www.watervillevalleynh.gov/sites/g/files/vyhlif1401/f/news/general_election_11.08.22_sample_ballot.pdf)). The [Granite Memo](https://www.granitememo.com/two-ballot-questions-await-nh-voters-on-election-day-heres-what-they-mean) says "Three Republican state senators also voted against", so every Democratic senator voting was yes; a former Republican Speaker called it a "housekeeping measure", and a county GOP chair opposed it. No state-party position was found. Sponsors: Reps. Silber and Ankarberg ([NH Liberty Alliance bill page](https://bills.nhliberty.org/bills/2022/CACR21/revision/36377); party not given there).
  - A neutral measure is cross-cutting wherever it was voted on.
- **Consensus flag: possible.** It is housekeeping, with a 294-43 referral, but the 2022 version reached only 62.9%, below the 75-90% band, and failed.

### Hawaii (statewide tests only)

**HI-Question1: Senate gets 60 days instead of 30 to act on judicial appointments.**
- **Narrow mechanism.** The deadline for the Senate to act on (consent to or reject) a judicial appointment before it takes effect. Target: judicial appointments.
- **Sweep terms.** "confirm", "consent", "appoint", "judicial", "senate".
- **Deciding precedent: HI Question 2 (2024; HI m05, 70.61%).** It made district-court appointments follow the higher-court process, including "(2) A district court appointee to be automatically considered appointed if the Senate fails to reject the appointment within thirty days" (CSV ballot text). It is a bundle whose main part was the appointment process, but it contains the same mechanism (the Senate's deadline on judicial appointments), so it counts. Passed in a Harris-2024 state.
  - Lean: **N by default.** [Hawaii Public Radio](https://www.hawaiipublicradio.org/local-news/2024-10-18/hawaii-constitutional-amendment-ballot-questions) says it "is an initiative from the Senate" and gives no party positions. The bill was SB2927 (2024), per search results; the Legislature's status page and LegiScan both returned 403, so the roll call was **not opened**. Under the I-1491 ruling, no party position found means N, and an N precedent makes the measure cross-cutting.
- **Dropped:**
  - NC 2018 judicial-vacancies amendment: a selection commission. Different mechanism.
  - NM Amendment 3 (2024): the chair of the judicial nominating commission. Different mechanism.
- **Judgment call.** (a) If HI 2024 Q2 is read by its main part (the district-court appointment process), the deadline clause does not make it a precedent, and HI-Q1 is **no precedent**. (b) If the SB2927 roll call turned out to be Democrats-only (Hawaii's Senate has very few Republicans), HI 2024 Q2 would be L, passing in a Harris state, and HI-Q1 would be **aligned**. I recommend cross-cutting, with low-medium confidence.
- **Consensus flag: possible.** It is technical, and the 2024 measure passed with 70.6%.

## 3. Judgment calls most likely to change a class

1. **HI-Q1: does a bundled clause count, and what is HI 2024 Q2's lean?** Counted, with N by default (→ cross-cutting); by main part only (→ no precedent); counted but L if the roll call were Democrats-only (→ aligned). Recommend cross-cutting; the SB2927 roll call is the one fact worth confirming by hand (capitol.hawaii.gov refused).
2. **AL-A1: appointment vs. election to fill a Lieutenant Governor vacancy.** Same mechanism in opposite directions (→ cross-cutting via IA 2024 Am. 2, N) vs. different mechanisms (→ no precedent). Recommend cross-cutting.
3. **IN-PQ1: listed-offense denial vs. dangerousness-based denial.** One mechanism (→ cross-cutting via AL 2022, N) vs. two (→ NM 2016 decides; cross-cutting if N, aligned if L). Recommend one mechanism, as for TN-A1.
4. **KY-CA1: strict (no precedent) vs. broad "limits on clemency" (AL 2022 Am. 3, likely cross-cutting).** Recommend strict.
5. **IN-PQ2: TX 2021 Prop. 4 (judges' residency for higher courts).** Recommend not counted (different target).
6. **WI-Q1, NM-CA1, NM-CA3, NM-CA4:** each is no precedent strictly; the broad readings are named in each note. WI-Q1 is the only one where a broad reading would give *aligned* (WI Aug 2024 Q1/Q2, if R).
7. **Consensus set.** Proposed: IN-PQ1 likely; AL-A1, IN-PQ2, NH-Q1 and HI-Q1 possible.

## 4. Unconfirmed items

- NM 2016 Am. 1 roll calls and sponsor (Senate 29-9, House 69-0, Sen. Wirth, D): search snippets only; nmindepth.com returned 403. Decides IN-PQ1 only under judgment call 3.
- HI SB2927 (2024) roll call: not opened (capitol.hawaii.gov and legiscan.com returned 403). Decides HI-Q1 under judgment call 1.
- MI HJR R House vote (76-28): snippet only. The Senate roll call, which was opened, suffices.
- Iowa party composition for the 81-18 House vote: not checked; the 50-0 Senate vote suffices.
- Leans of AR Issue 2 (2020), ND Measure 1 (2022), LA 2023 Am. 1, AL 2022 Am. 3, TX 2021 Prop. 4, WI Aug 2024 Q1/Q2, MN 2016 Am. 1 and NM 2020 Am. 1: not coded; none decides a primary class.
- Sponsors' parties for NH CACR 21 (2022): not given on the page opened.
- New Mexico legislators' current lack of a salary: background, not from an opened source.
- Results for ND Measure 1 (2022) and NH Question 1 (2022) are from the 2022 Wikipedia page and the NH CSV; the ND percentage was not extracted.
