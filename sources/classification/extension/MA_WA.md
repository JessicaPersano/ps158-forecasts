# Cross-cutting classification, extension measures: Massachusetts (9) and Washington (3)

**Draft prepared by Claude (AI) for the author's review, Oct 18, 2026.** Every class, lean code and precedent below is a proposal for the author to accept, change or reject.

## How the rules were applied

- The rules are the ones in `docs/preregistration.md` ("Cross-cutting rule"), applied as they were in `docs/prereg_classification_narrow.md`:
  - same mechanism aimed at the same target, in either direction;
  - a bundled 2026 measure is classified by its main part, and a bundled precedent counts if it contains the same mechanism;
  - lean is coded from content and party backers, never from result or margin;
  - "state won" = most recent presidential election on or before the precedent's date.
- **Sweep.** I downloaded the wikitext of [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures) through [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) (`https://en.wikipedia.org/wiki/YYYY_United_States_ballot_measures`) and keyword-searched it for each mechanism. Search terms included public record/sunshine/transparency, collective bargaining/union, primary/top-two/top-four, registration/same-day, TABOR/revenue limit/refund/rebate, sporting goods/conservation fund, zoning/lot size/single-family/dwelling, marijuana/cannabis, firearm/gun/magazine/extreme risk, income tax/millionaire/capital gains/surtax, parent/parental, and transgender/athlet/sports.
  - The 2022 page uses a different table format (Passed/Failed only, no vote shares), so it was searched separately.
  - "None found" means none on those pages.
