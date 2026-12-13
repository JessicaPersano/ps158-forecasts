# Cross-cutting classification, Tier 2: bonds and public finance (13 measures: NM, AR, RI, HI, SD, MN)

Draft prepared by Claude (AI) for the author's review, Oct 20, 2026

Every class, lean code and precedent match below is a proposal for the author to accept, change or reject. The rules applied are the pre-registration's "Cross-cutting rule" (`docs/preregistration.md`) and the Tier 1 rulings (`docs/ext_classification/REVIEW.md` sections 6-7; `docs/preregistration_decisions.md`, "Extension classification decisions" items 1-14): narrow same-mechanism, same-target test; either direction counts; a bundled precedent counts if it contains the mechanism; a 2026 bundle is classified by its main part (the item listed first or given the most weight); **lean from party backing only** (sponsors' party, party-line roll calls, the governor's or state party's position; interest groups never count; no party ownership found = N); never from the result; a neutral precedent makes a topic cross-cutting wherever it was voted on.

**RI and HI** have fewer than 10 county units, so RI-Q1 to Q5 and HI-Q2 enter only the statewide tests (H5/H6, level error), not H1-H3 or H8. They are classified anyway, because the bias tests use the classes.

## How the test was applied

- **Sweep.** The full wikitext of Wikipedia's yearly lists for [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures), [2017](https://en.wikipedia.org/wiki/2017_United_States_ballot_measures), [2018](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures), [2019](https://en.wikipedia.org/wiki/2019_United_States_ballot_measures), [2020](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures), [2021](https://en.wikipedia.org/wiki/2021_United_States_ballot_measures), [2022](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures), [2023](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures) and [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) was downloaded once (Oct 20) and keyword-searched. The 2022 page has a different table layout; its rows were searched in a separate extract and in the raw wikitext. The 2025 page was searched for a sensitivity note only (outside the 2016-2024 window). Terms: "bond", "general obligation", "senior", "librar", "higher education", "universit", "college", "housing", "water", "sewer", "wastewater", "economic development", "industrial", "infrastructure district", "tax increment", "blight", "historic", "cultural", "arts", "green", "park", "recreation", "unclaimed", "trust fund", "permanent fund", "school fund".
- **In-state candidates.** All rows of `data/curated_t2/{NM,AR,RI,HI,SD,MN}/past_measure_titles.csv` were read; rows are cited as (ST mNN, yes%).
- **Presidential winners.** From the state tables of Wikipedia's [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election), [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) and [2024](https://en.wikipedia.org/wiki/2024_United_States_presidential_election) presidential-election pages (downloaded). Used here: NM and RI Democratic in all three; AR, AL, LA, TX, OK Trump in all three. For the March 2016 NC bond the most recent election is 2012, which was not checked; it does not matter, because that precedent is coded N.
- **Ballotpedia.** ballotpedia.org was not used. One Ballotpedia News article (news.ballotpedia.org) was opened, for AL 2022 Amendment 1.
- **Refused sites (treated as blocked, not retried):** rhodeislandcurrent.com (403), golocalprov.com (403), oklahomavoice.com (403).

## 1. Summary table

L/R/N = liberal / conservative / neutral. "not coded" = lean not needed, because another precedent already decides the class.

