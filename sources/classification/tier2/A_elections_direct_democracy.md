# Cross-cutting classification, Tier 2: elections and direct democracy (10 measures)

Draft prepared by Claude (AI) for the author's review, Oct 20, 2026

Measures: AR-Issue1, SD-ConstitutionalAmendmentJ, KS-ConstitutionalAmendment, WV-A1, SD-ConstitutionalAmendmentL, ND-ConstitutionalMeasureNo1, UT-ConstitutionalAmendmentA, UT-ConstitutionalAmendmentB, ID-HJR4, NM-ConstitutionalAmendment2.

Every class, lean code and precedent match below is a proposal for the author to accept, change or reject. The rules are the pre-registration's (`docs/preregistration.md`, "Cross-cutting rule") as applied to Tier 1 and settled by the author on Oct 18 (`docs/ext_classification/REVIEW.md`, sections 6–7; `docs/preregistration_decisions.md`, "Extension classification decisions", items 1–14):
- narrow test: same mechanism **and** same target, in either direction; statewide measures from any state, 2016–2024;
- a bundled precedent counts if it contains the mechanism; a 2026 bundle is classified by its main part (the first-listed item);
- lean comes **only** from party backing (sponsors' party, party-line roll calls, governor or state-party positions); interest groups never count; no party position found = N; never from the result;
- "state won" = most recent presidential election on or before the precedent's date, same day included;
- no precedent is read strictly;
- voter supermajorities and legislative supermajorities are different mechanisms (IA-A1 ruling).

## How the test was applied

- **Sweep.** The full wikitext of Wikipedia's yearly lists for [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures), [2017](https://en.wikipedia.org/wiki/2017_United_States_ballot_measures), [2018](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures), [2019](https://en.wikipedia.org/wiki/2019_United_States_ballot_measures), [2020](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures), [2021](https://en.wikipedia.org/wiki/2021_United_States_ballot_measures), [2022](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures), [2023](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures) and [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) was downloaded once (Oct 20) and keyword-searched; [2025](https://en.wikipedia.org/wiki/2025_United_States_ballot_measures) was read for sensitivity notes only (outside the window). Search terms are listed in each note. "None found" means none on those pages.
  - Caution: the 2022 page uses a different table layout from the other years, so it was searched separately.
- **In-state candidates.** All rows of `data/curated_t2/{AR,SD,KS,WV,ND,UT,ID,NM}/past_measure_titles.csv` were read; rows are cited as (ST mNN, yes%). In-state precedents that count are named in the notes; the others are dropped there.
- **Presidential winners.** From the state results tables of the Wikipedia [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election), [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) and [2024](https://en.wikipedia.org/wiki/2024_United_States_presidential_election) presidential-election pages (downloaded and parsed Oct 20). The ones used here: CO 2016 Clinton, 2020 Biden; AZ 2020 Biden; OH, AR, SD, ND, AL, FL, LA, ID, IA, KY, MO, NC, OK, SC 2016/2020/2024 Trump; WI 2016 Trump, 2020 Biden, 2024 Trump.
- **Ballotpedia.** Not used (ballotpedia.org is treated as blocked). No workaround was used.
- **Pacing.** At most one request every 12 seconds per site. No site refused.

## 1. Summary table

L/R/N = liberal / conservative / neutral. "not coded" = lean not needed, because another precedent already decides the class.

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| AR-Issue1 | Constitution: only U.S. citizens (meeting elector qualifications) may vote in state and local elections | CO Am. 76 (2020, passed 62.90%, Biden-2020); ND M2 (2018, passed 65.93%, Trump); AL Am. 1 (2020, 77.01%, Trump); FL Am. 1 (2020, 79.29%, Trump); LA Am. 1 and OH Issue 2 (2022, passed, Trump); ID, IA, KY, MO Am. 7 (bundle), NC, OK, SC, WI (2024, all passed, Trump-2024) | CO: **R**; others not coded | **cross-cutting** | possible | high |
| SD-ConstitutionalAmendmentJ | Same: non-citizens added to those disqualified from voting | same set | CO: R | **cross-cutting** | possible | high |
| KS-ConstitutionalAmendment | Same: only U.S. citizens are eligible to vote | same set | CO: R | **cross-cutting** | possible | high |
| WV-A1 | Same: only U.S. citizens who are citizens of the state may vote | same set | CO: R | **cross-cutting** | possible | high |
| SD-ConstitutionalAmendmentL | 60% voter approval for all future constitutional amendments | OH Issue 1 (Aug 2023, failed 42.89%, Trump-2020); AR Issue 2 (2022, 60% for amendments and initiatives, failed 40.88%, Trump); SD Am. X (2018, 55%, failed 45.68%, Trump; SD m13); CO Am. 71 (2016, 55% for initiated amendments, passed 55.69%, Clinton) | OH: **R**; others not coded | **cross-cutting** | no | high |
| ND-ConstitutionalMeasureNo1 | 60% voter approval for all constitutional amendments (legislative and initiated) | same set as SD-L | OH: R | **cross-cutting** | no | high |
| UT-ConstitutionalAmendmentA | How proposed constitutional amendments are published (state-law method instead of newspapers) | none | — | **no precedent** | possible (technical; referral vote not opened) | medium-high |
| UT-ConstitutionalAmendmentB | 60% voter approval for citizen-initiated laws that raise taxes | AZ Prop. 132 (2022, 60% for tax ballot measures, passed 50.72%, Biden-2020); SD Am. C (June 2022, 60% for tax/fee or $10M+ measures, failed 32.57%, Trump; SD m20) | AZ: R (vote shares match the GOP majority; party split unconfirmed) or N; SD: not coded | **cross-cutting** | no | high |
| ID-HJR4 | Only the Legislature may legalize marijuana, narcotics or psychoactive substances (removes the citizen initiative for this subject) | none under the strict reading. *Alternative:* MT CI-118 (2020, passed 57.84%, Trump) | alt: not coded | **no precedent** (alternative: cross-cutting) | no | medium |
| NM-ConstitutionalAmendment2 | Remove the rule that school elections be held separately from partisan elections | none. *Alternative:* FL Am. 1 (2024, partisan school-board elections, failed 55%<60%, Trump) | alt: not coded | **no precedent** | possible (SJR 1 passed 38-0 and 50-9) | medium-high |

**Counts (primary):** cross-cutting 7 (AR-Issue1, SD-J, KS, WV-A1, SD-L, ND-1, UT-B); partisan-aligned 0; no precedent 3 (UT-A, ID-HJR4, NM-2).

**Sensitivity:**
- ID-HJR4 with MT CI-118 counted, or with a broad "who may legalize marijuana" reading: 8 / 0 / 2.
- NM-2 with FL 2024 Am. 1 counted: 8 / 0 / 2 (cross-cutting if FL Am. 1 is R or N).
- No reasonable reading makes any of the seven cross-cutting measures aligned: each has at least one precedent that went against its state's winner (an R measure passing in a Democratic state, or failing in a Trump state).

## 2. Per-measure notes

### Citizenship requirement for voting (AR-Issue1, SD-J, KS, WV-A1)

The four measures use one mechanism and are treated together, as Tier 1 treated CA-P39 and NC photo ID together.

**Narrow mechanism.** A constitutional rule that only U.S. citizens may vote (stated positively, "only a citizen", or as a disqualification of non-citizens). Target: voter qualifications for state (and, in AR, local) elections.
- AR-Issue1: "only a citizen of the United States meeting the qualifications of an elector … may vote", and non-qualified persons may not vote in any state or local election.
- SD-J: adds non-citizens to the list of persons disqualified from voting.
- KS: "only a person who is a citizen of the United States is eligible to vote".
- WV-A1: "only citizens of the United States who are citizens of this state are qualified to vote."
- All four are the same mechanism and target as the 2018–2024 "citizen requirement for voting" amendments. Whether a measure also mentions local elections is a detail of the same target, not a different one.

**Sweep terms.** "citizen", "noncitizen", "non-citizen", "only a citizen", "citizenship".

**Precedents found (all passed):**
- ND Measure 2 (2018, initiative): 65.93% (ND m08; [2018 page](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)).
- AL Amendment 1 (2020, legislature): 77.01% ([2020 page](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures)).
- CO Amendment 76 (2020, initiative): 62.90% (55% needed) ([2020 page](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures)).
- FL Amendment 1 (2020, initiative): 79.29% (2020 page).
- LA Amendment 1 (Dec 2022) and OH Issue 2 (2022, local elections), both legislature-referred, both passed ([2022 page](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures); the 2022 page gives no percentages).
- 2024, all legislature-referred: ID HJR 5 (64.93%, ID m06), IA Amendment 1 (a bundle that also lets some 17-year-olds vote in primaries), KY Amendment 1 (62.43%), MO Amendment 7 (68.44%, a bundle that also bans ranked-choice voting), NC (77.59%), OK SQ 834 (80.73%), SC Amendment 1 (85.94%), WI (70.51%) ([2024 page](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures)).

**Deciding precedent: CO Amendment 76 (2020).**
- Content: "requiring that to be qualified to vote at any election an individual must be a United States citizen"; it also ended 17-year-olds' primary voting (a bundle whose main part is the citizenship rule).
- Lean **R.** Wikipedia's endorsement lists ([2020 Colorado Amendment 76](https://en.wikipedia.org/wiki/2020_Colorado_Amendment_76)): Yes, the **Colorado Republican Party** and House Minority Leader Patrick Neville; No, Senate Majority Leader Steve Fenberg, Speaker KC Becker, House Majority Leader Alec Garnett and some 25 other legislators. (The page does not print party labels for the legislators; that the 2020 majority leaders were Democrats is from my knowledge. The state-party endorsement alone codes it R.)
- Result: passed 62.90% in Colorado, which Biden won in 2020. An R measure passing in a Democratic state goes against party, so the topic is **cross-cutting**.
- No other precedent can undo this: the rule makes a topic aligned only if *every* precedent is partisan and followed its state.

**Others: not coded.** Most were referred by Republican legislatures and passed in Trump states (consistent with alignment); some referral votes may have been bipartisan, which would code them N and also give cross-cutting. Coding them is unnecessary.

**Dropped:**
- AZ Prop. 314 (2024): state immigration crimes, not voter qualifications.
- MA Question 4 (2022): driver's licenses regardless of immigration status.
- Voter-ID measures (e.g. AR Issue 2, 2018, AR m05): proof of identity, a different mechanism (and Tier 1's CA-P39 topic).

**Sensitivity (outside the window).** TX Prop. 16 (Nov 2025), "persons who are not citizens of the United States cannot vote in Texas", passed 72.01% ([2025 page](https://en.wikipedia.org/wiki/2025_United_States_ballot_measures)). Not counted; it would not change the class.

**Consensus flag: possible** for all four. Every precedent passed (no failures, 2018–2024), but most passed with 62–80%, below the original's 75–90% band, and CO Am. 76 drew organized Democratic opposition. Tier 1's Marsy's Law (all passed, often 60–85%) was flagged firm; that would argue for a stronger flag here (see judgment call 4).

**Confidence: high.** The class rests on one precedent's lean, but that lean is a state-party endorsement on an opened page, and an N code would give the same class.

### SD-ConstitutionalAmendmentL: 60% vote to adopt constitutional amendments

- **Narrow mechanism.** A voter-supermajority requirement for adopting constitutional amendments. Target: all future constitutional amendments and revisions (legislative and initiated).
- **Sweep terms.** "55%", "60%", "supermajority", "three-fifths", "vote requirement", "threshold".
- **Deciding precedent: OH Issue 1 (Aug 8, 2023).** It would have raised the approval threshold for all new constitutional amendments to 60% (plus signature distribution in all 88 counties and no cure period: a bundle whose first-listed and main part is the 60% rule). Failed 42.89% ([2023 page](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures)).
  - Lean **R.** "The vote on the issue was split along party lines"; "The amendment was supported by the Republican Party of Ohio and opposed by a multipartisan coalition of groups including the Democratic Party of Ohio"; Gov. Mike DeWine (R) and the Senate sponsors (McColley, Gavarone, both R) are listed in support ([August 2023 Ohio Issue 1](https://en.wikipedia.org/wiki/August_2023_Ohio_Issue_1)).
  - An R measure that failed in a Trump-2020 state goes against party, so **cross-cutting**.
- **Others (not coded):**
  - AR Issue 2 (2022): 60% for constitutional amendments (legislative and initiated) and initiated acts. Failed 40.88% (AR m12; 2022 page). Legislature-referred in a Republican legislature; if R, it also failed in a Trump state (cross-cutting again).
  - SD Amendment X (2018): 55% to approve a constitutional amendment. Failed 45.68% (SD m13; [2018 page](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)). The closest in-state match. Lean not coded.
  - CO Amendment 71 (2016): 55% for citizen-initiated amendments, plus a signature distribution rule. Passed 55.69% in a Clinton state ([2016 page](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures)). Its single-measure page does not exist on Wikipedia (404), so its lean was not coded. Its target (initiated amendments only) is narrower; it counts as a bundle containing the mechanism.
- **Dropped:**
  - SD Am. C (2022) and AZ Prop. 132 (2022): supermajorities for tax measures, a different target (they are UT-B's precedents).
  - FL Amendment 4 (2020): amendments must be approved at two elections. Different mechanism.
  - ND Measure 2 (2024, ND m17): single subject, signatures, and a primary-then-general double vote. Different mechanism.
  - SD Amendment Z (2018, SD m14): single-subject rule. Different mechanism.
  - Legislative supermajorities (FL Am. 5 2018, OR M104): different mechanism, per the IA-A1 ruling.
- **Consensus flag: no.** Three of four precedents failed.
- **Confidence: high.** Every coded or plausible lean gives cross-cutting.

### ND-ConstitutionalMeasureNo1: 60% vote to adopt constitutional amendments

- **Narrow mechanism.** Same as SD-L: 60% of those voting on the question for every proposed constitutional amendment, whether referred by the legislature or initiated.
- **Precedents and lean.** The same set as SD-L. Deciding precedent OH Issue 1 (Aug 2023), R, failed in a Trump state: **cross-cutting**.
- **In-state rows dropped:**
  - ND Constitutional Measure 2 (2020, ND m12, 38.39%): initiated amendments sent to the legislature after voter approval. Different mechanism.
  - ND Constitutional Measure 2 (2024, ND m17, 43.59%): single subject, signatures, double vote. Different mechanism.
  - ND Constitutional Measure 1 (June 9, 2026, ND m21, 66.42%): a single-subject rule for amendments. Different mechanism, and outside the window.
- **Note.** ND voters approved a single-subject rule in June 2026 (66.42%); it is not a precedent for the 60% rule.
- **Consensus flag: no.**
- **Confidence: high.**

### UT-ConstitutionalAmendmentA: how proposed amendments are published

- **Narrow mechanism.** The constitutional rule on public notice of proposed amendments: publication for 60 days before the election "in a manner established by state law" (the Utah Public Notice Website and the Lieutenant Governor's site) instead of in newspapers. Target: notice of proposed constitutional amendments.
- **Sweep terms.** "publish", "publication", "newspaper", "notice", "pamphlet", "voter guide", "website".
- **None found.**
- **Considered and dropped:**
  - CA Prop. 54 (2016): bills must be published online 72 hours before a legislative vote. Different target (legislative bills, not proposed amendments) and a different purpose (a waiting period).
  - AL Amendment 3 (2016): the procedure for deciding whether an amendment is local. Different mechanism.
  - No in-state row matches (UT m01–m19).
- **Proposed: no precedent.**
- **Consensus flag: possible.** It is a technical amendment, but the referral vote (H.J.R. 10, 2025) was not seen: the Utah Legislature's bill page loads its votes by script, and they did not appear in the page opened ([le.utah.gov](https://le.utah.gov/~2025/bills/static/HJR010.html)).
- **Confidence: medium-high.**

### UT-ConstitutionalAmendmentB: 60% for citizen-initiated tax increases

- **Narrow mechanism.** A voter-supermajority requirement (60%) for ballot measures that raise taxes. Target: tax-increasing citizen initiatives.
- **Sweep terms.** As for SD-L, plus "tax".
- **Deciding precedent: AZ Proposition 132 (2022).** "Would require 60% approval for tax initiatives." Passed 1,210,702 to 1,176,327 (50.72%) ([List of Arizona ballot propositions](https://en.wikipedia.org/wiki/List_of_Arizona_ballot_propositions); [2022 page](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures)). Arizona voted for Biden in 2020.
  - Lean. The resolution got "support [of] 53% of votes in the state Senate and 51% in the House" ([Cronkite News, Oct 19, 2022](https://cronkitenews.azpbs.org/2022/10/19/prop-132-called-both-rational-tax-safeguard-anti-democratic-power-play/)). Those shares match the Republican majorities of 16–14 and 31–29 (my knowledge), which suggests a party-line vote. The party split itself was not opened, and a search snippet naming Rep. Tim Dunn (R) as sponsor is **unconfirmed**. The article names no party or governor position.
  - Coded **R** (likely party-line) or **N** (no party position confirmed). Either way: an R measure passing in a Biden state goes against party, and an N measure is cross-cutting anywhere. **Cross-cutting** under both.
- **Also: SD Amendment C (June 7, 2022).** 60% for any ballot measure imposing or raising taxes or fees, or obligating $10 million or more. Failed 59,111 to 122,387 (32.57%; SD m20; [2022 South Dakota elections](https://en.wikipedia.org/wiki/2022_South_Dakota_elections)). A bundle containing the mechanism. Lean not coded. If R, it failed in a Trump state, which also gives cross-cutting.
- **Dropped:**
  - AR Issue 2 (2022) and OH Issue 1 (2023): supermajorities for *all* measures or *all* amendments, not tax measures. Under the strict same-target reading (Tier 1's ND Measure 4 ruling) they don't count. They would not change the class.
  - Legislative supermajorities for taxes (FL Am. 5 2018, OR M104 2018): different mechanism (IA-A1 ruling).
  - CO Prop. GG (2022): a tax table in initiative petitions. Different mechanism.
  - CO Prop. 117 (2020): voter approval of new enterprises. Different mechanism.
- **Consensus flag: no.**
- **Confidence: high.**

### ID-HJR4: only the Legislature may legalize marijuana and other drugs

- **Narrow mechanism.** A constitutional allocation of law-making power on one subject: only the Legislature may legalize marijuana, narcotics or psychoactive substances, which removes the citizen initiative for that subject. Target: the initiative power over drug legalization. Main part: the YES statement says it would "remove the ability for citizens to initiate state statutes that would legalize these substances."
- **Sweep terms.** "initiative" with "exclusive", "only", "legislature", "power"; "marijuana", "cannabis", "psychedelic", "drug".
- **None found** with this mechanism and target.
- **Considered and dropped:**
  - **MT CI-118 (2020).** It lets "the legislature or a citizen initiative … establish a minimum legal age" for marijuana. Passed 57.84% ([2020 page](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures)). This is the nearest: a constitutional rule on *who* may set marijuana law. But it authorizes an age limit; it does not take legalization away from the initiative. Dropped under the strict reading.
  - **FL Amendment 3 (2018).** It gives voters, through initiatives, the *exclusive* right to authorize casino gambling. Passed 71.47% (2018 page). This is the mirror-image device (reserving a subject to one law-maker), but the target is gambling. Dropped (different target).
  - **Marijuana legalization measures** (e.g. MT I-190 2020, SD Am. A 2020, MO Am. 3 2022, OH Issue 2 2023, ND/SD 2024): they legalize; they do not allocate the power to legalize. Different mechanism. In-state: none (ID m01–m07).
- **Proposed: no precedent.**
- **Judgment call.**
  - (a) Counting MT CI-118 gives cross-cutting whatever its lean: L passing in a Trump state, or N.
  - (b) Reading the measure by its practical subject ("marijuana legalization") would admit the legalization measures. Several were backed by Democrats and passed in Trump states (not coded), so that is cross-cutting too.
  - I recommend the strict reading (**no precedent**), as for GA-A1 and MD-Q1 in Tier 1: the device is the removal of the initiative on one subject, and that was not on any statewide ballot in 2016–2024.
- **Consensus flag: no.**
- **Confidence: medium.**

### NM-ConstitutionalAmendment2: school elections no longer required to be separate from partisan elections

- **Narrow mechanism.** Removing the constitutional requirement that school elections be held at different times from partisan elections (it lets school elections be held with partisan elections). Target: the timing of school-board elections.
- **Sweep terms.** "school board", "school election", "partisan election", "election date", "consolidat", "nonpartisan".
- **None found.**
- **Considered and dropped:**
  - **FL Amendment 1 (2024).** It would have made school-board elections partisan. It got 55% but failed the 60% requirement ([2024 page](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures)). Same target (school-board elections), but a different mechanism: party labels on candidates, not the timing of the election. NM-2 does not make school races partisan.
  - **NM Constitutional Amendment 2 (2020, NM m16, 64.44%).** It permits the adjustment by law of terms of non-statewide elected officers and standardizes start dates. Different mechanism (terms and start dates) and a broader target.
  - **SD Amendment V (2016, SD m05):** nonpartisan elections generally. Different mechanism.
- **Proposed: no precedent.**
- **Judgment call.** If FL 2024 Am. 1 is admitted ("rules separating school elections from partisan politics"), the class becomes cross-cutting under any coding except L (and FL Am. 1 was a Republican-legislature referral; lean not coded). I recommend the strict reading.
- **Consensus flag: possible.** SJR 1 (2026; sponsors Sens. Linda M. Trujillo and Natalie Figueroa) passed the Senate 38-0 and the House 50-9 ([nmlegis.gov](https://www.nmlegis.gov/Legislation/Legislation?chamber=S&legType=JR&legNo=1&year=26)).
- **Confidence: medium-high.**

## 3. Judgment calls most likely to change a class

1. **ID-HJR4: strict vs. broad.** Strict gives **no precedent**. Counting MT CI-118 (who may set marijuana law), or reading the topic as "marijuana legalization", gives **cross-cutting**. Recommended: strict (no precedent).
2. **NM-2: does FL 2024 Am. 1 (partisan school-board elections) count?** No gives **no precedent**; yes gives **cross-cutting**. Recommended: no (different mechanism: party labels, not timing).
3. **UT-A.** Strict gives **no precedent**. A broad "public notice of measures" reading would admit CA Prop. 54 (2016), which concerns legislative bills, not amendments. Recommended: no precedent.
4. **Consensus flag for the four citizenship measures.** Proposed **possible**. Every precedent from 2018 to 2024 passed (as with Marsy's Law, which Tier 1 flagged firm), but most passed with 62–80% and CO Am. 76 had organized Democratic opposition. Options: possible (recommended), likely, or firm.
5. **UT-B precedents.** Whether AR Issue 2 (2022) and OH Issue 1 (2023), supermajorities for all measures, count for a tax-initiative rule. Recommended: no (strict same target). The class is cross-cutting either way.
6. **Citizenship deciding precedent.** CO Am. 76 is an initiative bundle that also ended 17-year-old primary voting; its main part is the citizenship rule, so it counts (recommended). If the author drops it, the class depends on the uncoded precedents: it stays cross-cutting if any referral (LA 2022, OH 2022, or a 2024 referral) had a bipartisan vote (N), and becomes aligned only if every one is coded R.

## 4. Unconfirmed items

- AZ Prop. 132: the party split of the 16–14 / 31–29 votes (only the vote shares were opened) and the sponsor, Rep. Tim Dunn (R) (search snippet only). Neither changes the class.
- CO Am. 76: party labels of the legislators listed as opposing (the Colorado Republican Party endorsement, which was opened, decides the code).
- Leans of AR Issue 2 (2022), SD Am. X (2018), SD Am. C (2022), CO Am. 71 (2016), MT CI-118 (2020) and FL Am. 1 (2024): not coded. None decides a primary class.
- The UT H.J.R. 10 (2025) referral vote: not visible on the page opened.
- Referral votes for the 2022–2024 citizenship referrals: not opened, not needed.
- None of these changes a primary class.