- **In-state candidates.** I read the 2016–2024 rows of `data/curated_ext/MA/past_measure_titles.csv` and `data/curated_ext/WA/past_measure_titles.csv`. WA 2025 SJR 8201 is outside the window.
- **Presidential winners.** These extend the lists in `docs/prereg_classification_proposal.md`. Added states were checked against the state results tables on the Wikipedia pages for the [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election), [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) and [2024](https://en.wikipedia.org/wiki/2024_United_States_presidential_election) elections:
  - 2016 Clinton: MD, NY, OR, MA, ME (statewide).
  - 2016 Trump: MI, SD, MO, AK, MT.
  - 2020 Biden: MD, NY, OR, MA, ME.
  - 2020 Trump: SD, MO, OH, MT, AK.
  - 2024 Trump: SD, AZ.
- **Not used:** Ballotpedia itself (I did not try it). Two pages on news.ballotpedia.org (Ballotpedia's news site) were opened and are cited below, as the narrow file also cited Ballotpedia News. If the author reads the ban as covering that subdomain, see judgment call 6. Also not used: polls, money, endorsements of the 2026 measures, and anything under `pipeline/outputs/`.
- **Search summaries.** Where a fact comes only from a search-engine summary and the page was not opened, it is marked **unconfirmed**.

## 1. Summary table

L/R/N = liberal / conservative / neutral. Pct = statewide Yes share from the Wikipedia year list (or the in-state CSV).

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| MA-Q1 | Put the Legislature (and Governor's office) under the public-records law | MO Amendment 1 "Clean Missouri" (2018, MO, passed 62.0%, Trump-2016), a bundle that includes the legislative-records rule | L (or N) | **cross-cutting** | possible (transparency; MA 2024 audit question got 71.6%) | medium |
| MA-Q2 | Collective-bargaining rights for public-defender agency (CPCS) employees | none under the same-target test | — | **no precedent** | no | medium |
| MA-Q3 | Replace party primaries with a top-two all-candidate primary | FL Am. 3 (2020, FL, failed 57.0% < 60%, Trump); AZ Prop 133, ban on top-two/four/five (2024, AZ, failed 42.2%, Trump); SD Am. V (2016, SD, failed 44.5%, Trump); SD Am. H (2024, SD, failed 34.4%, Trump) | N; R; not coded; not coded | **cross-cutting** | no | high |
| MA-Q4 | Election Day voter registration | NY Proposal 3 (2021, NY, failed 43.7%, Biden); MD Q2 (2018, MD, passed 67.8%, Clinton); MI Proposal 3, bundle incl. same-day registration (2018, MI, passed 66.9%, Trump-2016) | L; not coded; not coded | **cross-cutting** | no | high |
| MA-Q5 | State revenue cap with refund of excess | CO Prop CC, keep revenue above TABOR cap (2019, CO, failed 46.3%, Clinton-2016); CO Prop HH, raise the TABOR cap (2023, CO, failed 40.7%, Biden-2020) | L; L | **cross-cutting** | no | medium-high |
| MA-Q6 | Dedicate sporting-goods sales tax to conservation | GA Am. 1 (2018, GA, passed 82.9%, Trump-2016); TX Prop 5 (2019, TX, passed 88.0%, Trump-2016) | N; N (TX vote unconfirmed) | **cross-cutting** | **yes** | high |
| MA-Q7 | State override of minimum lot size for single-family homes | none | — | **no precedent** | no | high |
| MA-Q8 | Repeal retail sale of recreational marijuana | OH Issue 2 (2023, OH, passed 57.2%, Trump-2020); SD Am. A (2020, passed 54.2%, Trump); MT I-190 (2020, passed 56.9%, Trump); MO Am. 3 (2022, passed, Trump-2020); MA Q4 (2016, MA, passed 53.7%, Clinton); plus the other legalization measures 2016–24 | OH = N; others not individually coded (any L or N code gives the same class) | **cross-cutting** | no | high |
| MA-Q9 | Referendum on the 2024 omnibus gun law; main part read as assault-style weapon / large-magazine / age-21 rules | CA Prop 63 (2016, CA, passed 63.1%, Clinton); WA I-1639 (2018, WA, passed 59.4%, Clinton); OR Measure 114 (2022, OR, passed ~50.7%, Biden) | L; L (moderate); L | **partisan-aligned** (primary reading) | no | **low** (see alternatives) |
| WA-IP26645 | Repeal tax on individual income over $1M; ban income taxes | CA Prop 30, tax on income > $2M (2022, CA, failed, Biden); IL graduated income tax (2020, IL, failed, Biden); MA Q1 4% surtax > $1M (2022, MA, passed 52.3%, Biden); WA I-2109 repeal capital-gains tax (2024, WA, failed 35.9%, Harris); others listed in notes | N; L; L; R | **cross-cutting** | no | medium-high |
| WA-IL26001 | Restore the original I-2081 parents' bill of rights in public schools | none (WA R-90 2020 dropped) | — | **no precedent** | no | medium |
| WA-IL26638 | Ban students defined as biologically male from girls' K-12 sports; sex verification | none (consistent with CO-P134) | — | **no precedent** | no | high |

**Counts (primary proposal):**
- **Cross-cutting (7):** MA-Q1, Q3, Q4, Q5, Q6, Q8; WA-IP26645.
- **Partisan-aligned (1):** MA-Q9.
- **No precedent (4):** MA-Q2, MA-Q7; WA-IL26001, WA-IL26638.
- **Consensus flag:** MA-Q6 (firm); MA-Q1 (possible).

## 2. Per-measure notes

### MA-Q1: public records for the Legislature and Governor's office

- **Narrow mechanism.** It applies the general public-records law to the legislature (and governor's office). The target is legislative and executive records.
- **Precedent kept: MO Amendment 1 (2018, "Clean Missouri").** It is a bundle (lobbying, campaign finance, redistricting) that also made legislators' records and proceedings "subject to generally applicable law governing public access to public meetings (and records), including the Sunshine Law." That is the same mechanism, so it counts under the bundled-precedent rule ([News Tribune, Oct 7, 2018](https://www.newstribune.com/news/2018/oct/07/Voters-to-decide-fate-of-Clean-Missouri-initiative/)). It passed 62.02% ([2018 list](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)); Trump won MO in 2016.
- **Lean: L, moderate evidence.** The Missouri Republican Party opposed it; its spokesman said the redistricting part "would certainly benefit Democrats." Supporters described their endorsers as "Republicans, Democrats, independents" (same article). No Democratic leader is named in the source I opened.
  - If L: an L measure passing in a Trump state is cross-cutting.
  - If N: also cross-cutting. The class does not depend on the code.
- **Dropped.**
  - MA 2024 Q1 (auditor may audit the Legislature; in-state m14, 71.57%). Same target, but a different mechanism (audit authority, not records access).
    - If the author counts it, its lean is N: sponsored by Auditor DiZoglio (D) and resisted by the Democratic legislative leadership ([Wikipedia](https://en.wikipedia.org/wiki/2024_Massachusetts_Question_1)).
    - It passed in a Harris state, which is also cross-cutting. Wikipedia says DiZoglio "essentially taken over as leader" of the 2026 Q1 campaign (context only).
  - RI 2016 Question 2 (ethics commission jurisdiction over legislators), and ethics-commission measures in ND 2018 Measure 1, NM 2018 Amendment 2 and SD 2016 IM 22: a different mechanism.
- **Judgment call.** The class rests on a bundled precedent whose main part was redistricting. If bundled precedents are not allowed here, and the audit question is not counted either, MA-Q1 becomes no precedent.
- **Consensus flag (possible).** Government-transparency questions tend to pass by wide margins: MA 2024 Q1 got 71.6%, a little below the 75–90% band.

### MA-Q2: collective bargaining for CPCS employees

- **Narrow mechanism.** It grants bargaining rights to a specific group of public employees (the public-defender agency's staff).
- **No precedent under the same-target test.** No 2016–24 measure covers public-defender or comparable public-agency staff.
- **Considered and dropped.**
  - MA 2024 Q3 (in-state m16, 54.08%): bargaining rights for rideshare drivers, a different target (private gig workers). Lean not coded: the [2024 Massachusetts ballot measures](https://en.wikipedia.org/wiki/2024_Massachusetts_ballot_measures) page gives no party positions.
  - IL Amendment 1 (2022), a constitutional right to bargain for all workers: a general right, not a grant to one group. Lean not coded; its Wikipedia page did not exist under the title I tried.
  - Right-to-work measures (AL Am. 8 2016, VA Q1 2016, MO Prop A 2018, TN 2022): these regulate union-security agreements, a different mechanism.
  - OR Measure 119 (2024), cannabis labor peace: a different mechanism.
- **Judgment call.** If the mechanism is read as "extend bargaining rights to a group without them," MA 2024 Q3 and IL 2022 Am. 1 become precedents. The class would then hinge on their leans, which are not coded: if either is N, cross-cutting; if both are L, aligned, since both passed in Dem states.

### MA-Q3: top-two primary

- **Narrow mechanism.** It replaces party primaries with a single all-candidate primary from which the top two advance. Opposite-direction bans count.
- **Precedents (all from the [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures), [2020](https://en.wikipedia.org/wiki/2020_United_States_ballot_measures) and [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) lists):**
  - **FL Amendment 3 (2020) = N.** "Florida's Democratic and Republican parties, as well as a number of diverse organizations, oppose Amendment 3"; it was backed by All Voters Vote ([WUSF](https://www.wusf.org/politics-issues/2020-10-09/democrats-republicans-both-oppose-top-two-open-primary-amendment)). It failed (57.03%, under the 60% threshold) in a Trump state. A neutral precedent is enough for cross-cutting.
  - **AZ Prop 133 (2024) = R.** "Republican legislators unanimously voted to put Proposition 133 on the ballot", and "Democratic legislators unanimously voted against the measure" ([Ballotpedia News](https://news.ballotpedia.org/2024/08/22/arizona-voters-to-decide-on-competing-constitutional-amendments-addressing-primary-elections-and-electoral-changes-in-november/)). It is the same mechanism in the opposite direction (it bans top-two/four/five primaries). It failed 42.18% in a Trump-2024 state, so an R precedent failing in its own party's state is also cross-cutting.
  - SD Amendment V (2016) and SD Amendment H (2024), both top-two, both failed in Trump states. Leans not coded: the [SD Am. H Wikipedia page](https://en.wikipedia.org/wiki/2024_South_Dakota_Amendment_H) gives no party positions. They are not needed.
- **Considered (top-four/top-five variants).** AK Measure 2 (2020) and its 2024 repeal, NV Q3 (2022 and 2024), CO Prop 131, MT CI-126, ID Prop 1 and AZ Prop 140 (2024). Whether "top-N" counts as the same mechanism is a judgment call, but it does not matter: FL and AZ 133 already make the measure cross-cutting.

### MA-Q4: Election Day registration

- **Narrow mechanism.** Registering, or updating registration, at the polls on Election Day.
- **Precedents:**
  - **NY Proposal 3 (2021) = L.** It removed the 10-day registration deadline to allow same-day registration. "The New York State Democratic Committee ... and Working Families Party campaigned in support of proposals 1, 3, and 4"; "The New York Republican State Committee ... and Conservative Party of New York campaigned against proposals 1, 3, and 4" ([Wikipedia, 2021 NY state elections](https://en.wikipedia.org/wiki/2021_New_York_state_elections)). It failed (43.70%) in a Biden-2020 state. An L precedent failing in a Dem state is cross-cutting.
  - MD Question 2 (2018): authorizes Election Day registration; legislative referral; passed 67.77% in a Clinton state. Lean not coded; it is not needed.
  - MI Proposal 3 (2018): a bundle including same-day registration; "funded by the ACLU of Michigan" ([Wikipedia](https://en.wikipedia.org/wiki/2018_Michigan_Proposal_3)); passed 66.90% in a Trump-2016 state. No party positions on the page, so not coded. If coded L or N, it is also cross-cutting.
- **Dropped.** Automatic-registration measures (AK BM 1 2016, NV Q5 2018) are a different mechanism.

### MA-Q5: state revenue limit and rebate

- **Narrow mechanism.** A cap on total state revenue growth, with excess revenue refunded to taxpayers. Measures that loosen such a cap count, since a repeal or weakening is the same topic.
- **Precedents ([2019](https://en.wikipedia.org/wiki/2019_United_States_ballot_measures), [2023](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures)):**
  - **CO Prop CC (2019) = L.** "Sent to the ballot by the Democrat-led Legislature"; opponents included Republicans. This evidence is carried over from `prereg_classification_narrow.md` (KUNC) and was not re-opened. It failed 46.34% in a Clinton-2016 state, so cross-cutting.
  - **CO Prop HH (2023) = L.** It raises the TABOR revenue cap and lets the state keep revenue it would otherwise refund (bundled with property-tax cuts). "The proposition was generally supported by Democrats in the legislature, while being opposed by Republicans" ([Wikipedia](https://en.wikipedia.org/wiki/2023_Colorado_Proposition_HH)). It failed 40.69% in a Biden-2020 state, so cross-cutting.
- **Dropped.**
  - LA 2020 amendment replacing the expenditure-limit formula: a spending limit with no refund, a different target.
  - CO Prop 117 (2020): voter approval of fee enterprises, a different mechanism.
  - MA 2022 Q1 surtax (a tax rate, not a cap). Q5 mentions the surtax only as an item counted under the cap.
- **Possible addition.** CO Prop 120 (2021, bundled, includes retaining $25M above the TABOR cap) would also count; lean not coded.
- **Judgment call (small).** MA-Q5 ties the cap to wage growth, while TABOR uses population plus inflation. I treat both as the same instrument.

### MA-Q6: Nature for All Fund (sporting-goods sales tax)

- **Narrow mechanism.** Dedicate the state sales tax on sporting goods (outdoor recreation equipment) to conservation.
- **Precedents.** These are the same two used for CO-P137 in `prereg_classification_narrow.md`:
  - GA Amendment 1 (2018): passed 82.89%. N: HB 332 had one House nay and no Senate nays (gwf.org, carried over from that file and not re-opened).
  - TX Prop 5 (2019): passed 88.02%. N; its legislative vote is still unconfirmed.
  - Both passed in Trump-2016 states. Neutral precedents passing in Trump states are cross-cutting.
- **Dropped.** CA Prop 65 (2016; bag-fee revenue to a wildlife fund) has a different revenue source. TX 2023 Centennial Parks Fund is a different mechanism.
- **Consensus flag: yes.** Both precedents passed with 83–88%.
- **Note.** MA-Q6 adds environmental-justice and Indigenous-lands criteria and is "subject to appropriation". The main part, though, is the same earmark.

### MA-Q7: single-family homes on 5,000 sq ft lots

- **Narrow mechanism.** A state override of local minimum-lot-size zoning for single-family homes.
- **No precedent.** The sweep found no statewide zoning or lot-size measure in 2016–24.
- **Dropped as different mechanisms:** rent-control measures (CA Prop 10 2018, Prop 21 2020, Prop 33 2024), housing bonds (CA, RI, NM), and the CA 2024 local-bond threshold measure.

### MA-Q8: end retail sales of recreational marijuana

- **Narrow mechanism.** Legalized retail sale of adult-use marijuana; repeal is the same topic. Every adult-use legalization measure in the window legalizes commercial retail sale.
- **Precedents.** Adult-use legalization votes from the year lists:
  - 2016: CA, NV, ME and MA passed; AZ failed.
  - 2018: MI passed; ND failed.
  - 2020: AZ, NJ, MT and SD passed.
  - 2022: MD and MO passed; AR, ND and SD failed.
  - 2023: OH passed.
  - 2024: FL, ND and SD failed.
- **OH Issue 2 (2023) = N.** It was sponsored by an affiliate of the Marijuana Policy Project. Yes endorsers included Sen. Sherrod Brown (D), Rep. David Joyce (R), state Reps. Callender and Ferguson (R) and House Minority Leader Russo (D). Republican Senate President Huffman warned the legislature could repeal parts of it ([Wikipedia](https://en.wikipedia.org/wiki/2023_Ohio_Issue_2)). It passed 57.19% in a Trump-2020 state, so cross-cutting.
- **Robustness.** SD Amendment A (2020; Gov. Noem (R) "strongly opposed", per [Wikipedia](https://en.wikipedia.org/wiki/2020_South_Dakota_Amendment_A)), MT I-190 (2020) and MO Am. 3 (2022) also passed in Trump states. Only an R code could make them aligned, and none of them is a Republican-owned measure.
- **In-state.** MA 2016 Q4 (m04, 53.66%) is a precedent too; lean not coded.
- **Dropped.** Medical-marijuana measures are a different mechanism.

### MA-Q9: referendum on Chapter 135 of the Acts of 2024 (firearms)

- **What it is.** A veto referendum on an omnibus law. The AG's yes-statement says the law "increases the regulation of firearms, including ghost guns, machine guns, and assault-style weapons." Its parts include:
  - extreme-risk orders (ERPO) expansion;
  - ghost-gun serialization;
  - age 21 for semi-automatic rifles and shotguns;
  - bump stocks and Glock switches treated as machine guns;
  - assault-weapon and large-capacity magazine (LCM) rules;
  - carry bans in government buildings, polling places and schools;
  - licensing training.
- **Primary reading of the main part.** The assault-style weapon, LCM and age-21 rules: the headline restriction among the parts that have precedents. Precedents on this reading:
  - **CA Prop 63 (2016) = L.** LCM possession ban plus ammunition checks. "The measure has opposition from the Republican and Libertarian parties"; supporters were "a broad coalition of groups including the Democratic Party" ([Patch](https://patch.com/california/studiocity/what-proposition-63)). It passed 63.08% in a Clinton state.
  - **WA I-1639 (2018) = L, moderate evidence.** Age 21 and enhanced checks for "semiautomatic assault rifles". It was supported by Attorney General Bob Ferguson (D) ([Wikipedia](https://en.wikipedia.org/wiki/2018_Washington_Initiative_1639)). The WA Republican Party's position is **unconfirmed**. It passed 59.35% in a Clinton state.
  - **OR Measure 114 (2022) = L.** LCM ban plus permit-to-purchase with training. Kotek (D) supported it; Drazan (R) and Johnson (unaffiliated) opposed it ([JPR/OPB](https://www.ijpr.org/politics-government/2022-10-14/oregon-gubernatorial-candidates-have-different-visions-for-future-of-states-gun-laws)). It passed narrowly (about 50.7%, per a search summary of its Wikipedia page, which I downloaded but did not read for the figure) in a Biden state.
  - All three are L and passed in Dem states, so **partisan-aligned**.
- **Alternatives (this is the hardest call in the file):**
  1. **Ghost guns or machine-gun devices as the main part** (they lead the yes-statement): no 2016–24 precedent, so **no precedent**.
  2. **Count the ERPO component.** WA I-1491 (2016) passed 69.39% in a Clinton state. Its lean is **unconfirmed**: the only evidence found is a Democratic congressman's endorsement (search summary; page not opened). If it were coded N, the measure would be **cross-cutting**; if L, still aligned.
  3. **Count any gun-regulation measure.** This brings in background checks: ME Q3 (2016), opposed by Gov. LePage (R) and state Sen. Brakey (R) ([Wikipedia](https://en.wikipedia.org/wiki/2016_Maine_Question_3)), so L. It failed 48.20% in Clinton-won Maine, which would make the measure **cross-cutting**. NV Q1 (2016) passed in a Clinton state. Q9 does not create universal background checks, so I drop these under the narrow test.
- **Also dropped.** IA Amendment 1 (2022, right to bear arms with strict scrutiny), MT LR-130 (2020, local preemption) and NM 2024 firearm excise tax are different mechanisms.

### WA-IP26645: repeal the 9.9% tax on income over $1M and ban income taxes

- **Narrow mechanism.** A personal income tax on high incomes, in the repeal direction. The ban on future income taxes is the second part.
- **Precedents (year lists; the 2022 list gives Passed/Failed only):**
  - **CA Prop 30 (2022) = N.** A 1.75% tax on income above $2M for EVs and wildfire prevention, funded mainly by Lyft. "Opposed by the California Republican Party, the California Teachers Association..."; Gov. Newsom (D) also opposed it ([Wikipedia](https://en.wikipedia.org/wiki/2022_California_Proposition_30)). It failed in a Biden state. A neutral precedent means **cross-cutting**.
  - **IL graduated income tax (2020) = L.** Coded in `prereg_classification_narrow.md` (Pritzker for; GOP leaders against). It failed in a Biden state, so cross-cutting by itself too.
  - MA 2022 Q1 = L. A 4% surtax on income over $1M. Supporters included Senate President Spilka, Speaker Mariano and AG Healey (all D); Rep. Lombardo (R) is listed as an opponent ([Wikipedia](https://en.wikipedia.org/wiki/2022_Massachusetts_Question_1)). It passed 52.25% in a Biden state, which is aligned.
  - WA I-2109 (2024) = R. Repeal of the capital-gains tax on gains over $250K, brought by Let's Go Washington. WA GOP chair Rep. Jim Walsh (R) supported it; the 45th District Democrats opposed it ([Wikipedia](https://en.wikipedia.org/wiki/2024_Washington_Initiative_2109)). It failed 35.89% in a Harris state, which is aligned. The WA courts treat this tax as an excise; I count it because it is a tax on high earners' income from gains, but this is a judgment call.
  - Not individually coded:
    - CA Prop 55 (2016): passed.
    - ME Q2 (2016): passed 50.63%.
    - CO Am. 73 (2018): failed in a Clinton state.
    - AZ Prop 208 (2020): passed 51.75%, Biden.
    - TX Prop 4 (2019): constitutional ban on a personal income tax; passed 74.35%, Trump-2016.
    - IL 2024 advisory question on a 3% tax over $1M: passed 60.79%. Advisory; judgment call.
- **Class.** Cross-cutting via CA Prop 30 and IL 2020.
- **Alternative main part.** If the main part is read as only the income-tax ban, the precedent is TX Prop 4 alone, and the class turns on its lean, which is not coded.
- **Dropped.** Income-tax rate cuts (CO 116/121, NC 2018, LA 2021) change a flat rate, not a high-income tax. They are N in the narrow file and would only reinforce cross-cutting. Payroll taxes (ME 2018 Q1, WA I-2124 long-term-care premium) were also dropped.

### WA-IL26001: restore the I-2081 parents' bill of rights

- **Narrow mechanism.** A statutory list of parents' rights regarding public schools (records, notice, opt-outs), here restored to its 2024 text.
- **No precedent.** I-2081 was an initiative to the Legislature that the Legislature enacted in 2024, so it never went to the ballot. The sweep found no parents'-rights measure in 2016–24.
- **Dropped: WA Referendum 90 (2020, in-state m16, 57.82%).** It approved a comprehensive sex-education mandate with a parental opt-out: a curriculum mandate, not a parents'-rights statute.
  - If the author counts it: SB 5395 "passed each chamber on a party line", Gov. Inslee (D) supported it and the Washington State Republican Party opposed it ([Wikipedia](https://en.wikipedia.org/wiki/2020_Washington_Referendum_90)). That makes it L, approved in a Biden state, so **partisan-aligned**.

### WA-IL26638: girls' school sports and sex verification

- **No precedent.** The sweep found no statewide measure on transgender athletes in 2016–24. This matches CO-P134 in the original 32.
- MA 2018 Q3 (gender identity in public accommodations, m07) is a different mechanism.

## 3. Judgment calls most likely to change a class

1. **MA-Q9 main part.** Assault-weapon/LCM/age rules give aligned. Ghost guns give no precedent. Including ERPO (I-1491, lean unconfirmed) gives cross-cutting if N. Including background checks (ME Q3 2016) gives cross-cutting.
2. **MA-Q1 bundled precedent.** Clean Missouri counts only through its legislative-records clause. Without it, and without the 2024 audit question, the measure is no precedent.
3. **MA-Q2 target.** A narrow target (public-defender staff) gives no precedent. "Any group newly given bargaining rights" brings in MA 2024 Q3 and IL 2022 Am. 1, whose leans are uncoded, so the result is cross-cutting or aligned.
4. **WA-IL26001.** If WA R-90 (sex-ed mandate with opt-out) counts as a parental-rights precedent, the class is aligned.
5. **WA-IP26645 main part.** High-income tax gives cross-cutting (via CA Prop 30 = N and IL 2020). Income-tax ban alone gives TX Prop 4 only, lean uncoded.
6. **Source caveats.**
   - The AZ Prop 133 vote split comes from Ballotpedia News (news.ballotpedia.org). If that counts as Ballotpedia under the ban, MA-Q3 still rests on FL Am. 3 (N).
   - The WA I-1639 Republican position, the WA I-1491 lean, the TX Prop 5 legislative vote and the OR 114 vote share are unconfirmed.
   - The CO Prop CC and GA HB 332 evidence is carried over from the narrow file and was not re-opened.