| measure_id | main mechanism | deciding precedent(s) (year, state, result, state winner) | lean | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| NM-BondQuestion1 | State GO bonds for senior-citizen facilities | NM 2024 Bond Q1 (NM m23, passed 70.21%, Harris); NM 2016-2022 senior bonds (m01, m06, m12, m17) | N (HB 308, 2024: House 67-0, Senate 39-0) | **cross-cutting** | possible | high |
| NM-BondQuestion2 | State GO bonds for library acquisitions | NM 2024 Bond Q2 (NM m24, passed 67.29%, Harris); NJ PQ1 (2017, library bonds, passed) | N (HB 308); NJ not coded | **cross-cutting** | possible | high |
| NM-BondQuestion3 | State GO bonds for higher-education, special and tribal school capital | NM 2024 Bond Q3 (NM m25, passed 65.70%, Harris); NC Connect NC (Mar 2016, passed 65.58%) | N; N | **cross-cutting** | possible | high |
| AR-Issue3 | Constitutional authority for public financing of economic development, incl. economic development districts that issue bonds outside debt limits | AR 2016 Issue 3 (AR m03, passed 65.34%, Trump); TX 2021 Prop 2 (passed, Trump) for the district/bond part; OK SQ 833 (2024, failed, Trump) | N; N; not coded | **cross-cutting** | no | medium |
| AR-Issue4 | State GO bonds for water, waste disposal and pollution-control projects | NC Connect NC (Mar 2016; contains $309.5M water/sewer; passed); TX 2019 Prop 2 (water/sewer bonds, passed, Trump) | N; N (bipartisan majorities; split unconfirmed) | **cross-cutting** | no | medium-high |
| RI-Q1 | State GO bonds for higher-education facilities | NM 2024 Bond Q3 (N); NC Connect NC (N); RI 2016/2018/2021/2022/2024 higher-ed bonds (RI m04, m09, m12, m19, m23) | N; N; RI not decisive | **cross-cutting** | no | high |
| RI-Q2 | State GO bonds for affordable housing and homeownership | RI 2024 Q3 (RI m24, passed 65.81%, Harris); CA Prop 2 (2018, passed, Clinton), as coded N in Tier 1 | N (weak: budget vote); N (Tier 1; re-confirmed Oct 20) | **cross-cutting** | no | medium |
| RI-Q3 | State GO bonds for industrial site development and growth-industry infrastructure | RI 2021 Q7, Industrial Facilities Infrastructure (RI m18, passed 58.91%, Biden) | N (weak: budget vote 59-6, party split unconfirmed) | **cross-cutting** (alt: aligned) | no | low |
| RI-Q4 | State GO bonds mainly for a new State History Center (+ preservation grants) | none under the strict reading. Alt: AL 2022 Am. 1 (historical sites + parks bonds, passed 77%, Trump); RI 2021 Q6 (preservation grants) | alt: N | **no precedent** (alt: cross-cutting) | no | low-medium |
| RI-Q5 | State "Green Economy" GO bonds for environmental and recreational purposes | AL 2022 Am. 1 (parks bonds, N, passed, Trump); NC Connect NC (contains $100M state parks; N); RI Green Economy bonds 2016-2024 (m06, m10, m13, m21, m25) | N; N | **cross-cutting** | no | high |
| HI-Question2 | Counties issue tax-increment bonds for designated districts, outside county debt limits | TX 2021 Prop 2 (county/city tax-increment bonds in blighted areas, passed, Trump) | N (House 127-15, Senate 27-4) | **cross-cutting** | no | medium-high |
| SD-ConstitutionalAmendmentK | Constitutional permanent trust fund for unclaimed property; earnings to the general fund | LA 2020 Am. 7, Unclaimed Property Permanent Trust Fund (passed ~64%, Trump) | N (Edwards-Schroder compromise; "bipartisan support") | **cross-cutting** | possible | high |
| MN-ConstitutionalAmendment1 | Change the permanent school fund's distribution rule to raise payouts to schools | TX 2019 Prop 7 (passed 74.1%, Trump); UT 2024 Am. B (passed 71.38%, Trump); UT 2016 Am. B | N (HJR 151: House 139-4, Senate 31-0); others not coded | **cross-cutting** | possible | high |

**Counts (primary):** cross-cutting 12; partisan-aligned 0; no precedent 1 (RI-Q4).

**Counts for the geography tests (excluding RI and HI):** cross-cutting 7 (NM-BQ1, NM-BQ2, NM-BQ3, AR-Issue3, AR-Issue4, SD-K, MN-CA1); aligned 0; no precedent 0.

