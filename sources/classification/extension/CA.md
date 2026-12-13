# California (14 measures): cross-cutting classification under the narrow rule

Draft prepared by Claude (AI) for the author's review, Oct 18, 2026

**Every class, lean code and precedent match below is a proposal for the author to accept, change or reject.** The binding rules are `docs/preregistration.md` ("Cross-cutting rule"); the format follows `docs/prereg_classification_narrow.md`.

## How the rules were applied

- **Narrow test.** A precedent must use the same policy instrument on the same target, in either direction (a repeal or a prohibition of the same thing counts). Statewide measures in any state, Jan 2016 to Dec 2024. A bundled 2026 measure is classified by its main part. A bundled precedent counts if it contains the same mechanism (flagged where it matters).
- **Lean** (L / R / N) is coded from content and which party's leaders backed it (sponsors, roll calls, governor or state party), never from margin or result. If neither party clearly owned it, N. Where I could not open a source for a lean, it is marked *uncoded* or *unconfirmed*. One neutral precedent is enough for cross-cutting, so leans that cannot change a class were not chased.
- **State won** = winner of the most recent presidential election on or before the precedent's date, including same-day.
  - Taken from the lists in `docs/prereg_classification_proposal.md` (lines 62-68).
  - Extended for states not listed there, from the results tables of [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election) and [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) (opened). 2016 Trump: AR, MT, NE, SC, SD. 2016 Clinton: RI, MA. 2020 Trump: AR, MT, NE, SC, SD. 2020 Biden: RI, MA, MI.
  - The RI 2024 winner (Harris) was **not** checked on an opened page. It does not decide any class.
- **Sweep.** I downloaded the raw text of the Wikipedia lists [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures) through [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) (`https://en.wikipedia.org/wiki/YYYY_United_States_ballot_measures`), parsed every table row (961 rows), and searched each mechanism by keyword. Search terms included: rainy / stabilization / reserve; recall / vacancy / successor; public financing / campaign; research / stem cell / cancer / biomedical; housing / homebuyer / mortgage / loan / veteran; wealth / net worth / personal property / retroactive / income tax; spending limit / TABOR / appropriations limit; two-thirds / supermajority / vote threshold / special tax; identification / photo ID; clinic / patient care / loss ratio; environmental review / permitting / lawsuit. "None found" means none in those rows.
  - The 2022 page shows only Passed/Failed, with no vote shares.
- **In-state candidates.** `data/curated_ext/CA/past_measure_titles.csv` was read; only 2016-2024 rows were used. m65 (Prop 50, 2025) is outside the window.
- **Ballotpedia.** One WebFetch of a Ballotpedia page (Prop 55, 2016) returned empty content, so Ballotpedia was not used further. Ballotpedia **News** (news.ballotpedia.org) loaded and is cited once, as the original narrow file also did.
- **Not used:** polls, campaign money, endorsements of the 2026 measures, forecasts, and anything under `pipeline/outputs/`.

