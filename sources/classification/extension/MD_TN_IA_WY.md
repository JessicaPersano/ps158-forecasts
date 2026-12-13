# Cross-cutting classification, extension measures: MD, TN, IA, WY (8 measures)

Draft prepared by Claude (AI) for the author's review, Oct 18, 2026

Every class, lean code and precedent match below is a proposal for the author to accept, change or reject. The rules applied are `docs/preregistration.md` lines 230-262 (narrow same-mechanism/same-target test; lean from content and party backers, never from the result; "state won" = most recent presidential election on or before the precedent's date).

## How the test was applied

- **Sweep.** The full wikitext of the Wikipedia pages [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures), [2017](https://en.wikipedia.org/wiki/2017_United_States_ballot_measures), [2018](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures), [2019](https://en.wikipedia.org/wiki/2019_United_States_ballot_measures), [2020](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures), [2021](https://en.wikipedia.org/wiki/2021_United_States_ballot_measures), [2022](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures), [2023](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures) and [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) was downloaded and keyword-searched for each mechanism (terms listed in each note). "None found" means none on those pages.
- **In-state candidates.** All rows of `data/curated_ext/{MD,TN,IA,WY}/past_measure_titles.csv` were read. None is a same-mechanism precedent for any of the 8 measures; the closest ones are discussed and dropped in the notes.
- **Ballotpedia.** Not used for ballotpedia.org pages. One WebFetch of a Ballotpedia News article succeeded (news.ballotpedia.org, the same subdomain cited in `prereg_classification_narrow.md`), and one more Ballotpedia News article was opened for LA 2024 Amendment 1. No workaround was used anywhere.
- **Presidential winners.** The lists in `docs/prereg_classification_proposal.md` (lines 62-68), extended from the state results tables on Wikipedia's [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election), [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) and [2024](https://en.wikipedia.org/wiki/2024_United_States_presidential_election) presidential-election pages:
  - 2016, Trump: AL, FL, GA, KY, LA, MO, MT, NC, ND, OH, OK, PA, SD, TX, WI (added AL, KY, MT, PA, SD, WI).
  - 2016, Clinton: CO, IL, NV, NM, OR (added NM).
  - 2020, Trump: AL, FL, KY, LA, MO, MT, NC, ND, OH, OK, SD, TX (added AL, KY, MT, NC, OK, SD). TX 2020 is from the earlier list; its table row did not parse cleanly.
  - 2020, Biden: CO, GA, IL, NV, NM, OR, PA, WI (added NM, OR, PA).
  - 2024, Trump: FL, LA, MO, NV, ND, TX (added LA, TX).
  - 2024, Harris: CO.

## 1. Summary table

L/R/N = liberal / conservative / neutral. "not coded" = lean not needed, because another precedent already decides the class.

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| MD-Q1 | Constitution requires the Governor's budget to fund state-employee collective-bargaining agreements, including terms set by a neutral arbitrator | none | — | **no precedent** | no | medium |
| MD-Q2 | Temporary substitute appointments to the judicial-discipline commission (recusal, disqualification, expired term) | none under the strict reading. *Alternative* (membership/appointment of the judicial-discipline commission): LA Am. 1 (Dec 2024, LA, passed 53.3%, Trump-2024); GA Am. 3 (2016, GA, passed 62.5%, Trump-2016) | alt: N; GA not coded | **no precedent** (alternative: cross-cutting) | **yes** (technical, unanimous-type housekeeping) | low-medium |
| MD-Q3 | Strip state-constitutional criteria from congressional districting (+ optional Supreme Court original jurisdiction over the congressional plan) | OH Issue 1, congressional redistricting process and criteria (May 2018, OH, passed 74.9%, Trump-2016); CO Am. Y (2018, CO, passed, Clinton); OH Issue 1 (2024, OH, failed, Trump-2024); MI Prop. 2 and UT Prop. 4 (2018, passed, Trump-2016) | N; N (unconfirmed); L; not coded | **cross-cutting** (via OH May 2018) (alternative: no precedent) | no | low-medium |
| TN-ConstitutionalAmendment1 | Allow courts to deny pretrial bail for a listed set of serious offenses | AL Am. 1 "Aniah's Law" (2022, AL, passed 80.5%, Trump-2020); CO Am. I (2024, CO, passed, Harris); NM Am. 1 (2016, NM, passed, Clinton) | N; N; not coded | **cross-cutting** | **likely** (AL 80.5%) | high |
| TN-ConstitutionalAmendment2 | Constitutional ban on a state property tax | ND Measure 4, ban state and local taxes on assessed value of property (2024, ND, failed 36.5%, Trump-2024) | N | **cross-cutting** (alternative: no precedent) | possible (symbolic: TN levies no state property tax) | medium-low |
| TN-ConstitutionalAmendment3 | Marsy's-Law-type rewrite of the crime-victims' rights section | NV Q1 (2018, NV, passed 61.2%, Clinton-2016); OH Issue 1 (2017, OH, passed, Trump-2016); also MT, ND, SD (2016), FL, GA, KY, NC, OK, SD Am. Y (2018), PA (2019), KY, WI (2020): all passed | N; others not coded | **cross-cutting** | **yes** | high |
| IA-ConstitutionalAmendment1 | Two-thirds legislative vote to raise income-tax rates or create a new income tax | FL Am. 5, two-thirds vote to raise state taxes or fees (2018, FL, passed 65.7%, Trump-2016); OR Measure 104, three-fifths vote extended to revenue from exemptions/credits (2018, OR, failed 34.8%, Clinton-2016) | R; R | **partisan-aligned** | no | medium |
| WY-ProposedInitiativePropositionNumberOne | Homestead exemption: share of assessed value of an owner-occupied primary residence exempt from property tax | TX Prop. 4 (2023, TX, passed 83.4%, Trump-2020); TX Prop. 2 (May 2022, TX, passed, Trump-2020); FL Am. 1 (2018, FL, failed 58.1% < 60%, Trump-2016); PA local-option homestead exemption (2017, PA, passed 54.0%, Trump-2016); FL Am. 5 (2024, passed 66.0%, Trump-2024); GA Am. 1 (2024, passed 62.9%, Trump-2024) | N; others not coded | **cross-cutting** | possible (TX 83-85%), but this one is a citizen initiative with a large revenue cost | high |

**Counts (primary):** cross-cutting 5 (MD-Q3, TN-A1, TN-A2, TN-A3, WY-P1); partisan-aligned 1 (IA-A1); no precedent 2 (MD-Q1, MD-Q2).

**Sensitivity:**
- MD-Q2 on the alternative reading: 6 / 1 / 1.
- MD-Q3 read as "enabling a mid-decade redraw": 4 / 1 / 3.
- TN-A2 without ND Measure 4: 4 / 1 / 3.
- IA-A1 with voter-threshold tax measures counted: 6 / 0 / 2.

## 2. Per-measure notes

### Maryland

**MD-Q1: budget must fund state-employee collective-bargaining agreements, including arbitration awards.**
- **Narrow mechanism.** A constitutional duty on the Governor's budget to fund public-employee CBA terms, including terms set by a neutral decider (a funding guarantee for interest arbitration). Target: state-employee labor contracts.
- **Sweep terms.** "collective bargain", "arbitrat", "public employee", "state employee", "labor union", "right to work". None found with this mechanism.
- **Considered and dropped:**
  - IL Amendment 1 (2022), a constitutional right to organize and bargain collectively (2022 Wikipedia page). It creates a general bargaining right for all workers; it does not fund or enforce contract terms. Different mechanism.
  - Right-to-work measures: AL Am. 8 (2016), VA Q1 (2016), MO Prop. A (Aug 2018), TN Am. 1 (2022; also the in-state `TN m01`). They concern union-security rules, not contract funding. Different mechanism.
  - WA/CA 2024 rideshare-driver bargaining measures (2024 Wikipedia page): private-sector drivers. Different target.
  - In-state MD 2018 Q1 (`MD m02`, 89.06%): the same device (a constitutional order that the Governor include something in the budget), but the target is commercial-gaming revenue for schools. Dropped under the same-target principle. In-state MD 2020 Q1 (`MD m04`, legislative power to reallocate the budget): a different mechanism.
- **Judgment call.** If "public-sector collective bargaining" is read broadly, IL 2022 alone would make it aligned (L, passed in a Biden state; the lean is from my knowledge and was not opened). If right-to-work measures were also counted, MO Prop. A (2018; R by content and its GOP-passed SB 19, not opened; failed in a Trump state) would make it cross-cutting. I recommend neither.

**MD-Q2: temporary substitute appointments to the Commission on Judicial Disabilities.**
- **Narrow mechanism.** Filling seats on the judicial-discipline commission temporarily (recall of a former member, or a gubernatorial temporary appointee) when a member is recused, disqualified or term-expired. Target: the judicial-discipline commission.
- **Sweep terms.** "judicial conduct/qualifications/inquiry/disabilities/standards/discipline", "judiciary commission". Four measures on judicial-discipline bodies were found; none has temporary or substitute appointments.
  - **LA Amendment 1 (Dec 7, 2024).** It adds five appointed members (two by the House, two by the Senate, one by the governor), adds malfeasance as a ground for discipline, and assigns investigation to the commission. Passed 53.25% ([2024 page](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures)). Lean N: the four Dec 2024 amendments "received support from a majority of legislative Republicans and Democrats" ([Ballotpedia News](https://news.ballotpedia.org/2024/11/26/louisiana-voters-to-decide-on-four-constitutional-amendments-on-dec-7/)). The right-leaning Pelican Institute supported it; CABL and the left-leaning Invest in Louisiana raised objections ([WWNO](https://www.wwno.org/2024-12-04/what-to-know-about-the-4-constitutional-amendments-on-louisianas-dec-7-ballot)). No exact roll call was opened.
  - **GA Amendment 3 (2016).** It replaced the Judicial Qualifications Commission with one "designed and governed by the General Assembly"; passed 62.50% ([2016 page](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures)). It passed the House at the urging of Rep. Wendell Willard (R) ([AJC](https://ajc.com/news/house-votes-change-panel-that-investigates-judges/VtQjXQVpDScfhvS4fe6HOO)); no vote count or party split was found (several local news pages returned 429/403). Lean not coded.
  - **CO Amendment H (2024).** It creates a new adjudicative board for judicial discipline: a new body and process, not seat-filling. Dropped.
  - **TX Prop. 5 (2021).** It extends the commission's jurisdiction to judicial candidates: commission powers, not membership. Dropped.
- **Proposed: no precedent.** None of these does what Q2 does (temporary substitutes so the existing commission can reach a quorum). The alternative reading ("rules on who sits on the commission") admits LA 2024 Am. 1 (a bundle that contains a membership change): N, passed in a Trump state, so cross-cutting. Either way it is not aligned.
- **Consensus flag: yes.** It is a technical housekeeping amendment of the kind that passes with very large majorities. Maryland's comparable housekeeping amendments in the CSV passed 72.6% (2016 Q1, vacancy appointments for AG and Comptroller) and 75.0% (2022 Q1, renaming the courts).

**MD-Q3: congressional districting criteria removed; Supreme Court original jurisdiction.**
- **Narrow mechanism.** A state-constitutional rule on the criteria for congressional districts (here, declaring that none apply), plus authority for the state supreme court to take original jurisdiction over the congressional plan. Target: congressional maps. The ballot text, as reworded by court order (Sep 3, 2026), says nothing about mid-decade timing.
- **Sweep terms.** "redistrict", "congressional district", "apportion", "gerrymand". The measures that set congressional-district criteria or process are OH Issue 1 (May 2018), CO Am. Y (2018), MI Prop. 2 (2018), UT Prop. 4 (2018), VA Q1 (2020), NY Prop. 1 (2021) and OH Issue 1 (2024).
- **Deciding precedent: OH Issue 1 (May 2018).** Its ballot text promises districts "keeping local communities together" and "more compact", with explicit anti-gerrymandering requirements for a plan passed without bipartisan support. Passed 74.89% ([Wikipedia](https://en.wikipedia.org/wiki/May_2018_Ohio_Issue_1)). That it also gives the Ohio Supreme Court exclusive original jurisdiction over plan challenges is from my knowledge and **unconfirmed**.
  - Lean N. SJR 5 passed the Senate unanimously and the House 82-10; "Lawmakers from both parties collaborated", and House Democratic Leader Strahorn and Republican Speaker Rosenberger both praised it ([Patch](https://patch.com/ohio/cleveland/gerrymandering-reform-passed-ohio-congress-heading-ballots)). A search snippet attributed to the Dayton Daily News gives 83-10, with four Republicans among the noes; that page was not opened (HTTP 429).
  - A neutral measure that passed in a Trump state is cross-cutting.
- **Others:**
  - CO Am. Y: N by my memory of a near-unanimous referral; **unconfirmed**, page not opened.
  - OH Issue 1 (2024): L. The Ohio Democratic Party endorsed Yes ([Wikipedia](https://en.wikipedia.org/wiki/2024_Ohio_Issue_1)). It failed in a Trump state, which is consistent with alignment.
  - MI Prop. 2 and UT Prop. 4 (2018): not coded. Utah Republicans are described as voting against Prop. 4 ([Wikipedia](https://en.wikipedia.org/wiki/2018_Utah_Proposition_4)), and MI Prop. 2 is described as a response to Republican gerrymanders ([Wikipedia](https://en.wikipedia.org/wiki/2018_Michigan_Proposal_2)). If coded L, both are L measures that passed in Trump-2016 states, which is cross-cutting again.
  - So the class is cross-cutting on almost any coding.
- **Dropped:**
  - MO Am. 1 (2018) and Am. 3 (2020): state-legislative maps only.
  - NJ Q3 (2020) and WA SJR 8210 (2016): timing of the process only.
  - SD Am. T (2016): a commission for legislative districts.
- **Judgment call (important).** The author classified CO-A86 (limits on changing a final map) and MO-PA (a referendum on a legislature-drawn map) as no precedent, on the grounds that mid-decade map politics is a different topic. If MD-Q3's main part is read as "enable the 2026 mid-decade congressional redraw" rather than "congressional districting criteria", it becomes **no precedent**. I lean toward the text-based reading (criteria and court jurisdiction), because the printed question is about criteria, but this is a close call.
- **Consensus flag: no.**

### Tennessee

**TN-ConstitutionalAmendment1: deny pretrial bail for listed serious offenses.**
- **Narrow mechanism.** An exception to the constitutional right to pretrial bail for a defined list of offenses. Target: pretrial bail. This is the pretrial side of the author's pretrial vs. post-conviction split. Post-conviction bail (LA-CA3) is the other side; this measure is pretrial.
- **Sweep term.** "bail".
- **Deciding precedent: AL Amendment 1 "Aniah's Law" (2022).** It authorizes denial of bail for enumerated offenses, which is the same mechanism and target. Passed 1,020,464-247,554 (80.5%). Lean N: "passed the Alabama House of Representatives unanimously ... the Alabama Senate by a vote of 30–0" ([Wikipedia](https://en.wikipedia.org/wiki/2022_Alabama_Amendment_1)). A neutral measure that passed in a Trump state is cross-cutting.
- **Also:**
  - CO Am. I (2024): removes the right to bail for first-degree murder. Lean N: bipartisan sponsors (Reps. Duran (D) and Lynch (R), Sens. Fields (D) and Gardner (R)); House 59-5 with Democrats 41-4 and Republicans 18-1; Senate 35-0 ([Wikipedia](https://en.wikipedia.org/wiki/2024_Colorado_Amendment_I)). Passed in a Harris state.
  - NM Am. 1 (2016): a bundle that allows denial of bail for dangerous felony defendants. Passed. Lean not coded.
- **Dropped:**
  - OH Issue 1 (2022): public safety in setting the bail *amount*.
  - WI April 2023 questions: conditions of release and cash-bail factors.
  - CA Prop. 25 (2020): replace cash bail with risk assessment.
  - These are different instruments (setting the amount or conditions, not denial). Including them would not change the class (WI = R and passed in a Biden-2020 state, which is cross-cutting, but its lean was not coded from sources).
- **Consensus flag: likely.** AL passed with 80.5%; denial-of-bail amendments for the worst offenses tend to pass with large margins.

**TN-ConstitutionalAmendment2: ban any state property tax.**
- **Narrow mechanism.** A constitutional prohibition on a state-level tax on real, personal or mixed property. Target: state property taxation.
- **Sweep terms.** "property tax", "ad valorem", "abolish", "prohibit ... tax", "wealth tax".
- **Precedent: ND Initiated Measure 4 (2024).** "Prohibit the state and local governments from levying taxes on the assessed value of any real or personal property", except for bonded debt. Failed 36.54% ([2024 page](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures); [Property tax abolition movement](https://en.wikipedia.org/wiki/Property_tax_abolition_movement)). It is a bundle whose main force is on local taxes, but it contains the same mechanism (a ban on state property taxes).
  - Lean N. It was led by Rick Becker, "a former Republican state representative". Opponents included Republican legislators Mike Nathe and Don Vigesaa (House Appropriations chair) and the 100-organization Keep It Local coalition ([KFYR](https://www.kfyrtv.com/2024/10/29/supporters-opponents-debate-measure-4-its-impact-property-taxes-government-programs)).
  - A search summary says both governor nominees, Armstrong (R) and Piepkorn (D-NPL), opposed it. That North Dakota Monitor page returned 403, so this is **unconfirmed**.
  - Neither party owned it, so N. A neutral measure that failed in a Trump state is cross-cutting.
- **Dropped:**
  - TX Prop. 3 (2023), a ban on a wealth or net-worth tax: a different tax base.
  - TX Prop. 4 (2019), a ban on a state personal income tax: a different tax.
  - MO Am. 4 (2016), AZ Prop. 126 (2018), OR M103 and WA I-1634 (2018): bans on sales or service taxes, a different tax.
  - All use the same device (a constitutional ban on a tax) on a different target. Under the same-target principle they fail.
- **Judgment call.** If ND M4 is treated as a measure on local property taxes (its practical effect), there is **no precedent**. If the tax-ban device is read broadly, TX 2019 Prop. 4 and TX 2023 Prop. 3 enter as well; their leans were not coded, and with ND M4 still counted the class stays cross-cutting.
- **Consensus flag: possible.** It is symbolic (Tennessee has no state property tax) and legislature-referred, the kind that can pass by wide margins. But the only precedent failed, so it is not flagged firmly.

**TN-ConstitutionalAmendment3: rewrite of the crime-victims' rights section.**
- **Narrow mechanism.** A Marsy's-Law-style enumerated list of constitutional rights for crime victims (notice, presence, being heard at parole, protection, restitution, speedy disposition). Target: victims' rights in the state constitution. Several precedents (OH 2017, NC 2018) likewise replaced an existing victims'-rights section.
- **Sweep terms.** "victim", "Marsy". Precedents found: MT CI-116, ND M3 and SD Am. S (2016); OH Issue 1 (2017); FL Am. 6 (bundle), GA Am. 4, KY, NV Q1, NC, OK SQ 794 and SD Am. Y (2018); PA (2019); KY Am. 1 and WI (2020). Every one was approved. (Some were later voided in court, e.g. MT, KY 2018 and PA; that does not change the votes.)
- **Deciding precedent: NV Question 1 (2018).** It passed 61.19% in a Clinton-2016 state ([2018 page](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)). Lean N: SJR 17 was sponsored by Sen. Michael Roberson (R) and received "unanimous support" in the 2017 Senate, which had a Democratic majority ([Las Vegas Review-Journal](https://preview.reviewjournal.com/news/2017-legislature/marsys-law-bill-clears-nevada-senate-could-go-to-voters-in-2018/amp)). The Assembly vote was not found.
  - A neutral precedent makes the measure cross-cutting, whatever the state. (Here it passed in a Clinton state. A neutral measure is never "aligned" under the rule, because alignment requires every precedent to have a partisan lean.)
  - The others were not coded. The typical pattern is bipartisan referral backed by the national Marsy's Law campaign.
- **Consensus flag: yes.** Marsy's Law amendments passed everywhere 2016-2020, often with 60-85%.

### Iowa

**IA-ConstitutionalAmendment1: two-thirds legislative vote to raise income taxes.**
- **Narrow mechanism.** A legislative supermajority requirement for tax increases. Target: state tax increases (here income taxes; a broader all-tax precedent counts as a bundle that contains it).
- **Sweep terms.** "two-thirds", "supermajority", "three-fifths", "tax increase", "income tax".
- **FL Amendment 5 (2018).** It requires a two-thirds vote of each chamber to impose or raise state taxes or fees. Passed 65.73% (60% needed) in a Trump-2016 state ([2018 page](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)).
  - Lean R. HJR 7001 was sponsored by Rep. Tom Leek (R) and was "a priority" of Gov. Rick Scott (R) and Speaker Corcoran (R). It passed the House 80-29, and Democratic critics (e.g., Rep. Sean Shaw, D) objected ([News4Jax](https://www.news4jax.com/news/2018/01/25/house-backs-making-it-harder-to-raise-taxes/)).
  - Caveat: Scott called the House vote "bipartisan", and 80 yes votes exceeds the GOP caucus, so some Democrats voted yes. I still code R, because Republican leaders owned it and organized Democratic opposition is documented.
  - An R measure that passed in a Trump state follows partisanship.
- **OR Measure 104 (2018).** It extends Oregon's three-fifths requirement to revenue raised through changes to exemptions, credits and deductions, and to fees. Failed 34.81% in a Clinton-2016 state.
  - Lean R. "Anger from Republicans and the business community helped fuel the initiative drive"; Gov. Kate Brown (D) called it "a power grab by interests upset with Democrats who run the state"; Democratic Reps. Smith Warner and Hass opposed it ([KLCC/OPB](https://www.klcc.org/2018-10-11/measure-104-becomes-debate-over-what-is-a-tax-in-oregon)).
  - An R measure that failed in a Democratic state follows partisanship.
- **Proposed: partisan-aligned.** Both precedents are R and both followed their state's winner.
- **Dropped:**
  - Voter-threshold measures: AZ Prop. 132 (2022, 60% for tax initiatives), SD Am. C (June 2022, 60% for tax or $10M measures), AR Issue 2 (2022, 60% for all measures). They put a supermajority on *voters*, not legislators, so they are a different mechanism.
  - CA Prop. 70 (2018): a two-thirds vote to spend cap-and-trade revenue, not to raise taxes.
  - NC 2018 income-tax cap: a rate ceiling, not a vote rule.
- **Judgment calls:**
  - (a) If voter-threshold tax measures count, AZ Prop. 132 (R by my memory, not opened; passed in a Biden-2020 state) and SD Am. C (failed in a Trump state) go against party, and the class becomes **cross-cutting**.
  - (b) If FL Am. 5 is coded N because of the bipartisan House vote, the class is also cross-cutting.
- **Consensus flag: no.**

### Wyoming

**WY-ProposedInitiativePropositionNumberOne: 50% homestead exemption on a primary residence.**
- **Narrow mechanism.** A property-tax homestead exemption for owner-occupied primary residences (a share or amount of assessed value exempted). Target: homeowners generally, not a subgroup. Seniors, veterans, first responders and spouses are excluded under the same-target principle.
- **Sweep terms.** "homestead", "primary residence", "owner-occupied", "property tax", "assessed value".
- **Deciding precedent: TX Proposition 4 (Nov 2023).** It raises the school-tax homestead exemption from $40,000 to $100,000. Passed 83.44% in a Trump-2020 state ([2023 page](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures); [Wikipedia, 2023 Texas amendments](https://en.wikipedia.org/wiki/2023_Texas_constitutional_amendment_election)).
  - Lean N: the House passed it 132-5, with five Democrats voting no, and the Senate 31-0 ([Ballotpedia News](https://news.ballotpedia.org/2023/07/14/texas-voters-will-decide-on-a-second-homestead-tax-exemption-increase-in-two-years-in-november)).
  - It is a bundle (it also limits non-homestead appraisal increases), but its main part is the homestead exemption.
  - A neutral measure that passed in a Trump state is cross-cutting.
- **Others (not coded):**
  - TX Prop. 2 (May 2022): exemption raised from $25,000 to $40,000; passed.
  - FL Am. 1 (2018): an extra $25,000 band exempted; 58.06%, failing the 60% threshold.
  - PA (2017): the legislature may let local taxing bodies exempt up to 100% of homestead value; passed 53.99%. This is the closest in form to a percentage-of-value exemption.
  - FL Am. 5 (2024): inflation adjustment of the exemption; passed 66.02%.
  - GA Am. 1 (2024): a local-option "floating" homestead exemption; passed 62.92%.
  - If FL 2018 were coded R (my expectation), it is an R measure that failed in a Trump state, which is cross-cutting again.
- **Dropped:**
  - In-state WY Amendment A (2024, `WY m05`, 59.31%): a separate residential property class and owner-occupied subclass. That is assessment classification, not an exemption.
  - ND M4 (2024): abolition, not an exemption.
  - CA Prop. 5 (2018) and Prop. 19 (2020): assessment portability.
  - GA 2018 Referendum A: a base-year assessment freeze in some municipalities. The device is close but works as a freeze, which is a judgment call; it would not change the class.
- **Consensus flag: possible.** Legislature-referred homestead increases pass with about 83-85% in TX. This is a citizen initiative with a stated ~$93M/yr state revenue cost and local-government opposition, so I would not put it in the firm consensus set.

## 3. Judgment calls most likely to change a class

1. **MD-Q3: main part.** Congressional-districting criteria and court jurisdiction (→ cross-cutting via OH May 2018, N) vs. "enabling a mid-decade redraw", treated like CO-A86/MO-PA (→ no precedent).
2. **MD-Q2: how narrow "temporary substitute appointments" is.** Strict (→ no precedent) vs. "membership/appointment of the judicial-discipline commission" (→ cross-cutting via LA Dec 2024 Am. 1, N). It is not aligned under either reading.
3. **TN-A2: does ND Measure 4 count?** It bans state *and* local property taxes; the main bite is local. Counted (→ cross-cutting) vs. dropped (→ no precedent).
4. **IA-A1: legislative vs. voter supermajorities, and the FL Am. 5 lean.** Counting AZ Prop. 132 / SD Am. C, or coding FL Am. 5 N because of its partly bipartisan House vote, flips aligned → cross-cutting.
5. **MD-Q1.** A broad "public-sector bargaining" reading would admit IL 2022 Am. 1 (→ aligned); adding right-to-work measures would admit MO Prop. A (→ cross-cutting). I recommend no precedent.
6. **Consensus set.** I propose MD-Q2 and TN-A3 as firm consensus flags; TN-A1 likely; TN-A2 and WY-P1 possible.

## 4. Unconfirmed items

- OH 2018 Issue 1 grant of original jurisdiction to the Ohio Supreme Court (my knowledge); the Dayton Daily News 83-10 count (snippet only; Patch, which was opened, says 82-10).
- CO Amendment Y 2018 legislative vote (not opened).
- GA 2016 Amendment 3 party split (no vote count found; several pages returned 403/429).
- LA Dec 2024 Amendment 1 exact roll call (only the "majority of both parties" statement for all four amendments was opened).
- ND M4: both governor nominees opposed it (search snippet; page returned 403).
- The leans of IL 2022 Am. 1, MO Prop. A 2018, AZ Prop. 132 and FL Am. 1 2018 (from my knowledge; none decides a primary class).
- None of these changes a primary class except as listed in section 3.