**Sensitivity:**
- RI-Q4 on the broad reading (heritage/cultural capital bonds): 13 / 0 / 0.
- RI-Q3 if the RI 2020 budget vote is coded L: 11 / 1 / 1.
- RI-Q2 if CA Prop 2 (2018) is dropped and the RI 2024 budget vote is coded L: 11 / 1 / 1 (or 10 / 2 / 1 together with RI-Q3). (CA Prop 2's N was re-confirmed on Oct 20; see the RI-Q2 note.)

## 2. Per-measure notes

### New Mexico (three bond questions from the 2026 Capital Projects GO Bond Act, HB 248)

The three questions continue a series that New Mexico has put on every general-election ballot since 2016, in nearly identical wording (NM m01-m04, m06-m09, m12-m14, m17-m19, m23-m26). In-state precedents count like any other.

**Lean of the 2024 bond act (decides all three).** HB 308 (2024), the "2024 Capital Projects General Obligation Bond Act", sponsored by Rep. Derrick Lente (D), carried the senior-citizen, library and higher-education/special/tribal-school questions. It passed the House **67-0** (Feb 7, 2024) and the Senate **39-0** (Feb 14, 2024) ([nmlegis.gov bill page](https://www.nmlegis.gov/Legislation/Legislation?Chamber=H&LegType=B&LegNo=308&year=24)). A unanimous referral means no party owned it: **N**. A neutral precedent makes the topic cross-cutting wherever it was voted on.

**NM-BondQuestion1: senior-citizen facility bonds ($21.6M).**
- **Narrow mechanism.** State GO bonds, repaid by a statewide property-tax levy, for capital projects at senior-citizen facilities. Target: senior centers.
- **Sweep terms.** "senior", "aging", "elderly". No out-of-state senior-facility bond was found; the in-state series is the only match.
- **Deciding precedent: NM 2024 Bond Question 1** (NM m23, passed 70.21%, Harris-2024). Lean N (HB 308, above).
- **Others (not coded):** NM 2016 Bond A (m01, 68.53%), 2018 Bond A (m06, 70.87%), 2020 Bond A (m12, 68.10%), 2022 Bond Q1 (m17, 66.33%). All passed.
- **Dropped:** RI 2016 Q3, veterans' home bonds (RI m03): a different facility and population.
- **Proposed: cross-cutting.**
- **Consensus flag: possible.** Unanimous referral and a long run of passes, but at 66-71%, below the original's 75-90% band.

**NM-BondQuestion2: library acquisition bonds ($19.3M).**
- **Narrow mechanism.** State GO bonds for academic, public-school, public and tribal library resource acquisitions. Target: libraries.
- **Sweep terms.** "librar".
- **Deciding precedent: NM 2024 Bond Question 2** (NM m24, passed 67.29%, Harris). Lean N (HB 308).
- **Others:** NM 2016-2022 library bonds (m02, m07, m13, m18; 62.7-68.8%), all passed. NJ Public Question 1 (2017), $125M bonds for grants to public libraries, passed 60.03% (2017 Wikipedia list); lean not coded.
- **Proposed: cross-cutting.**
- **Consensus flag: possible** (same reasoning as Q1).

**NM-BondQuestion3: higher-education, special-school and tribal-school capital bonds ($352.2M).**
- **Narrow mechanism.** State GO bonds for capital improvements at public colleges and universities (with special and tribal schools). Target: higher-education facilities.
- **Sweep terms.** "higher education", "universit", "college", "community college".
- **Deciding precedent: NM 2024 Bond Question 3** (NM m25, passed 65.70%, Harris). Lean N (HB 308).
- **Also N: NC Connect NC Public Improvement Bond (Mar 15, 2016).** $2B, of which $980M is for the University of North Carolina and $350M for community colleges, so its main part is higher education. Passed 65.58% (2016 Wikipedia list). Allocations from the act's text ([H943v8, S.L. 2015-280](https://www.ncleg.gov/Sessions/2015/Bills/House/HTML/H943v8.html)). Votes on HB 943 ([ncleg.gov](https://www.ncleg.gov/BillLookUp/2015/H943)): Senate 46-2 and 41-2 (Sept 23-24, 2015); final House votes 86-23 and 93-20. A 50-member Senate voting 46-2 cannot be party-line: **N**. Primary sponsor: Rep. Arp (party not checked; it does not matter, given the vote).
- **Others (not coded):** NM 2016-2022 higher-ed bonds (m03, m09, m14, m19); ME Q4 and Q5 (2018, university and community-college bonds, passed); CA Prop 51 (2016) and CA Prop 13 (2020), K-12 bundles that include community colleges or universities; RI higher-ed bonds (see RI-Q1).
- **Proposed: cross-cutting.**
- **Consensus flag: possible.**

### Arkansas

**AR-Issue3: economic development programs and economic development districts.**
- **What it does (SJR 15 of 2025, sponsor Sen. J. Dismang; text from the SoS notice, `data/measures/raw_t2/sources/AR/Issue_No._3_SJR_15_of_2026_.pdf`).**
  - Section 1, listed first, lets the General Assembly create programs and make loans and grants of public money for economic development, "including without limitation" economic development districts.
  - Section 2 lets those districts issue bonds payable from any funds allocated to them, outside the Article 12 §4 debt limits.
  - Section 4 amends Article 12 §5, the local-government exception for financing economic development projects, to add districts.
  - The popular name and ballot title lead with "economic development" and then the districts.
- **Narrow mechanism.** Constitutional authority for public financing of private economic development (loans, grants and bonds), here extended to special districts. Target: economic development projects.
- **Sweep terms.** "economic development", "industrial development", "infrastructure district", "tax increment", "blight", "job creation".
- **Deciding precedent: AR 2016 Issue 3** (AR m03, passed 65.34%, Trump-2016). It removed the cap on Amendment 82 state bonds for economic development projects and amended the same Article 12 §5, letting local governments fund economic development projects and services (2016 Wikipedia list; AR m03 ballot text).
  - **Lean N.** SJR 16 (2015) was sponsored by Sen. J. Woods and Rep. Eads ([arkleg.state.ar.us](https://arkleg.state.ar.us/Bills/Detail?id=SJR16&ddBienniumSession=2015%2F2015R); both Republicans by my knowledge, **unconfirmed**). It passed the House 70-22 (7 not voting, 1 present) and the Senate 20-5 (7 not voting, 2 present) (roll-call pages: [House](https://arkleg.state.ar.us/Bills/Votes?id=SJR16&rcs=1912&chamber=House&ddBienniumSession=2015%2F2015R), [Senate](https://arkleg.state.ar.us/Bills/Votes?id=SJR16&rcs=1643&chamber=Senate&ddBienniumSession=2015%2F2015R)).
  - The Senate no votes were Chesterfield, Elliott, Hester, Irvin and D. Johnson. By my knowledge that is three Democrats and two Republicans, which would make the no votes bipartisan, but the page gives no party labels (**unconfirmed**).
  - No party or governor position was found. Under the I-1491 ruling (no party backing on record = N), it is coded **N**. A neutral precedent that passed in a Trump state makes the measure cross-cutting.
- **District/bond part (alternative main part): TX 2021 Proposition 2.** HJR 99 (87R) lets counties, cities and towns issue bonds for development in unproductive, underdeveloped or blighted areas, repaid from the growth in property-tax revenue there. Passed 931,453-544,834 ([Wikipedia, 2021 Texas amendments](https://en.wikipedia.org/wiki/2021_Texas_constitutional_amendment_election)). House 127-15 and 126-13, Senate 27-4 ([enrolled HJR 99](https://capitol.texas.gov/tlodocs/87R/billtext/html/HJ00099F.htm)): **N**. It is also cross-cutting on this reading.
- **Others:**
  - OK SQ 833 (2024; SJR 16): municipal public infrastructure districts, formed on a 100%-of-owners petition, that issue bonds repaid by special assessments. Failed (~38%, Trump-2024). Senate 38-7, House 66-27 ([OK Policy Institute](https://okpolicy.org/sq833/), which gives no party positions). The sponsor, Sen. John Haste (R), is from a search snippet only (**unconfirmed**). Lean not coded. R or N, a failure in a Trump state is cross-cutting.
  - AL 2022 Amendment 7 (Nov 2022), "Local Economic and Industrial Development Bonds and Financing": passed (2022 Wikipedia list). It concerns local-government financing of industrial development. Close; lean not coded.
- **Dropped:** NC Connect NC (its "economic development" label covers capital projects, not financing of private development); AR 2020 Issue 1 (highway sales tax).
- **Proposed: cross-cutting.** It is cross-cutting on either main-part reading and under any lean coding, except if AR 2016 Issue 3 were coded R and were the only precedent counted.
- **Consensus flag: no.**

**AR-Issue4: $500M GO bonds for water, waste disposal and pollution abatement.**
- **Narrow mechanism.** State GO bonds for water supply, waste disposal or wastewater, pollution control, drainage, irrigation and flood control. Target: water and wastewater infrastructure.
- **Sweep terms.** "water", "sewer", "wastewater", "waste disposal", "pollution", "flood".
- **Deciding precedent: NC Connect NC (Mar 2016).** A bundle that contains $309.5M in water/sewer loans and grants ([H943v8](https://www.ncleg.gov/Sessions/2015/Bills/House/HTML/H943v8.html)). Passed 65.58%. Lean **N** (Senate 46-2 and 41-2; [ncleg.gov](https://www.ncleg.gov/BillLookUp/2015/H943)). A bundled precedent counts if it contains the mechanism.
- **Also: TX 2019 Proposition 2** (SJR 79, 86R). Lets the Water Development Board issue up to $200M in GO bonds for water supply and sewer service in economically distressed areas. Passed (2019 Wikipedia list; the final share was not opened). Senate 21-10 and 22-8, House 114-27 ([enrolled SJR 79](https://capitol.texas.gov/tlodocs/86R/billtext/html/SJ00079F.htm)).
  - The House vote needs members of both parties, given the chamber's size; the party split is **not confirmed**.
  - Coded N provisionally. If it were coded R, it passed in a Trump state (aligned direction), but NC Connect NC (N) still decides the class.
- **Others (not coded):** ME Question 2 (2018, $30M wastewater bonds, passed 54.62%); CA Prop 3 (2018, water bond initiative, failed); CA Prop 68 (2018, parks/water bundle, passed): L, authored by Sen. Kevin de León (D) and endorsed by Gov. Brown (D), with Republican Sen. Moorlach opposed ([Wikipedia](https://en.wikipedia.org/wiki/2018_California_Proposition_68)). CA Prop 4 (2024, climate/water bundle). RI 2018 Q3 (green economy and clean water, RI m10).
- **Dropped:** TX 2025 Prop 4 (sales-tax dedication to a water fund; out of window and not bonds); LA 2022 Am. 4 (waiving water charges).
- **Proposed: cross-cutting.**
- **Consensus flag: no.**

### Rhode Island (statewide tests only)

**Lean of RI's own bond referrals.** RI bonds are referred in Article 5 of the state budget, so the only roll calls are on the whole budget.
- **FY2025 budget (2024 bonds: m23-m26).** The House passed it **69-5**. Four of the nine House Republicans voted yes, including Minority Leader Mike Chippendale; five voted no (Nardone, Morgan, Quattrocchi, Rea, Roberts) ([What'sUpNewp, June 7, 2024](https://whatsupnewp.com/?p=483736)). The Senate passed it **35-2** ([RI General Assembly press release, June 14, 2024](https://www.rilegislature.gov/pressrelease/Lists/PressReleases/DispForm.aspx?ID=374693)).
  - The Republican caucus split, and its leader voted yes, so the vote is not party-line. Coded **N (weak)**.
  - Caveat: a majority of House Republicans (5 of 9) voted no. On the strict FL Am. 5 analogy (most of one party against), it could be coded L. It is also a vote on the whole budget, not on the bonds alone.
- **FY2021 budget (Mar 2021 bonds: m12-m18).** Passed the House **59-6**, Dec 16, 2020 ([Patch](https://patch.com/rhode-island/cranston/rhode-island-house-reps-approve-2021-state-budget)), which gives no party split. Coded **N (weak)**: 6 no votes is fewer than the Republican caucus, but how Republicans voted is **unconfirmed**.
- These leans matter only for RI-Q2 and RI-Q3. For RI-Q1 and RI-Q5, out-of-state N precedents decide.

**RI-Q1: higher-education facilities bonds ($275M).**
- **Narrow mechanism.** State GO bonds for capital projects at the public university and colleges. Target: higher-education facilities.
- **Deciding precedents:** NM 2024 Bond Q3 (N, unanimous HB 308) and NC Connect NC (N; main part UNC and community colleges). See NM-BondQuestion3.
- **In-state (not decisive):** RI 2016 Q4 (m04, 59.48%), 2018 Q2 (m09, 59.47%), Mar 2021 Q1 (m12, 59.39%), 2022 Q1 (m19, 57.60%), 2024 Q2 (m23, 59.82%). All passed.
- **Proposed: cross-cutting.**
- **Consensus flag: no** (RI's own higher-ed bonds pass with 57-60%).

**RI-Q2: housing and homeownership bonds ($120M).**
- **Narrow mechanism.** State GO bonds for affordable housing production, preservation and homeownership. Target: housing. This is the same mechanism and target as Tier 1 CA-P1.
- **Precedents:** RI 2016 Q7 (m07, 58.04%), Mar 2021 Q3 (m14, 66.03%) and 2024 Q3 (m24, 65.81%), all passed in Democratic states; CA Prop 1 (2018), CA Prop 2 (2018) and CA Prop 1 (Mar 2024), as in Tier 1.
- **Leans:**
  - RI 2024 Q3: N (weak), from the FY2025 budget vote above.
  - CA Prop 2 (2018) was coded **N** in Tier 1 (`docs/ext_classification/CA.md`, CA-P1), quoting Wikipedia that supporters included both the California Democratic and Republican parties. **Re-confirmed Oct 20 (main session).** The current revision of the [Wikipedia page](https://en.wikipedia.org/wiki/2018_California_Proposition_2) (revision of Aug 16, 2026, read through the Wikipedia API) lists supporters including "the [[California Democratic Party]] ... and the [[California Republican Party]]" and names the California Libertarian Party as "a major opponent". An earlier check in this draft reported the statement missing; that check was wrong (a text-extraction error), and the page has not changed since before Tier 1 cited it.
  - CA Prop 1 (2018) is L (weak) and CA Prop 1 (2024) is L (Tier 1).
- **Proposed: cross-cutting**, via CA Prop 2 (N, as approved in Tier 1) and RI 2024 Q3 (N, weak).
- **Judgment call:** only if CA Prop 2 were dropped (Tier 1's own CA-P1 call: revenue bonds, a supportive-housing target) and the RI 2024 budget vote were coded L would every precedent be L and passed in a Democratic state (**partisan-aligned**). With CA Prop 2 counted, as in Tier 1, it is cross-cutting.
- **Consensus flag: no.**

**RI-Q3: economic development, site development and growth-industry infrastructure bonds ($100M).**
- **Narrow mechanism.** State GO bonds for industrial site preparation (first-listed, $55M) and infrastructure for growth industries ($45M). Target: industrial and economic-development sites.
- **Deciding precedent: RI Mar 2021 Q7, Industrial Facilities Infrastructure** (RI m18, passed 58.91%, Biden-2020). $60M, led by "Industrial Site Development" ($40M), the same program as RI-Q3's first-listed item. Lean **N (weak)**: FY2021 budget 59-6, party split unconfirmed.
- **Others:** ME Q1 (2017, $50M for technology-sector infrastructure and business loans, passed 2017 list) matches the "growth industry infrastructure" part; lean not coded. RI 2016 Q5 (m05, port infrastructure) is a different target.
- **Dropped:** NC Connect NC (no site-development component); AL 2022 Am. 7 and AR 2016 Issue 3 (financing authority for private development, not state capital bonds).
- **Proposed: cross-cutting** (low confidence).
- **Judgment call:** coded L (a Democratic budget), RI 2021 Q7 is L passing in a Democratic state, so **partisan-aligned**, unless ME 2017 Q1 is counted and coded N. Recommended: N, as with I-1491 (no party position or party-line vote on record).
- **Consensus flag: no.**

**RI-Q4: cultural economy bonds ($50M: State History Center $45M; State Preservation Grants $5M).**
- **Main part.** The State History Center: first-listed and 90% of the money. The FY2025 House budget had dropped a $60M bond "for a new state archive building" ([What'sUpNewp](https://whatsupnewp.com/?p=483736)), so this facility has not been on a ballot before.
- **Narrow mechanism.** State GO bonds to build a state history/archives center. Target: the state's historical collections facility.
- **Sweep terms.** "histor", "archive", "museum", "cultural", "arts", "preservation", "heritage".
- **Proposed: no precedent.** No 2016-2024 measure bonded for a state history or archives building.
- **Considered and dropped:**
  - **AL 2022 Amendment 1 (May 24, 2022).** $85M in bonds: $80M for state parks and $5M for historical sites managed by the Alabama Historical Commission. Passed 77%. HB 565 by Reps. Ledbetter (R) and Kitchens (R): House 97-1, Senate 29-0, concurrence 98-0 ([Ballotpedia News](https://news.ballotpedia.org/?p=20590)): N. Historic *sites* are a different target from a new history center, and the historic-site money is a small part of that bundle.
  - **RI Mar 2021 Q6** (m17, 60.67%): Cultural Arts and the Economy grants plus State Preservation Grants. It matches only RI-Q4's minor part ($5M preservation grants).
  - **RI 2024 Q5** (m26, 56.40%): arts-infrastructure grants. A different target.
- **Judgment call:** on a broader reading ("cultural and heritage capital bonds"), AL 2022 Am. 1 (N, passed, Trump) makes it **cross-cutting**. Recommended: strict, **no precedent**, as with CA-P43 (a close target is not the same target).
- **Consensus flag: no.**

**RI-Q5: Green Economy bonds ($55M, environmental and recreational purposes).**
- **Main part.** The question is the latest in RI's "Green Economy Bonds" series. The ballot text gives one purpose ("environmental and recreational purposes") for eight items; the first-listed is brownfields ($3M) and the largest is the Resilient Rhody Infrastructure Fund ($25M). It is classified as a general environment/recreation bond, as its own text frames it.
- **Narrow mechanism.** State GO bonds for environmental protection, open space and recreation. Target: environment and parks.
- **Deciding precedents (N):**
  - AL 2022 Amendment 1: $80M of its $85M is for state parks; N (House 97-1, Senate 29-0; [Ballotpedia News](https://news.ballotpedia.org/?p=20590)); passed 77% in a Trump state.
  - NC Connect NC: contains $100M for state parks and attractions; N (Senate 46-2).
- **Others:**
  - RI Green Economy and environment bonds: 2016 Q6 (m06, 67.62%), 2018 Q3 (m10, 78.86%), Mar 2021 Q2 (m13, 78.32%), 2022 Q3 (m21, 66.86%), 2024 Q4 (m25, 67.45%).
  - CA Prop 68 (2018): L.
  - CA Prop 4 (2024) and NY Prop 1 (2022): not coded.
  - ME Q4 (2024, trails bond): not coded.
- **On the alternative main part (the resiliency fund):** RI 2022 Q3 (municipal resiliency) and CA Prop 4 (2024, climate bonds) are the precedents; the class would rest on RI's weak N. Not recommended, since the ballot text frames the eight items as one purpose.
- **Proposed: cross-cutting.**
- **Consensus flag: no.** RI environment bonds pass with 67-79%, but RI's Republican caucus split on the referring budget.

### Hawaii (statewide tests only)

**HI-Question2: county RISE bonds (tax-increment bonds), outside county debt limits.**
- **Narrow mechanism.** County bonds for public improvements in designated districts, repaid solely from future growth in property-tax revenue there (tax-increment financing), excluded from the county debt limit. Target: local TIF bonding.
- **Sweep terms.** "tax increment", "increment", "blight", "redevelopment", "infrastructure district", "debt limit".
- **Deciding precedent: TX 2021 Proposition 2.** It lets counties (and cities and towns) issue bonds for development of blighted or underdeveloped areas, repaid from the increase in property-tax revenue there. The same mechanism and the same target. Passed 931,453-544,834 ([Wikipedia](https://en.wikipedia.org/wiki/2021_Texas_constitutional_amendment_election)), Trump-2020.
  - Lean **N**: HJR 99 passed the House 127-15 (concurrence 126-13) and the Senate 27-4 ([enrolled HJR 99](https://capitol.texas.gov/tlodocs/87R/billtext/html/HJ00099F.htm)).
  - With 150 House members, 127 yes votes must include large numbers from both parties (the chamber's party split was not opened).
- **Others:** NE 2020 Amendment 2 (lengthens TIF repayment from 15 to 20 years in extremely blighted areas; passed 61.16%, 2020 Wikipedia list): the same TIF device, a narrower change; lean not coded. OK SQ 833 (2024): special-assessment districts, a different repayment device; dropped.
- **Dropped:** HI 2016 disposition of excess revenues (HI m01): a different mechanism.
- **Proposed: cross-cutting.**
- **Consensus flag: no.**

### South Dakota

**SD-ConstitutionalAmendmentK: trust fund for unclaimed property.**
- **Narrow mechanism.** A constitutional permanent trust fund holding unclaimed (abandoned intangible) property, with part of its earnings distributed to the general fund. Target: unclaimed-property receipts.
- **Sweep terms.** "unclaimed", "abandoned property", "trust fund", "permanent fund".
- **Deciding precedent: LA 2020 Amendment 7, Unclaimed Property Permanent Trust Fund.** It puts unclaimed-property receipts above administrative costs into a constitutional permanent trust fund and sends investment revenue to the general fund (2020 Wikipedia list). The same mechanism and target. Passed (1,267,414-702,930, about 64%, per a search summary; the yearly list shows it approved), Trump-2020.
  - **Lean N:** the amendment "resulted from a compromise between Democratic Gov. John Bel Edwards and Republican State Treasurer John Schroder" and "sailed through the legislature this summer with bipartisan support" ([WWNO](https://www.wwno.org/politics/2020-10-14/amendment-7-on-the-2020-louisiana-ballot-what-to-know-about-protecting-our-unclaimed-money)).
  - The Senate concurrence vote of 35-0 on SB 12 (2020 1st Extraordinary Session) is from a search snippet only (**unconfirmed**).
- **Dropped:** ND 2024 Measure 3 (legacy-fund spending limit), OK SQ 814 (2020, tobacco-settlement trust deposits), LA 2016 Am. 5 and 2023 Am. 4 (revenue stabilization fund), TX 2023 Prop 14 (parks trust fund). Each is a permanent fund with a different revenue source and target.
- **Proposed: cross-cutting.**
- **Consensus flag: possible.** It is technical, bipartisan-type and costs no money. The one precedent passed with about 64%, below the band.

### Minnesota

**MN-ConstitutionalAmendment1: permanent school fund distributions.**
- **Narrow mechanism.** Change the constitutional rule for distributing the permanent school fund to school districts (here a policy set by law instead of net interest and dividends only), raising payouts. Target: permanent school fund distributions to schools.
- **Sweep terms.** "school fund", "permanent fund", "land grant", "distribution".
- **Deciding precedent: TX 2019 Proposition 7.** It raises the maximum discretionary transfer from Permanent School Fund land proceeds to the Available School Fund from $300M to $600M per entity a year. Passed (74.1% per the 2019 Wikipedia list), Trump-2016.
  - Lean **N:** HJR 151 passed the House **139-4** and the Senate **31-0** ([enrolled HJR 151](https://capitol.texas.gov/tlodocs/86R/billtext/html/HJ00151F.htm)).
- **Others (not coded):**
  - UT 2024 Amendment B: raises the cap on annual State School Fund distributions from 4% to 5%; passed 71.38%, Trump-2024 (2024 list).
  - UT 2016 Amendment B: distribution, investment and expenditure of the State School Fund; passed 64.10% (2016 list).
  - NM 2022 Amendment 1 (NM m20, 70.34%; Biden-2020): an extra 1.25% distribution from the Land Grant Permanent Fund, for early childhood and at-risk K-12 programs. The same device; the target is partly different (early childhood).
  - Any lean for these leaves the class cross-cutting, given TX's N.
- **Dropped:** MN 2024 Amendment 1 (MN m02, environment trust fund renewal): a different fund. AZ Prop 123 (2016, state land trust distributions to education): the same device and target. It would count; lean not coded; not needed.
- **Proposed: cross-cutting.**
- **Consensus flag: possible.** Comparable measures passed with 64-74%, and its precedent's referral was near-unanimous.

## 3. Judgment calls

1. **RI-Q4: main part and target breadth.**
   - Options: (a) main part = the State History Center, strict target, **no precedent**; (b) "cultural/heritage capital bonds", so AL 2022 Am. 1 (N, historic sites plus parks) counts and it is **cross-cutting**; (c) read the preservation-grants item as the main part, so RI 2021 Q6 counts, cross-cutting or aligned depending on RI's lean.
   - Recommendation: (a), consistent with CA-P43.
2. **Lean of RI's budget-borne bond referrals.**
   - In 2024, House Republicans split 4-5 (their leader voted yes) and the Senate voted 35-2. In 2020, the House voted 59-6 with no party split found.
   - Options: N (no party-line vote; the minority leader voted yes) or L (Democratic budget, most House Republicans against in 2024).
   - Decisive only for RI-Q3 (and for RI-Q2 if CA Prop 2 is dropped).
   - Recommendation: N, as with I-1491 (no party position on record), with RI-Q3 at low confidence.
3. **CA Prop 2 (2018) lean, carried over from Tier 1: resolved.** The statement that both state parties supported it is on the current Wikipedia page (re-checked Oct 20 in the main session; an earlier check here was a text-extraction error). Tier 1's N stands, and RI-Q2 is cross-cutting unless CA Prop 2 is dropped as a precedent.
4. **AR-Issue3: main part.**
   - Options: the general economic-development financing authority (AR 2016 Issue 3, N); the districts with off-debt-limit bonds (TX 2021 Prop 2, N); or count OK SQ 833.
   - Recommendation: classify by the ballot title's first item (economic development financing authority). Cross-cutting either way.
   - The AR 2016 lean rests on a cross-party Senate no vote whose party labels are unconfirmed. If coded R (Republican sponsors) and with SQ 833 not counted, it would be aligned. Recommend N.
5. **RI-Q5: main part.** Options: the series' framing ("environmental and recreational purposes", recommended; AL 2022 Am. 1 and NC Connect NC decide) or the largest item (resiliency fund; rests on RI's lean). Recommendation: the series framing.
6. **Bundled precedents.** NC Connect NC counts as a bundle containing water/sewer (AR-Issue4) and parks (RI-Q5), and as the main part for higher education (NM-BQ3, RI-Q1). This follows "a bundled precedent counts if it contains the same mechanism". Accept, or require the precedent's main part to match: AR-Issue4 would then rest on TX 2019 Prop 2 alone (split unconfirmed), and RI-Q5 on AL 2022 Am. 1 alone (still N, still cross-cutting).
7. **Consensus flags.** Proposed as possible: NM-BQ1, NM-BQ2, NM-BQ3, SD-K, MN-CA1. None firm or likely.

## 4. Unconfirmed items

- Party labels of the AR 2015 SJR 16 sponsors (Woods, Eads) and of the five Senate no votes (from my knowledge).
- The party split of the TX 2019 SJR 79 House vote (114-27), and of the Texas chambers generally (for HJR 99 and HJR 151, the margins make it irrelevant).
- The RI 2020 House budget vote's party split, and the RI Senate's party makeup in 2020 and 2024.
- The LA 2020 Am. 7 Senate concurrence vote (35-0) and the exact final result (64.3%): search snippets.
- OK SQ 833 sponsor Sen. John Haste (R): search snippet. The final SQ 833 result (~38%): snippet; the 2024 list shows it failed.
- The 2012 presidential winner in NC (Connect NC, Mar 2016): not checked; not needed, because Connect NC is N.
- CA Prop 2 (2018) both-party support: re-confirmed on the current Wikipedia revision (Oct 20).
- The leans of NJ PQ1 (2017), ME 2017 Q1, ME 2018 Q2/Q4/Q5, NE 2020 Am. 2, AL 2022 Am. 7, UT 2016 and 2024 Am. B, and NM 2022 Am. 1: not coded; none decides a class.
- **2025 measures (outside the window, sensitivity only):** OH 2025 Local Public Infrastructure Bond Amendment (state GO bonds for local infrastructure, which may include water and sewer; relevant to AR-Issue4); TX 2025 Prop 1 (permanent fund for the technical college system; a different target from MN-CA1); TX 2025 Prop 4 (sales-tax dedication to the water fund). None would change a class.