## 1. Summary table

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| CA-P1 | State GO bonds for affordable-housing programs | CA Prop 1 (2018, CA, passed, Clinton); **CA Prop 2 (2018, CA, passed, Clinton)**; CA Prop 1 bundle (Mar 2024, CA, passed, Biden-2020); RI Q7 (2016, passed, Clinton); RI Q3 (Mar 2021, passed, Biden); RI Q3 (2024, passed, Harris, unverified) | L (weak); **N**; L; RI uncoded | **cross-cutting** (via CA Prop 2 2018) | no | medium |
| CA-P2 | Raise the required size or cap of the state rainy-day reserve | **SC Amendment 1 (2022, SC, passed, Trump-2020)**; SC Amendment 2, Capital Reserve Fund (same bill) | N; N | **cross-cutting** | possible (unanimous referral), see note | medium-high |
| CA-P3 | Higher income-tax rate on high incomes, earmarked for schools (here made permanent) | CA Prop 55 (2016, CA, passed, Clinton); **CO Amendment 73 (2018, CO, failed, Clinton)**; AZ Prop 208 (2020, AZ, passed, Biden); MA Q1 (2022, MA, passed, Biden) | L (unconfirmed); **L**; uncoded; uncoded | **cross-cutting** (via CO Am. 73) | no | medium |
| CA-P4 | Prohibit or allow public funding of candidate campaigns | **FL Amendment 6, repeal of public financing (2024, FL, failed under 60% rule, Trump)**; SD IM 22 (2016, SD, passed, Trump); WA I-1464 (2016, WA, failed, Clinton) | **R**; uncoded; uncoded | **cross-cutting** | no | high |
| CA-P5 | Recall procedure: replace the same-ballot successor election with a later special election or appointment | none | — | **no precedent** | — | high |
| CA-P37 | Bond-funded shared-equity home-purchase loans for middle-income buyers | none (CA Prop 1 2018 veterans' home loans dropped on target) | — | **no precedent** | — | medium |
| CA-P38 | State bonds for medical research | **TX Prop 6, CPRIT bonds (2019, TX, passed, Trump-2016)**; MT I-181, biomedical research bonds (2016, MT, failed, Trump); CA Prop 14, stem-cell bonds (2020, CA, passed, Biden) | **N**; uncoded; L (moderate) | **cross-cutting** (via TX Prop 6) | no | medium-high |
| CA-P39 | Voter ID: ID number on mail ballots plus ID for in-person voting | MO Am. 6 (2016, passed, Trump); AR Issue 2 (2018, passed, Trump); NC voter-ID amendment (2018, passed, Trump); NE Init. 432 (2022, passed, Trump-2020); AZ Prop 309 (2022, failed, Biden-2020); MI Proposal 2 bundle, photo ID *or* affidavit (2022, passed, Biden-2020); NV Q7 (2024, passed, Trump) | R; R; R; R (moderate); R; L (moderate); R | **partisan-aligned** | no | medium-high |
| CA-P40 | Tax on individual wealth / net worth (one-time, billionaires) | **TX Prop 3, prohibit wealth or net-worth tax (2023, TX, passed, Trump-2020)** | **R** | **partisan-aligned** | no | medium |
| CA-P41 | Rules on exempting tax revenue from the state constitutional spending limit | CA Prop 69 (Jun 2018, CA, passed, Clinton); **TX Prop 4 bundle (2023, TX, passed, Trump-2020)**; **CO Prop CC (2019, CO, failed, Clinton-2016)**; CO Prop 117 (2020, passed, Biden), CO Prop HH (2023, failed, Biden-2020) | L; **N**; **L**; uncoded; uncoded | **cross-cutting** (via TX Prop 4 or CO CC); **aligned** if only CA Prop 69 counts | no | low-medium |
| CA-P42 | Constitutional ban on new state taxes on ownership of personal property (wealth-tax ban) | **TX Prop 3 (2023, TX, passed, Trump-2020)**; *alternative:* ND Measure 4 (2024, ND, failed, Trump) | **R**; N | **partisan-aligned**; cross-cutting if ND M4 counts | no | low-medium |
| CA-P43 | Voter-approval threshold for (voter-proposed local) special taxes | CA Prop 5, 55% for local bonds (2024, CA, failed, Harris); AZ Prop 132, 60% for tax ballot measures (2022, AZ, passed, Biden-2020); SD Am. C (Jun 2022, SD, failed, Trump-2020) | L; R (moderate); uncoded | **cross-cutting** (all candidates give it); no precedent under the strictest target reading | no | low-medium |
| CA-P44 | Mandated minimum share of revenue that a health-care provider must spend on patient care or program services | **CA Prop 34 (2024, CA, passed, Harris)** | **N** | **cross-cutting**; no precedent if the target is read strictly | no | low-medium |
| CA-P45 | Statutory deadlines for environmental review and litigation (CEQA) | none | — | **no precedent** | — | high |

**Counts (primary proposal).**
- Cross-cutting 8: P1, P2, P3, P4, P38, P41, P43, P44.
- Partisan-aligned 3: P39, P40, P42.
- No precedent 3: P5, P37, P45.

## 2. Per-measure notes

**CA-P1: housing affordability bonds ($11.25B).**
- **Mechanism:** state general-obligation bonds funding affordable-housing programs. The 2026 measure covers multifamily rental, veterans' mortgages, supportive housing, preservation and down payments.
- **Surviving precedents:**
  - CA Prop 1 (2018), $4B GO bonds for housing programs and veterans' loans: passed 56.22% (m23).
  - CA Prop 2 (2018), $2B bonds for No Place Like Home supportive housing: passed 63.43% (m27). These are revenue bonds backed by MHSA funds; I count them as the same instrument (state housing bonds), and supportive housing is a named part of P1.
  - CA Prop 1 (Mar 2024), $6.38B for behavioral-health facilities and housing for homeless people and veterans: passed 50.18% (m54). A bundle that contains housing bonds.
  - RI Q7 (2016, $50M affordable-housing bonds), RI Q3 (Mar 2021, $65M housing bonds) and RI Q3 (2024, $120M housing bonds), all passed (Wikipedia year lists).
- **Leans:**
  - CA Prop 2 (2018) = **N.** Supporters included "the California Democratic Party and the California Republican Party"; the major opponent was the Libertarian Party ([Wikipedia](https://en.wikipedia.org/wiki/2018_California_Proposition_2)).
  - CA Prop 1 (2018) = L (weak). Supporters included the California Democratic Party; "there were no major opposition efforts" ([Wikipedia](https://en.wikipedia.org/wiki/2018_California_Proposition_1)). No CA GOP position is given, so N is also defensible.
  - CA Prop 1 (2024) = L. Proposed by Gov. Newsom (D) and supported by the CA Democratic Party. Opposed by Senate Minority Leader Brian Jones (R), Asm. Diane Dixon (R) and the California College Republicans ([Wikipedia](https://en.wikipedia.org/wiki/2024_California_Proposition_1)).
  - RI bonds: uncoded (no single-measure pages exist).
- **Dropped:**
  - OR Measure 102 (2018): lets *local* governments bond for privately owned housing. Different instrument.
  - CO Prop 123 (2022): dedicates income-tax revenue, not bonds.
  - CA Prop 5 (2024): a local vote threshold.
  - CA Props 5 (2018) and 19 (2020): property-tax transfers.
- **Judgment call:** if Prop 2 (2018) is dropped (revenue bonds, a mental-illness target), the class depends on the RI leans. If those are coded L, every precedent is L and passed in a Dem state, so the measure becomes **partisan-aligned**.

**CA-P2: increase the Rainy Day Fund cap.**
- **Mechanism:** raise the required size or cap of the state budget-stabilization reserve.
- **Surviving precedent:** SC Amendment 1 (2022), which raised the General Reserve Fund from 5% to 7% of general-fund revenue: passed (Wikipedia 2022 list). Its companion Amendment 2 (Capital Reserve Fund 2% to 3%) came from the same joint resolution.
- **Lean:** **N.** S.1106 (Peeler et al.) passed the Senate 43-0, the House 111-0, and the conference report 111-0 and 40-1 ([SC Legislature](https://www.scstatehouse.gov/billsearch.php?billnumbers=1106&session=124&summary=B)). A neutral precedent passing in a Trump state makes the measure cross-cutting.
- **Dropped:**
  - LA 2020 Am. 3 and LA 2023 Am. 4: rules for *drawing on* a stabilization fund.
  - LA 2016 Am. 5: a new fund for transportation.
  - ND 2016 Measure 2: allocates stabilization-fund excess to education.
  - TX 2023 Prop 5: rainy-day earnings to a university fund.
- **Consensus flag:** *possible.* The precedent had a unanimous referral and passed 61.89% (vote share from search results only). That is not 75-90%, so I do not flag it firmly. The author may want it in the consensus robustness set.

**CA-P3: make the 2012 high-income tax rates permanent.**
- **Mechanism:** a higher income-tax rate on high earners, with revenue earmarked for education (and health). Making an existing tax permanent is treated as the same mechanism, by analogy with "a repeal is the same topic".
- **Surviving precedents:**
  - CA Prop 55 (2016), extending the Prop 30 rates through 2030: passed 63.27% (m06).
  - CO Amendment 73 (2018), higher rates over $150k for a Quality Public Education Fund: failed 46.43%.
  - AZ Prop 208 (2020), a 3.5% surcharge over $250k for teachers: passed 51.75%.
  - MA Q1 (2022), a 4% surtax over $1M for education and transportation: passed.
- **Leans:**
  - CO Am. 73 = **L.** This carries over the coding in `prereg_classification_narrow.md` (CO-A87). New evidence: Democratic nominee Polis "said he has no position" and Republican nominee Stapleton was "adamantly opposed" ([Chalkbeat](https://www.chalkbeat.org/posts/co/2018/09/24/tax-breaks-for-the-rich-and-a-bargain-with-the-devil-colorado-candidates-for-governor-spar-over-education/)). Because the Democratic leader was neutral, N is arguable. Either L (failed in a Clinton state) or N makes the measure cross-cutting.
  - CA Prop 55 = L, **unconfirmed.** It was sponsored by teachers' unions, SEIU and hospitals and opposed by the CA Chamber; Gov. Brown was neutral ([Wikipedia](https://en.wikipedia.org/wiki/2016_California_Proposition_55)). No party position was found on an opened page.
  - AZ 208 and MA Q1: uncoded. If L, they passed in Biden states, which is consistent with partisanship.
- **Dropped:**
  - CA Prop 30 (2022), income tax over $2M for ZEV and wildfire programs: a different earmark.
  - IL graduated-tax amendment (2020): rate structure with no earmark.
  - IL 2024 income-tax advisory: advisory, and earmarked for property-tax relief.
  - ME Q1 (2018): payroll and non-wage tax for home care.
  - WA AV 37 and I-2109: capital gains.
- **Judgment call:** if only *extensions* of an existing high-earner tax count, Prop 55 is the only precedent. The class would then be **aligned** if Prop 55 is L, or cross-cutting if N.

**CA-P4: repeal the ban on public campaign funding.**
- **Mechanism:** whether government may fund candidate campaigns, in either direction.
- **Surviving precedents:**
  - FL Amendment 6 (2024), repeal of the constitutional provision for public financing of statewide campaigns: 50.39% Yes, which **failed** under Florida's 60% rule.
  - SD IM 22 (2016), which included a publicly funded campaign-finance program: passed 51.63%.
  - WA I-1464 (2016), "democracy credits": failed 46.29%.
- **Lean:** FL Am. 6 = **R.** "Sen. Travis Hutson, (R) St. Augustine" sponsored the bill that became it; opposed by Common Cause Florida ([WCJB](https://www.wcjb.com/2024/10/29/amendment-6-would-repeal-public-campaign-finance)). A search snippet (Florida Phoenix, page returned 403) says the referral was party-line; that is **unconfirmed**. An R measure failing in a Trump state is cross-cutting.
- SD IM 22 and WA I-1464 were not coded. Any L or N lean for SD (passed in a Trump state), or an L lean for WA (failed in a Clinton state), would also be cross-cutting, so the class is robust.
- **Dropped:**
  - AZ Prop 306 (2018): limits how Clean Elections money may be spent; does not authorize or ban public funding.
  - Contribution-limit measures (MO 2016 Am. 2, OR M107 2020, ME 2024 Q1) and AZ Prop 211 (disclosure).
- **Judgment call:** FL Am. 6 won a majority but failed the 60% threshold. Under the rule its result is "failed".

**CA-P5: recall vacancies.**
- **Mechanism:** after a successful recall, fill the office by a later special election or appointment instead of a same-ballot successor vote.
- **Sweep:** "recall", "vacancy" and "successor" found only:
  - legislative and judicial vacancy rules (AL 2018 Am. 4, NC 2018, AL 2020 Am. 3);
  - MD 2016 Q1 (party affiliation for AG and comptroller appointments);
  - IA 2024 Am. 2 (lieutenant-governor succession);
  - KS 2022 Am. 2 (sheriff election and recall, which the 2022 page mislabels as Kentucky).
- None changes how a recalled officer is replaced. **No precedent.**

**CA-P37: shared-equity loans for middle-income buyers of new homes.**
- **Mechanism:** state bonds financing home-purchase loans to buyers, repaid from mortgage payments.
- **Closest candidate:** CA Prop 1 (2018) contains $1B for CalVet home loans (bond-funded mortgages) inside a housing bundle.
  - Dropped on target: veterans, not middle-income buyers of new homes.
  - If counted, its lean is L (weak) or N, and it passed in a Clinton state. That gives aligned if L, cross-cutting if N.
- **Other dropped candidates:**
  - CO Prop 123 (2022): down-payment aid funded by tax dedication, not bonds.
  - TX Prop 2 (2017): home-equity lending rules.
  - AK 2016 BM 2: student-loan debt.
- **No precedent.**

**CA-P38: immunology research bonds ($8.4B).**
- **Mechanism:** state bonds to fund medical research.
- **Surviving precedents:**
  - TX Prop 6 (2019), raising the CPRIT bond cap from $3B to $6B: passed 64.02%.
  - MT I-181 (2016), $20M a year in bonds for a biomedical research authority: failed 42.67%.
  - CA Prop 14 (2020), $5.5B stem-cell bonds: passed 51.09% (m35).
- **Leans:**
  - TX Prop 6 = **N.** HJR 12 authors were Zerwas, Sarah Davis, Senfronia Thompson, Morrison and Coleman ([Texas Legislature Online](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=86R&Bill=HJR12)). The page gives no party labels: that Thompson and Coleman are Democrats and the others Republicans is my knowledge. A search snippet gave a 130-15 House vote; that page was not opened.
  - CA Prop 14 = L (moderate). Endorsed by Gov. Newsom; the CA Republican Party opposed, as did groups "across the political spectrum" including the Green Party and the Nurses Association ([Wikipedia](https://en.wikipedia.org/wiki/2020_California_Proposition_14)). N is defensible.
  - MT I-181: uncoded.
- **Dropped:**
  - MO 2018 Am. 3: marijuana tax for a research institute; main part marijuana, not bonds.
  - ME 2024 Q2: technology R&D bonds, not medical.
  - RI 2022 Q1 and RI 2024 Q2: university buildings.
- **Judgment call:** the target is read as "medical research". If it must be immunology specifically, nothing survives (no precedent).

**CA-P39: government ID for in-person and mail voting.**
- **Mechanism:** an ID requirement to cast a ballot. The bundle has two parts, the mail-ballot ID number and in-person ID; both are voter-ID mechanisms, so precedents for either count.
- **Leans:**
  - MO Am. 6 (2016) = R. "Widely praised by Republicans", and it passed "despite Democratic opposition" ([Missouri Times](https://themissouritimes.com/photo-voter-id-on-nov-8-ballot/)).
  - AR Issue 2 (2018) = R. Primary sponsor Rep. Lundstrum (R); the state GOP platform supports voter ID and the Democratic platform "opposes intrusive Arkansas voter identification laws" ([Arkansas Democrat-Gazette](https://www.arkansasonline.com/news/2018/oct/28/factions-call-issue-2-stifling-preventi-1/)).
  - NC 2018 = R. HB 1092 passed the House on third reading 74-43, with Republicans 74-0 and Democrats 0-43 ([NC Legislature roll call](https://www.ncleg.gov/Legislation/Votes/RollCallVoteTranscript/2017/H/1260)).
  - NE Init. 432 (2022) = R (moderate). Supported by R nominee Pillen and opposed by D nominee Blood ([WOWT](https://www.wowt.com/2022/10/26/election-2022-explainer-nebraskas-voter-id-initiative)). Sen. Slama's party is not on that page.
  - AZ Prop 309 (2022) and NV Q7 (2024) = R: carried over from `prereg_classification_narrow.md` (CO-A84).
  - MI Proposal 2 (2022) = L (moderate). A bundle that writes "photo ID or signed statement" into the constitution, which is the same mechanism in the liberal direction ([Wikipedia](https://en.wikipedia.org/wiki/2022_Michigan_Proposal_2)). Opposed by a committee "backed by a GOP-aligned dark-money group" that received Michigan Republican Party donations; the Republican canvassers voted to disqualify it ([Bolts](https://boltsmag.org/michigan-proposal-2-on-voting-rights/)). No Democratic Party position was found.
- Every precedent is partisan and follows its state's winner: R passed in Trump states, R failed in a Biden state (AZ), L passed in a Biden state (MI). **Partisan-aligned.**
- **Judgment call:** if MI Proposal 2 is coded N (no Democratic endorsement on an opened page), the measure becomes **cross-cutting**. Dropping MI as a bundle whose main part is early voting keeps it aligned.
- Not consensus. AR got 79.47% and NV 73.23%, but the leans are clearly partisan.

**CA-P40: one-time 5% tax on billionaires' assets.**
- **Mechanism:** a tax on individual wealth or net worth.
- **Surviving precedent:** TX Prop 3 (2023), "prohibit the Legislature from enacting a wealth or net worth tax": passed 67.89%. The same mechanism in the opposite direction.
- **Lean:** **R.** Authored by Rep. Cole Hefner (R-5). The House passed it 101-45 with "all Republicans in the state House and 16 Democrats" voting yes; the Senate passed it 22-9, where "three Democrats joined the Republican Senate majority" ([Ballotpedia News](https://news.ballotpedia.org/2023/05/22/constitutional-amendment-to-prohibit-wealth-or-net-worth-taxes-in-texas-headed-to-november-ballot/)). Most Democrats voted no. An R measure passing in a Trump state is aligned.
- **Dropped:**
  - High-income income-tax measures (CA 55, MA Q1, AZ 208, CO 73, CA 30 2022): income, not wealth.
  - WA I-2109 (2024): a capital-gains excise.
- **Judgment call:** does a *ban* on a wealth tax count as the same topic as a wealth tax? Under "either direction counts" I say yes. If not, **no precedent.**

**CA-P41: nullify new taxes exempt from the state spending limit; audits of special taxes.**
- **Mechanism:** exempting tax revenue from the voter-approved state spending (Gann) limit. P41 forbids it.
- **Surviving precedents:**
  - CA Prop 69 (Jun 2018): among other things, exempted SB 1 transportation tax revenue from the appropriations limit; passed 81.01% (m19). The exact mirror of P41.
  - TX Prop 4 (2023), a bundle: homestead exemption plus "exclude certain tax-relief appropriations from the spending growth limit"; passed 83.44%.
  - CO Prop CC (2019): lets the state keep revenue above the TABOR cap; failed 46.34%.
  - CO Prop 117 (2020): voter approval for large fee-funded enterprises exempt from TABOR; passed 52.55%. CO Prop HH (2023): failed 40.69%.
- **Leans:**
  - CA Prop 69 = L. Co-author Sen. Josh Newman (D); "California Republicans propelled the 'No on Prop 69' movement", including Sen. Moorlach (R) and Asm. Bigelow (R) ([Wikipedia](https://en.wikipedia.org/wiki/2018_California_Proposition_69)).
  - TX Prop 4 (HJR 2, 2nd called session) = N. Authors were Metcalf, Meyer, Burrows, Raymond and Thierry ([Texas Legislature Online](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=882&Bill=HJR2)). No party labels on the page: that Raymond and Thierry are Democrats is my knowledge. A search snippet reported SJR 3 passing the Senate 31-0; not opened.
  - CO CC = L: carried over from `prereg_classification_narrow.md` (CO-PNN).
- **Class:** CA Prop 69 alone (L, passed in a Clinton state) would make the measure aligned. TX Prop 4 (N, passed in a Trump state) and CO CC (L, failed in a Clinton state) each make it **cross-cutting**.
- **Judgment call (the most important in this file):** is "the state spending limit" the same target in Texas and Colorado as California's Gann limit, and does a TX bundle count? If only Gann-limit measures count, the class is **aligned**.

**CA-P42: no new state taxes on personal property; no retroactive taxes.**
- **Main part:** a constitutional ban on new state taxes on ownership of personal property, which in practice is aimed at a wealth tax. The retroactivity part has no precedent.
- **Surviving precedent:** TX Prop 3 (2023), a ban on wealth or net-worth taxes = **R**, passed in a Trump state (evidence as for P40). **Aligned.**
- **Alternative:** ND Measure 4 (2024), which would have barred property taxes on "real or personal property" except for bonded debt; failed 36.54%.
  - Lean N: sponsored by former Rep. Rick Becker (party from my knowledge, R), opposed by Gov. Burgum (R) and "both gubernatorial candidates" ([Grand Forks Herald](https://www.grandforksherald.com/news/north-dakota/north-dakota-voters-opt-to-keep-property-taxes)).
  - I drop it on target: its main part abolishes *local real-property* taxes. If counted, N failing in a Trump state makes the measure **cross-cutting**.
- **Dropped:**
  - WV 2022 Am. 2, GA 2024 Ref. A, UT 2016 Am. C: exemptions within existing property taxes.
  - TX 2019 Prop 4 (income-tax ban) and WA I-1634 (2018, grocery taxes): other taxes.

**CA-P43: two-thirds vote for voter-proposed local special taxes.**
- **Mechanism:** the share of the vote a local revenue measure needs to pass.
- **Note:** the measures file says MultiState and the SoS disagree on what Prop 43 is. I used the SoS label (ACA 22).
- **Candidate precedents:**
  - CA Prop 5 (2024): 55% instead of two-thirds for local *bonds* for housing and infrastructure; failed 44.99% (m63).
  - AZ Prop 132 (2022): 60% for statewide initiatives and referenda that enact taxes; passed 50.7%, per search results; the 2022 list shows only "Passed".
  - SD Amendment C (Jun 2022): 60% for statewide measures raising taxes or appropriating $10M or more; failed.
- **Leans:**
  - CA Prop 5 = L. ACA 1 was authored by Democrats (Aguiar-Curry, Berman, Haney, Lee, Wicks) and passed 55-12 and 29-10; supported by the CA Democratic Party ([Wikipedia](https://en.wikipedia.org/wiki/2024_California_Proposition_5)). L failing in a Harris state is cross-cutting.
  - AZ 132 = R (moderate). Legislative support was 53% in the Senate and 51% in the House ([Cronkite News](https://cronkitenews.azpbs.org/2022/10/19/prop-132-called-both-rational-tax-safeguard-anti-democratic-power-play/)). That matches the GOP seat share, but the page gives no party labels; a search snippet named sponsor Rep. Tim Dunn (R), not opened. R passing in a Biden state is cross-cutting.
  - SD C: uncoded.
- **Judgment call:** every candidate differs on target. Prop 5 covers bonds, not special taxes, and not voter-proposed measures; AZ and SD are statewide. Under the strictest reading, **no precedent**. Every looser reading gives cross-cutting.

**CA-P44: community clinics must spend 90% of revenue on program services.**
- **Mechanism:** a mandated minimum share of a health-care provider's revenue that must go to patient care or program services.
- **Surviving precedent:** CA Prop 34 (2024): certain providers must spend 98% of 340B drug revenue on direct patient care; passed 50.89% (m59).
- **Lean:** **N.** Sponsored by the California Apartment Association and opposed by AIDS Healthcare Foundation; no party positions were found ([NBC San Diego](https://www.nbcsandiego.com/elections/prop-34-california-2024-ballot/3612738/); [Wikipedia](https://en.wikipedia.org/wiki/2024_California_Proposition_34)). N passing in a Harris state is cross-cutting.
- **Dropped:**
  - MA 2022 Q2: medical-loss ratio for dental *insurers*.
  - CA Prop 8 (2018): dialysis-clinic refunds above 115% of patient-care costs. A similar device aimed at for-profit dialysis clinics; dropped on target, lean uncoded.
  - CA Props 23 and 29: dialysis staffing.
- **Judgment call:** Prop 34 targets one kind of provider (a 340B entity with a housing-violation record) and one revenue stream. If "same target" requires nonprofit FQHCs, **no precedent.**

**CA-P45: CEQA review and litigation deadlines.**
- **Sweep:** "environmental review", "permitting", "CEQA" and "lawsuit" found only AK 2018 BM 1 (salmon-habitat permits, which adds review), NJ 2017 PQ 2, and court-jurisdiction measures. **No precedent.**

## 3. Judgment calls most likely to change a class

1. **CA-P41 target.** Do the Texas appropriations limit (TX Prop 4 2023, a bundle) and Colorado's TABOR cap (CO CC) count as "the state spending limit"? Yes → cross-cutting. Gann-only (CA Prop 69, L, passed) → aligned.
2. **CA-P43 target.** Prop 5 (local *bonds*) and AZ 132 / SD C (*statewide* measures) all differ from "voter-proposed local special taxes". Count any of them → cross-cutting. Strict → no precedent.
3. **CA-P44 target.** Is CA Prop 34 (98% of 340B revenue, aimed at AHF) the same target as nonprofit FQHCs? Yes → cross-cutting (N). No → no precedent.
4. **CA-P40 / CA-P42: wealth-tax ban as precedent.** TX Prop 3 (R) gives aligned for both. If a ban is not the same topic, P40 has no precedent. If ND Measure 4 counts for P42, P42 becomes cross-cutting.
5. **CA-P39: MI Proposal 2 lean.** Coded L from Republican opposition only. If N, P39 becomes cross-cutting.
6. **CA-P1: CA Prop 2 (2018)** (revenue bonds for supportive housing; both parties supported). Dropped → the class rests on the uncoded RI bond leans and could become aligned.
7. **CA-P3: extension vs. new tax.** If only extensions count, Prop 55 alone decides: aligned if L.
8. **CA-P38: target breadth** ("medical research" vs. "immunology").
9. **Unconfirmed items:**
   - party labels of the TX HJR 12 and HJR 2 authors and of Rick Becker (my knowledge);
   - the FL Am. 6 party-line referral vote (snippet only);
   - the AZ 132 sponsor's party (snippet only);
   - CA Prop 55's party positions;
   - the RI 2024 presidential winner (not opened).

   None changes a class except as noted in items 1-8.
