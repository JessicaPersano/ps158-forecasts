# Cross-cutting classification, extension measures: Florida, Georgia, North Carolina

Draft prepared by Claude (AI) for the author's review, Oct 18, 2026

Every classification, lean code and precedent match below is a proposal for the author to accept, change or reject. The rules applied are the binding ones in `docs/preregistration.md` ("Cross-cutting rule", lines 230-262), with the narrow same-mechanism, same-target test and the working principles of `docs/prereg_classification_narrow.md`.

## How the test was applied

- **Sweep.** I downloaded the full wikitext of the Wikipedia pages [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures) through [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) (`https://en.wikipedia.org/wiki/YYYY_United_States_ballot_measures`, via `action=raw`) and searched each page by regular expression for every mechanism below. The searches covered rainy-day/stabilization/reserve funds; tangible personal property, equipment, agricultural and farm exemptions; conservation-use, timber and acreage; homestead exemptions; partisan/nonpartisan elections and probate judges; 911/emergency communications; voter identification, absentee and mail ballots; income-tax caps; and property-tax levy and revenue limits. "None found" means none on those pages. The 2022 page gives only Passed/Failed.
- **In-state candidates.** I read every 2016-2024 row of `data/curated_ext/{FL,GA,NC}/past_measure_titles.csv` (ballot text and statewide Yes %).
- **Presidential winners.** For states on the list in `docs/prereg_classification_proposal.md`, I used that list. For the other states, I checked the "Results by state" tables in the Wikipedia wikitext of the [2016](https://en.wikipedia.org/wiki/2016_United_States_presidential_election) and [2020](https://en.wikipedia.org/wiki/2020_United_States_presidential_election) election pages.
  - 2016, Trump: SC, NE, AR, PA, MI, GA, TX, NC.
  - 2020, Trump: SC, NE, AR, TX, NC.
  - 2020, Biden: PA, MI, GA.
  - **Georgia went to Biden in 2020.** So every GA precedent from 2021-2024 counts as being in a Democratic-won state, except a same-day Nov 2024 race, where GA went to Trump.
- **Ballotpedia.** I made one WebFetch to a Ballotpedia News page (news.ballotpedia.org), and it was not blocked. I used two Ballotpedia News articles in all, both cited below. I made no attempt on ballotpedia.org itself.
- **Not used:** anything under `pipeline/outputs/`, polls, campaign money, 2026 endorsements or forecasts.

## 1. Summary table

L/R/N = liberal / conservative / neutral lean. A winner such as "Trump-2016" means the most recent presidential race on or before the precedent's date. In the measure IDs, "NC-PHOTOID" stands for `NC-CONSTITUTIONALAMENDMENTREQUIREPHOTOIDFORVOTING`, "NC-INCTAX35" for `NC-CONSTITUTIONALAMENDMENTMAXIMUMINCOMETAXRATEOF35`, and "NC-LEVYLIMIT" for `NC-CONSTITUTIONALAMENDMENTPROPERTYTAXLEVYLIMIT`.

| measure_id | main mechanism | surviving precedents (year, state, result, state winner) | lean of each | proposed class | consensus flag | confidence |
|---|---|---|---|---|---|---|
| FL-A1 | Raise the size cap of the state budget-reserve (rainy-day) fund and mandate deposits into it | SC Am. 1, General Reserve Fund 5% to 7% (2022, SC, passed 61.9%, Trump-2020); SC Am. 2, Capital Reserve Fund 2% to 3% (2022, SC, passed, Trump-2020) | N; N (same resolution) | **cross-cutting** | no | medium-high |
| FL-A2 | Property-tax exemption for agricultural tangible personal property (farm equipment and goods) | GA 2022 Ref. B, expand the farm equipment and products exemption (GA, passed 76.5%, Biden-2020) | N (R sponsor, no party opposition found; votes unconfirmed) | **cross-cutting** | possible (farm-exemption measures run about 60-76%) | medium |
| FL-A3 | Increase the general homestead exemption (main part; bundled with a non-homestead assessment cap and limits on local spending) | FL 2018 Am. 1 (FL, failed 58.1% under the 60% rule, Trump-2016); TX May 2022 Prop 2 (TX, passed, Trump-2020); TX 2023 Prop 4 (TX, passed 83.4%, Trump-2020); FL 2024 Am. 5, inflation-indexed exemption (FL, passed 66.0%, Trump-2024); PA 2017, local option to exempt up to full value (PA, passed 54.0%, Trump-2016) | R (moderate); N; not coded; not coded; not coded | **cross-cutting** | no | high |
| GA-A1 | Raise the acreage cap for conservation-use (agricultural/timber) preferential assessment | none under the narrow test (GA 2018 Am. 3 dropped: a different program and a different instrument) | — | **no precedent** | possible | medium (see judgment call 2) |
| GA-A2 | Nonpartisan election of probate judges | none under the narrow test (FL 2024 Am. 1, partisan school-board elections, dropped on target) | — | **no precedent** | possible (unverified) | medium |
| GA-A3 | Constitutional authority to dedicate revenue to a nonlapsing 9-1-1 fund | none under the narrow test (GA 2020 Am. 1, general fee dedication, and GA 2016 Am. 4, fireworks tax, dropped on target) | — | **no precedent** | **likely** (GA revenue-dedication amendments passed 81-83%) | medium |
| NC-PHOTOID | Photo ID required for all voters, including absentee/mail | AR 2018 Issue 2, photo ID in person *or absentee* (AR, passed, Trump-2016); AZ Prop 309 (2022, AZ, failed, Biden-2020); NV Q7 (2024, NV, passed, Trump-2024) | R; R; R | **partisan-aligned** | no | high |
| NC-INCTAX35 | Lower the constitutional maximum income-tax rate | NC 2018 cap 10% to 7% (NC, passed 57.4%, Trump-2016); LA 2021 No. 2, maximum rate 6% to 4.75% (LA, passed, Trump-2020) | R; N | **cross-cutting** (via LA 2021) | no | high |
| NC-LEVYLIMIT | Limit the growth of local property-tax levies/revenue | CO Prop HH (2023, CO, failed 40.4%, Biden-2020): a bundle that contains a local property-tax revenue limit | L | **cross-cutting** (only if HH counts; otherwise no precedent) | no | low-medium |

**Counts (primary):** cross-cutting 5 (FL-A1, FL-A2, FL-A3, NC-INCTAX35, NC-LEVYLIMIT); partisan-aligned 1 (NC-PHOTOID); no precedent 3 (GA-A1, GA-A2, GA-A3).

## 2. Per-measure notes

### Florida

**FL-A1: Budget Stabilization Fund cap from 10% to 25%, with required transfers.**
- *Mechanism.* Raises the ceiling on the rainy-day fund and requires annual deposits. The clause allowing withdrawals "for critical state needs" is secondary.
- *Surviving precedents.* SC 2022 Amendments 1 and 2 raise the required size of the General Reserve Fund (5% to 7% of general-fund revenue) and the Capital Reserve Fund (2% to 3%). Both passed ([2022 list](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures); a WebSearch summary of Wikipedia gives 61.89% Yes for Am. 1). This is the same instrument (the size of the budget reserve and the deposits required into it) aimed at the same target. Trump won SC in 2020.
- *Lean: N.* SJR 1106 passed the Senate 43-0 and the House unanimously (amended), and the Senate concurred 40-1 ([Ballotpedia News](https://news.ballotpedia.org/2022/06/17/south-carolina-legislature-refers-two-constitutional-amendments-to-the-2022-ballot-to-increase-general-reserve-and-capital-reserve-funds/)). A neutral measure passing in a Trump state is cross-cutting.
- *Dropped:*
  - LA 2020 Am. 3 (use of the Budget Stabilization Fund for disasters, passed 55.3%) and LA 2023 Am. 4 (use of the Revenue Stabilization Trust Fund for deficits). These are withdrawal rules, which match only FL-A1's secondary clause.
  - LA 2016 Am. 5 (create the Revenue Stabilization Trust Fund for construction and transportation). A capital-savings fund, not a rainy-day reserve.
  - LA 2016 Am. 6 (use restricted funds against deficits). A withdrawal rule.
  - A California rainy-day-fund increase came up in a search, but it is not on the 2024 Wikipedia list. Unconfirmed; I believe it was moved to 2026, which is outside the window.
  - If any of the LA measures were counted, the class could not change, because SC is neutral.
- *Consensus:* not flagged, though bipartisan. SC's result was 62%, and FL requires 60%.

**FL-A2: exempt tangible personal property on agricultural land.**
- *Mechanism.* A property-tax exemption for farm tangible personal property (equipment and goods used in agricultural production).
- *Surviving precedent.* GA 2022 Referendum B (HB 498, 2021) "expands a state-wide exemption from ad valorem taxes for agricultural equipment and certain farm products" to merged family-farm entities and adds dairy and eggs. It passed 76.46% (GA `past_measure_titles.csv` m18). This is the same instrument (an exemption of farm equipment and products), aimed at the same target, in the expanding direction. Biden won GA in 2020.
- *Lean: N (moderate).* HB 498 was authored by Rep. Sam Watson (R) with the Georgia Farm Bureau ([GFB](https://www.gfb.org/special-blog/post/vote-yes-on-referendum-b-in-november-to-support-merged-family-farms)). That page mentions no party position or opposition, and I found no floor votes, so they are **unconfirmed**. No party clearly owned it, so it is coded N.
  - **The class is robust.** An N measure passing in a Biden state is cross-cutting, and so is an R measure passing in a Biden state. Only an L coding (implausible) would make it aligned.
- *Dropped:*
  - GA 2022 Ref. A, timber-producer equipment (passed 59.0%). Timber producers are arguably a different target. If it were counted, it would add a second GA precedent; the class could not change, for the same reason.
  - GA 2024 Ref. A, raising the general business TPP exemption from $7,500 to $20,000. Not agriculture-specific.
  - FL 2016 Am. 4, renewable-energy equipment, and NV medical-equipment sales-tax exemptions. Different targets.
- *Consensus:* possible. Georgia farm-exemption measures ran 59-76%, and FL needs 60%.

**FL-A3: homestead exemption to $150k/$250k, non-homestead cap from 10% to 5%, limits on local property-tax uses.**
- *Main part.* The increased general homestead exemption, which is first in the title and the summary. The local option to exempt up to full value and the inflation adjustment are part of the same instrument.
- *Surviving precedents:*
  - FL 2018 Am. 1 added $25k of exemption on value between $100k and $125k. It failed with 58.06%, short of the 60% required (FL m06). Trump won FL in 2016.
  - TX May 2022 Prop 2 raised the school-tax homestead exemption from $25k to $40k and passed ([2022 list](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures)).
  - TX 2023 Prop 4 raised it from $40k to $100k and also allowed a non-homestead appraisal cap. It passed 83.44% ([2023 list](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures)); it is strikingly close to FL-A3's bundle.
  - FL 2024 Am. 5 indexes the homestead exemption to inflation and passed 66.02% (FL m31).
  - PA 2017 raised the share of homestead value that local taxing authorities may exempt, up to the full value. It passed 53.99% ([2017 list](https://en.wikipedia.org/wiki/2017_United_States_ballot_measures)).
- *Lean:*
  - **TX 2022 Prop 2 (SJR 2, 87th Leg., 3rd C.S.) = N.** All 31 senators of both parties are listed as authors, including Bettencourt (R) and Eckhardt, Whitmire and Zaffirini (D). The House sponsors were Button (R) and Thierry and Walle (D) ([Texas Legislature Online](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=873&Bill=SJR2)). The page gives no party labels; the parties are from my own knowledge. A neutral measure passing in a Trump state is **cross-cutting by itself**.
  - **FL 2018 Am. 1 = R (moderate).** HJR 7105 passed the House 83-35, and Speaker Corcoran called it "a big win"; the Florida Association of Counties lobbied against it ([Historic City News](https://historiccity.com/2017/staugustine/news/increase-in-homestead-exemption-heads-to-the-2018-ballot-68131)). A search snippet (page not opened, **unconfirmed**) says Senate Democratic caucus members were urged to vote no. An R measure failing in a Trump state is also cross-cutting.
  - TX 2023 Prop 4, FL 2024 Am. 5 and PA 2017 were not coded. Two precedents already make the measure cross-cutting.
- *Dropped:*
  - Targeted exemptions: FL 2016 Am. 3 and Am. 5, FL 2020 Am. 6, FL 2022 Am. 3, and the TX surviving-spouse measures. Different targets (same-target principle).
  - "Floating" homestead exemptions that limit assessment increases: GA 2018 Ref. A and GA 2024 Am. 1. This is the assessment-cap instrument, not the exemption amount.
  - Assessment-cap measures: FL 2018 Am. 2 (non-homestead 10% cap made permanent) and FL 2020 Am. 5 (portability). They match only secondary parts of the bundle.
- *Consensus:* no. Local governments opposed it, and the court rewrote the ballot wording.

### Georgia

**GA-A1: conservation-use acreage cap from 2,000 to 4,000 acres.**
- *Mechanism.* Eligibility (the maximum acreage) for the bona fide conservation-use preferential assessment of farm and timber land.
- *Candidate dropped:* GA 2018 Am. 3 (HR 51), which revised the "subclassification... and the prescribed methodology for establishing the value of forest land conservation use property," created a timberland subclass and adjusted assistance grants. It passed 62.18% (GA m07). It works on a different program (Forest Land Protection Act property, not bona fide conservation-use property) and a different instrument (the valuation formula and a subclass, not the eligibility cap), so it fails the narrow test.
- No other state's 2016-24 measure on agricultural use-value eligibility appeared in the sweep. GA 2022 Ref. B (equipment exemption) is a different instrument.
- **Judgment call.** If "preferential assessment of farm/forest land" is read as the mechanism, GA 2018 Am. 3 counts (passed, Trump-2016). Its lean was **not coded**: I found no vote tally for HR 51, and the Georgia Forestry Association supported it. If coded N, the class is cross-cutting; if R, aligned.
- *Consensus:* possible.

**GA-A2: nonpartisan election of all probate judges.**
- *Mechanism.* Whether a particular office (probate judge) is elected on a partisan or nonpartisan ballot.
- *Dropped:*
  - FL 2024 Am. 1, partisan school-board elections, failed 54.90% under the 60% rule (FL m27). It is the same instrument aimed at a different office. Under the same-target principle (an elected sheriff is not an elected assessor), it is dropped.
  - SD 2016 Amendment V, "Establish nonpartisan elections" (a top-two primary for all offices), failed. It is a primary-system change covering all offices.
  - NC 2018, judicial vacancy merit commission. A different mechanism.
  - AL 2016/2020 probate-judge items. These are local or concern terms and retirement, not partisanship.
  - No 2016-24 measure on partisan or nonpartisan *judicial* elections was found.
- **Judgment call.** If FL 2024 Am. 1 counts, it is R: the House passed it "along straight party lines," and the Senate passed it 29-11, with Sen. Stewart "the only Democrat supporting it" ([WJCT](https://news.wjct.org/2023-04-20/partisan-school-board-elections-are-up-for-a-vote-in-2024)). An R measure failing in a Trump-2024 state gives **cross-cutting**. (Its 54.9% was a majority, but the rule codes the result, which was a failure.)
- *Consensus:* possible but unverified. I did not find HR 251's vote.

**GA-A3: nonlapsing Georgia Next Generation 9-1-1 Fund.**
- *Mechanism.* Constitutional authority to dedicate revenue to 911 systems.
- *Dropped:*
  - GA 2020 Am. 1 "authorize[s] the General Assembly to dedicate revenues derived from fees or taxes to the public purpose for which such fees or taxes were intended" (GA m12, passed 81.62%). Same device, but a general target. I could not confirm whether its enabling law covered 911 charges: a search found no fee list ([GPB](https://www.gpb.org/news/2020/10/13/two-constitutional-amendments-and-one-referendum-on-the-georgia-ballot) appeared in search results; not opened).
  - GA 2016 Am. 4 dedicates fireworks excise taxes to "trauma care, firefighter equipping and training, and local public safety purposes" (GA m04, 81.18%). A different revenue source and target.
  - The sweep found no 911 measure anywhere.
- **Judgment call.** If "revenue dedication" is the mechanism, GA 2020 Am. 1 counts, in a Biden-2020 state on the same day. Its lean was not coded, but it was almost certainly N or R, either of which gives **cross-cutting**.
- *Consensus:* **likely flag.** Georgia's revenue-dedication amendments passed 81-83% (2016 Am. 4, 2018 Am. 1, 2020 Am. 1).

### North Carolina

**NC-PHOTOID: photo ID for all voters, not only those voting in person.**
- *Mechanism.* Extends the photo-ID requirement to absentee/mail voters. This follows the narrow file's treatment of CO-A84, where ID for mail ballots was the mechanism and in-person-only photo-ID amendments were dropped.
- *Surviving precedents:*
  - **AR 2018 Issue 2** requires photo ID "to cast non provisional ballots in person or absentee" ([2018 list](https://en.wikipedia.org/wiki/2018_United_States_ballot_measures)). It passed, and Trump won AR in 2016. **R**: the primary sponsor was Rep. Robin Lundstrum (R), Republican Party chairman Doyle Webb backed it, and the Democratic Party of Arkansas platform "opposes intrusive Arkansas voter identification laws" ([Arkansas Democrat-Gazette](https://www.arkansasonline.com/news/2018/oct/28/factions-call-issue-2-stifling-preventi-1/)). A search summary gives House 73-21 and Senate 24-8 (unconfirmed).
  - AZ Prop 309 (R, failed, Biden-2020) and NV Q7 (R, passed, Trump-2024). Both are taken from the narrow file's CO-A84 notes, which have the sources.
- Every precedent is R and followed its state's winner, so the measure is **partisan-aligned**.
- *Robustness.* The in-person-only measures, if counted, are also R and aligned:
  - NC 2018, photo ID in person: passed 55.49%, Trump-2016. It was "referred along party lines; Republicans voted for the amendment and Democrats voted against it" ([Ballotpedia News](https://news.ballotpedia.org/2019/02/25/nc-judge-strikes-down-voter-id-and-income-tax-cap-amendments-based-on-gerrymandered-legislature/)).
  - MO 2016 Am. 6 (passed, Trump) and NE 2022 photo ID (passed, Trump-2020). Their leans are not coded but are presumably R (**unconfirmed**).
  - MI 2022 Prop 2 (L, ID-or-affidavit bundle) passed in Biden-2020 MI and would also be aligned.
- *Dropped:* NC 2024 and FL 2020 citizens-only voting. A different mechanism.

**NC-INCTAX35: constitutional cap on the income-tax rate from 7% to 3.5%.**
- *Surviving precedents:*
  - **NC 2018**, "maximum allowable rate of seven percent" (from 10%): passed 57.35% (NC m03), Trump-2016. **R**: the referral was mostly party-line, with three Senate Democrats joining Republicans and one House Republican and two Senate Republicans voting no ([Ballotpedia News](https://news.ballotpedia.org/2019/02/25/nc-judge-strikes-down-voter-id-and-income-tax-cap-amendments-based-on-gerrymandered-legislature/)). Passing in a Trump state, it is aligned.
  - **LA 2021 No. 2** cut the constitutional maximum individual rate from 6% to 4.75% ([2021 list](https://en.wikipedia.org/wiki/2021_United_States_ballot_measures)). **N**: Gov. Edwards (D) supported it along with Republican leaders, as in the narrow file's CO-P136 notes ([Washington Examiner](https://www.washingtonexaminer.com/politics/403449/edwards-calls-amendment-1-failure-regrettable-touts-amendment-2-passage/), cited there; not re-opened). A neutral measure passing in Trump-2020 LA makes the measure **cross-cutting**.
- *Dropped:*
  - CO Props 116 and 121 (statutory rate cuts, not constitutional caps).
  - IL 2020 Fair Tax (flat versus graduated structure).
  - CA Prop 55, MA 2022 and similar surtaxes.
- **Judgment call.** TX 2019 Prop 4, a constitutional ban on a personal income tax ("a cap at zero"), may be the same mechanism. It passed in Trump-2016 TX, and its lean was not coded (probably R). The class cannot change, because of LA.

**NC-LEVYLIMIT: require the legislature to limit local property-tax levy increases.**
- *Mechanism.* A cap on the growth of local property-tax levies/revenue.
- *Only candidate:* **CO Prop HH (Nov 2023)**, a bundle that would "reduce property tax rates; allow the state to retain... revenues... under TABOR... and create a limit on local government property tax revenue" ([2023 list](https://en.wikipedia.org/wiki/2023_United_States_ballot_measures)). It failed (Wikipedia gives 40.36% Yes), and Biden won CO in 2020.
  - Under the prereg's bundle rule, a bundled precedent counts if it contains the same mechanism. HH's local limit is in SB23-303, whose summary describes "a limit... equal to inflation above the property tax revenue from the prior property tax year" for local governments other than home-rule governments and school districts ([CO Legislature](https://leg.colorado.gov/bills/sb23-303)).
  - **L**: HH was "generally supported by Democrats in the legislature, while being opposed by Republicans" ([Wikipedia](https://en.wikipedia.org/wiki/2023_Colorado_Proposition_HH)). The prime sponsors were Fenberg, Hansen, deGruy Kennedy and Weissman; the Senate vote was 21-14 and the House vote 39-7 with 19 other ([CO Legislature](https://leg.colorado.gov/bills/sb23-303); the parties are from my knowledge).
  - An L measure failing in a Biden state gives **cross-cutting**.
- *Dropped:*
  - ND 2024 Measure 4 (abolish property taxes). A different instrument.
  - Assessment caps: FL 2018 Am. 2, TX 2023 Prop 4's appraisal cap, CO 2021 Prop 120's assessment-rate cut. They limit assessed value, not the levy.
  - TX 2021 Prop 8 (bonds against property-tax revenue increases). Different.
- **Judgment call.** HH's main part was TABOR retention and assessment-rate cuts, not the local levy limit, and voters likely judged it on those. If the author requires the precedent's *main* part to match, the measure has **no precedent**.

## 3. Judgment calls most likely to change a class

1. **NC-LEVYLIMIT: does CO Prop HH count?** It counts under the prereg's bundle rule, because it contains a local property-tax revenue limit (cross-cutting). If the precedent's main part must match, there is no precedent.
2. **GA-A1: is GA 2018 Am. 3 (forest-land conservation-use valuation) the same mechanism as the conservation-use acreage cap?** If not, there is no precedent (primary). If so, the class depends on an uncoded lean (N gives cross-cutting, R gives aligned).
3. **GA-A3: dedicating revenue to 911 versus Georgia's general revenue-dedication authority (2020 Am. 1).** No precedent under the narrow target; cross-cutting if the general device counts. It is also the clearest consensus flag.
4. **GA-A2: is partisan versus nonpartisan election of one office (FL 2024 school boards) the same as for probate judges?** No precedent under the same-target principle; cross-cutting if it counts (R, failed in a Trump state).
5. **NC-PHOTOID: mail-ID versus in-person-ID precedents.** These do not change the class (aligned either way), but the reading should match CO-A84.
6. **Unconfirmed items:** the GA HB 498 floor votes (FL-A2; the class is robust); the FL 2018 Senate Democratic opposition; the AR HJR 1016 tallies; the leans of MO 2016 Am. 6, NE 2022, TX 2019 Prop 4, TX 2023 Prop 4, FL 2024 Am. 5 and PA 2017; and party labels taken from my knowledge (TX SJR 2 authors, CO SB23-303 sponsors). None of them changes a primary class.
