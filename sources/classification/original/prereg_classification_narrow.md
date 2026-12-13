# Cross-cutting reclassification under the fixed rules (narrow topic, symmetric, lean by content/backers)

**Proposal prepared by Claude (AI). Every classification, lean code and match is for the author to accept, change or reject.** Prepared Oct 16, 2026.

## How the narrow test was applied

- **Working principle.** A precedent is "same topic" only if it uses the same policy instrument **on the same target**. This follows the author's own example: pretrial and post-conviction bail are different. So the following were treated as different:
  - an elected sheriff vs. an elected assessor;
  - a governor term limit vs. term limits on other statewide officers;
  - a senior exemption vs. a first-responder exemption;
  - a species-specific hunting ban vs. a constitutional right to hunt.
- **Bundles.** A 2026 measure is classified by its main part. A bundled *precedent* counts if it contains the same mechanism (flagged where this matters: NV Q7, ND Measure 1, LA 2021 No. 2).
- **Same test for B2 matches.** The same test was applied to every match, and all the CSVs were re-scanned for a replacement.
- **Presidential winner.** "State won" uses the winner lists in `docs/prereg_classification_proposal.md`, carried over, not re-opened.
- **Sources.** Ballotpedia was not used.
  - A keyword sweep read the full text of the Wikipedia pages [2016](https://en.wikipedia.org/wiki/2016_United_States_ballot_measures) through [2024](https://en.wikipedia.org/wiki/2024_United_States_ballot_measures) (`https://en.wikipedia.org/wiki/YYYY_United_States_ballot_measures`) for each mechanism below. "None found" means none on those pages.
  - The 2022 page shows only Passed/Failed.

## 1. Summary table

L/R/N = liberal / conservative / neutral lean. "Changed?" compares against the earlier proposal's symmetric-reading column. "B2" = the earlier proposed in-state match.

| measure_id | surviving precedents (year, state, result, state winner) | lean | class | changed? | B2 match |
|---|---|---|---|---|---|
| CO-A81 | OR Measure 105 repeal sanctuary law (2018, OR, failed, Clinton) | R | partisan-aligned | no | m25 **fail**; none |
| CO-A82 | WA I-2066 protect natural gas (2024, WA, passed, Harris) | R | cross-cutting | no | m22 **fail**; none |
| CO-A83 | Right-to-hunt amendments: FL Am. 2 (2024, passed, Trump); IN PQ1 & KS Am. 1 (2016), NC (2018), UT Am. E (2020), all passed in Trump states. Prop 127 dropped. | FL = N; others not individually coded | cross-cutting (via FL, neutral) | class same; reason changed (was "only if Prop 127 counts") | m59 **fail**; none |
| CO-A84 | AZ Prop 309 (2022, AZ, failed, Biden-2020); NV Q7 (2024, NV, passed, Trump). In-person photo-ID amendments dropped. | R; R | partisan-aligned | no | m25 **fail**; none |
| CO-A85 | CO Prop GG, tax table in ballot titles (2022, CO, passed, Biden) | L | partisan-aligned | **yes** (was no precedent) | m49 pass |
| CO-A86 | none (main part = limits on modifying a final congressional map; no 2016–24 mid-decade measure) | — | **no precedent** | **yes** (was cross-cutting) | m17 **fail**; none |
| CO-A87 | IL graduated income tax (2020, IL, failed, Biden); CO Am. 73 (2018, CO, failed, Clinton) | L; L | cross-cutting | no | m10 pass |
| CO-PNN | CO Prop CC, keep revenue above TABOR cap (2019, CO, failed, Clinton-2016) | L | cross-cutting | no | m23 pass |
| CO-P132 | CA Prop 36, drug penalties + treatment-mandated felony (2024, CA, passed, Harris); OK SQ 780, possession reclassified (2016, OK, passed, Trump); OR M110 (2020, OR, passed, Biden) | R; not coded; L | cross-cutting (via CA 36) | no | m60 **fail**; none |
| CO-P133 | AZ Prop 313, life sentence for child sex trafficking (2024, AZ, passed, Trump) | R | partisan-aligned | no | m60 **fail**; none |
| CO-P134 | none | — | no precedent | no | m57 **fail**; none |
| CO-P135 | none | — | no precedent | no | m57 **fail**; none |
| CO-P136 | LA 2021 No. 2, lower max income-tax rate (LA, passed, Trump-2020); CO Prop 116 (2020) and 121 (2022), rate cuts (CO, passed, Biden); NC 2018 income-tax cap (passed, Trump) | N; N, N; not coded | cross-cutting (via LA 2021) | no | m42 pass |
| CO-P137 | GA Am. 1 (2018, GA, passed, Trump-2016); TX Prop 5 (2019, TX, passed, Trump-2016): both dedicate sporting-goods sales tax to conservation | N; N (vote unconfirmed) | cross-cutting | no | m64 **fail** (close); none |
| MO-A3 | MO Am. 3 abortion rights (2024, MO, passed, Trump); KS Value Them Both (Aug 2022, KS, failed, Trump-2020) | L; R | cross-cutting | no | m26 pass |
| MO-A6 | **Primary:** AZ Prop 128, legislature may amend voter-approved measures (2022, AZ, failed, Biden-2020). **Alternative** (initiative vote thresholds): OH Issue 1 (Aug 2023, OH, failed, Trump); AZ Prop 132 (2022, AZ, passed, Biden) | R; (R, R) | **partisan-aligned** (primary); cross-cutting (alternative) | **yes** (was cross-cutting) under primary | m33 **fail** under primary (pass under alternative); none |
| MO-A7 | none (endowment ≠ eliminate taxes; ND M4 and TX Prop 4 dropped) | — | **no precedent** | **yes** (was cross-cutting) | m34 **fail**; none |
| MO-A8 | UT Am. C, elected sheriffs (2024, UT, passed, Trump); KS Am. 2, elected sheriffs + removal limits (2022, KS, passed, Trump-2020) | N; R | cross-cutting (via UT C) | **yes** (was aligned if R-coded) | m32 **fail**; none |
| MO-PA | none (no 2016–24 referendum on a legislature-drawn map) | — | **no precedent** | **yes** (was cross-cutting) | m17 **fail**; none |
| LA-CA1 | VA Q2, surviving spouse may move and keep exemption (2018, VA, passed, Clinton). FL Am. 6 (2020) dropped. | N | **partisan-aligned** | **yes** (was cross-cutting) | m33 **fail**; none |
| LA-CA2 | LA 2022 No. 5, near-identical (LA, failed, Trump-2020) | N | partisan-aligned | no | m36 pass |
| LA-CA3 | none (only pretrial-bail measures exist) | — | **no precedent** | **yes** (was cross-cutting) | m58 **fail**; none |
| LA-CA4 | ND Constitutional Measure 1, governor two-term limit + legislators (2022, ND, passed, Trump-2020). MO Am. 1 (2020, other officers) dropped. | N | cross-cutting | no | m10 **fail**; none |
| LA-CA5 | LA 2023 No. 3, nonrecurring revenue to pension UAL (Oct 2023, LA, passed, Trump-2020) | N | cross-cutting | no | m45 pass |
| LA-CA6 | FL Am. 5, local-option senior homestead exemption (2016, FL, passed, Trump) | N | cross-cutting | no | m25 **fail**; none (m49 also fails) |
| LA-CA7 | none | — | no precedent | no | m35 **fail**; none |
| LA-CA8 | none | — | no precedent | no | m43 **fail**; none |
| LA-CA9 | LA 2020 No. 6, identical (LA, passed, Trump) | N | cross-cutting | no | m25 pass |
| LA-CA10 | none (LA 2023 No. 4 removes an exemption; different mechanism) | — | no precedent | no | m46 **fail**; none (m19 also fails) |
| VA-Q1 | MO Am. 3 (2024, passed, Trump); MT CI-128 (2024, passed, Trump); KS 2022 (failed, Trump) | L; L; R | cross-cutting | no | none in file |
| VA-Q2 | CA Prop 3, CO Am. J, HI Am. 1 (2024); NV Q2 (2020): all passed in Dem states | L | partisan-aligned | no | none in file |
| VA-Q3 | FL Am. 4 (2018, FL, passed, Trump); CA Prop 17 (2020, CA, passed, Biden) | L; L | cross-cutting (via FL) | no | none in file |

## 2. Counts (primary proposal)

- **Cross-cutting: 15.** CO-A82, A83, A87, PNN, P132, P136, P137; MO-A3, A8; LA-CA4, CA5, CA6, CA9; VA-Q1, Q3.
- **Partisan-aligned: 8.** CO-A81, A84, A85, P133; MO-A6; LA-CA1, CA2; VA-Q2.
- **No precedent: 9.** CO-A86, P134, P135; MO-A7, PA; LA-CA3, CA7, CA8, CA10.
- **Sensitivity:**
  - If MO-A6 uses the alternative reading: 16 / 7 / 9.
  - If CO-A86 is read as "commission process": cross-cutting via MI Proposal 2 (2018), giving 16 / 8 / 8.
- **For comparison, the earlier symmetric reading:** 20 / 6 / 6.

**Class changed (8):**
- CO-A85: no precedent → aligned.
- CO-A86: cross-cutting → no precedent.
- MO-A6: cross-cutting → aligned (primary reading).
- MO-A7: cross-cutting → no precedent.
- MO-A8: aligned (R-coded) → cross-cutting.
- MO-PA: cross-cutting → no precedent.
- LA-CA1: cross-cutting → aligned.
- LA-CA3: cross-cutting → no precedent.
- CO-A83 keeps its class, but the deciding precedent is now FL Amendment 2 (2024), not Prop 127.

## 3. Notes on changed or close cases (with lean evidence)

**CO-A81: OR Measure 105 = R.**
- The pro-105 group was Oregonians for Immigration Reform.
- The Republican nominee, Knute Buehler, said he was "voting for Measure 105". Democratic Gov. Kate Brown opposed it.
- Source: [OPB](https://www.opb.org/news/article/knute-buehler-repeal-oregon-sanctuary-law/).
- AZ Prop 314 (a state crime of illegal entry) is a different mechanism from DHS notification, so it is dropped. No other cooperation or notification measure was found.

**CO-A82: WA I-2066 = R.**
- KUOW describes it as "backed by Republicans and the group Let's Go Washington" ([KUOW](https://www.kuow.org/politics/2024-11-08/yes-wins-washington-s-natural-gas-initiative-but-court-challenges-could-be-next)).
- Registered opponents included the 45th District Democrats ([Wikipedia](https://en.wikipedia.org/wiki/2024_Washington_Initiative_2066)).
- The law it targeted, HB 1589, passed 27–22 in the Senate and 50–45 in the House ([WA Legislature](https://app.leg.wa.gov/billsummary?BillNumber=1589&Year=2023)).
- Same mechanism (protecting consumer access to gas service). It passed 51.71% in a Harris state.
- Note: the WA Supreme Court voided I-2066 on Sep 17, 2026, per Wikipedia. That does not change the 2024 vote.

**CO-A83: Prop 127 dropped; class still cross-cutting.**
- Prop 127 is a species-specific statutory ban, not a right-to-hunt guarantee, so it fails the test. The B2 match m59 fails for the same reason.
- FL Amendment 2 (2024) = N. It passed the FL House 116–0 and the Senate 38–1 ([Wikipedia](https://en.wikipedia.org/wiki/2024_Florida_Amendment_2)).
- A neutral measure passing in a Trump state is cross-cutting. One neutral precedent is enough, so the leans of IN/KS/NC/UT were not coded.
- NC 2018 may be R: a search snippet reported Democratic leaders calling it a GOP ploy. That page was not opened, so it is unconfirmed.

**CO-A84: in-person photo ID dropped.**
- AZ Prop 309 = R.
  - It required a date of birth plus an ID number on the early-ballot affidavit.
  - "The GOP-dominated Legislature put the measure on the ballot"; Democrats argued it would lead to rejected ballots ([AP via CFJC](https://cfjctoday.com/?p=926364); [KNAU](https://www.knau.org/knau-and-arizona-news/2022-11-17/arizona-voters-reject-effort-to-enact-stricter-voter-id-law)).
- NV Q7 = R.
  - It requires the last four digits of a driver's license or SSN for mail ballots, which is the same mechanism (its main part is in-person photo ID; judgment call).
  - Endorsed by Trump and Gov. Lombardo (R); opposed by the ACLU and PLAN ([Wikipedia](https://en.wikipedia.org/wiki/2024_Nevada_Question_7)).
- Both results follow partisanship, so the measure is aligned.

**CO-A85: Prop GG now counts (close call).**
- A85 sets the language of ballot questions and bars statutes that require conflicting language. GG is exactly such a statutory rule on ballot-title content, so it is the same mechanism, opposite direction. The same reasoning keeps m49 as the B2 match.
- GG = L. A search summary attributes these details to the Colorado Sun and Bell Policy: Democrats introduced it as SB 22-222; it passed 20–15 and 40–22; Republicans universally opposed it. The Colorado Sun page returned HTTP 429 when I tried to open it, so treat these as **unconfirmed** until opened.
- A Democratic measure passing in a Democratic state is aligned.
- CO Amendment W (2018, judicial-retention ballot format) is a different mechanism.

**CO-A86: no precedent (close call).**
- The new content is the limit on modifying a final map, which in practice is anti-mid-decade redistricting. The sweep found no 2016–24 measure on mid-decade changes. CA Prop 50 (2025) falls outside the window.
- If the "re-enacting the current [commission] process" clause is treated as the main part:
  - MI Proposal 2 (2018) passed 61.28% in a Trump-2016 state ([Wikipedia](https://en.wikipedia.org/wiki/2018_Michigan_Proposal_2); its proponents argued the districts favored Republicans; party positions were not stated, so a lean of L is unconfirmed), and the class becomes cross-cutting.
  - m17 (Amendment Y) would then pass as the B2 match.

**CO-A87: L, obvious.**
- Gov. Pritzker (D) gave $56.5M. GOP chair Schneider and minority leaders Brady and Durkin opposed it ([Wikipedia](https://en.wikipedia.org/wiki/Illinois_Fair_Tax)).

**CO-PNN: CC = L.**
- "Sent to the ballot by the Democrat-led Legislature"; opponents included Republicans ([KUNC](https://www.kunc.org/post/coloradans-voting-taxes-legalizing-sports-betting)).
- Same mechanism: a voter-approved change to the TABOR spending limit to fund schools.

**CO-P132: CA Prop 36 = R.**
- The CA Republican Party supported it. Gov. Newsom and Senate leader McGuire opposed it. Its "treatment-mandated felony" mirrors P132 ([Wikipedia](https://en.wikipedia.org/wiki/2024_California_Proposition_36)).
- B2 match m60 (Prop 128) fails: it changes parole eligibility for violent crimes, not drug-penalty classes. m43 (natural medicine access) also fails.

**CO-P133: AZ Prop 313 = R.**
- Every listed sponsor of SCR 1021 is a Republican legislator ([azleg](https://www.azleg.gov/legtext/56leg/2R/bills/SCR1021P.htm)). Sen. Bolick (R) and Rep. Bliss (R) were the sponsors.
- It passed the Senate 20–8 and the House 31–27 ([Ballotpedia News](https://news.ballotpedia.org/2024/03/20/arizona-voters-to-decide-on-ballot-measure-to-guarantee-life-imprisonment-for-child-sex-trafficking/)). The page gives no party breakdown; a 31-seat GOP House majority is my unverified memory.
- An R measure passing in a Trump state is aligned. CO Prop 128 is a different mechanism, so m60 fails as a match too.

**CO-P136: lean evidence.**
- LA 2021 No. 2 = N. Gov. Edwards (D) "openly supported Amendments 1 and 2 along with Republican legislative leaders" ([Washington Examiner](https://www.washingtonexaminer.com/politics/403449/edwards-calls-amendment-1-failure-regrettable-touts-amendment-2-passage/)). A neutral measure passing in a Trump state is cross-cutting.
- CO Prop 121 = N. It was pushed by the Independence Institute and Sen. Sonnenberg (R), and Gov. Polis (D) endorsed it ([Complete Colorado](https://pagetwo.completecolorado.com/2022/10/16/proposition-121-lowers-colorados-income-tax-rate-governor-polis-says-he-supports-the-measure/)).
- Prop 116: a search summary says Polis endorsed it too, but the page was not opened, so this is unconfirmed. If 116 or 121 were coded R, the measure would be cross-cutting anyway.

**CO-P137: GA Amendment 1 = N.**
- "HB 332 passed with only 1 nay vote in the House and no nay votes in the Senate" ([GA Wildlife Federation](https://gwf.org/?p=2960)).
- The TX Prop 5 vote count is unconfirmed.
- B2 match m64 (Prop JJ, keep sports-betting revenue for water) fails under the same-target principle: different revenue source, though the same TABOR-retention device. This is a close call. If the mechanism is read as "TABOR retention for conservation", it passes.

**MO-A6: primary = aligned (main judgment call).**
- The official short title and the fair-ballot "yes" language lead with the 80% requirement for the legislature to change voter-approved initiatives.
- The only same-mechanism precedent is AZ Prop 128 (2022), which failed. It was R: sponsored by Sen. Leach (R) and passed "on party-line votes" ([Cronkite News](https://cronkitenews.azpbs.org/2022/10/25/prop-128-would-give-lawmakers-more-power-to-amend-voter-initiatives/); result from the [2022 list](https://en.wikipedia.org/wiki/2022_United_States_ballot_measures)).
- An R measure failing in a Biden state is aligned.
- **Alternative reading.** A6 also "preserve[s] existing majority vote and signature requirements". On that reading, threshold measures count.
  - OH Issue 1 (Aug 2023) = R: "supported by the Republican Party of Ohio", with all Democrats voting no ([Wikipedia](https://en.wikipedia.org/wiki/August_2023_Ohio_Issue_1)). It failed in a Trump state, which is cross-cutting.
  - AZ Prop 132 (2022, passed in a Biden state) would also qualify if coded R (not coded).
- B2 match m33 (a concurrent-majority requirement) passes only under the alternative.

**MO-A7: no precedent.**
- Per the author's rule. The sweep found no endowment-to-replace-taxes measure. m34 (income-tax phase-out) fails.

**MO-A8: UT Amendment C = N.**
- HJR 10 passed 72–0 and 26–0 ([Utah Legislature](https://le.utah.gov/~2023/bills/static/HJR010.html)).
- KS Amendment 2 = R (moderate evidence):
  - It passed the House 97–24 and the Senate 36–2 ([KS Legislature](https://kslegislature.gov/li_2022/b2021_22/measures/hcr5022/); nay lists [House](https://kslegislature.gov/li_2022/b2021_22/measures/vote_view/je_20220223105621_197681/), [Senate](https://kslegislature.gov/li_2022/b2021_22/measures/vote_view/je_20220324021902_648490/)). The pages show no party labels; that the nays were Democrats is unverified memory.
  - Gov. Kelly (D) opposed both 2022 amendments; R nominee Schmidt supported both ([Lawrence Times](https://lawrencekstimes.com/2022/11/08/ks-amendments-2022/)).
- UT C (neutral, passed in a Trump state) makes the measure cross-cutting.
- B2 match m32 (elected *assessor*) fails: a different office. m28 also fails.

**MO-PA: no precedent.**
- Per the author's rule; the sweep found no map referendum in 2016–24. m17 (2020 Amendment 3, changes to state-legislative redistricting) fails. VA m08 (2026) is in another state and outside the window.

**LA-CA1: aligned.**
- FL Amendment 6 (2020) transfers a discount *to* the spouse, not to a new property, so it fails.
- VA Q2 (2018) is the exact mechanism. It is N: HJ 6 passed the House 99–0 (from a search summary of LegiScan/Plural; page not opened, so **unconfirmed**; no plausible R coding).
- A neutral measure passing in a Clinton state is aligned.
- Other portability measures (FL Am. 5 2020, Save Our Homes; CA Prop 19 2020) target general homesteads, not veteran spouses, so they fail. Counting them would make CA1 cross-cutting via FL (Trump), which is a judgment call.
- B2 match m33 (expands exemption amounts for disabled veterans) fails.

**LA-CA2:**
- LA 2022 No. 5 (SB 154, 2021) = N. Votes: 37–0 and 94–3; conference report 38–0 and 103–0 ([LA Legislature](https://legis.la.gov/legis/BillInfo.aspx?s=21RS&b=SB154&sbi=y)).

**LA-CA3:**
- The sweep found no post-conviction bail measure. Pretrial measures (OH Issue 1 2022, AL Am. 1 2022, CO Am. I 2024, WI 2023, NM 2016) are dropped.

**LA-CA4: ND Measure 1 = N.**
- Gov. Burgum (R) backed it. Senate Majority Leader Wardner (R), several R statewide officials and "lawmakers from both parties" opposed it ([Grand Forks Herald](https://www.grandforksherald.com/news/north-dakota/north-dakota-state-government-term-limits-election-2022); [KFYR](https://www.kfyrtv.com/2022/11/09/measure-1-projected-pass-term-limits-will-go-into-effect-2023)).
- Its main part may be the legislative limits, but it contains the governor limit (judgment call).

**LA-CA5:**
- LA 2023 No. 3 (HB 47) = N. Final votes 103–0 and 37–2 ([LA Legislature](https://legis.la.gov/legis/BillInfo.aspx?s=23RS&b=HB47&sbi=y)).

**LA-CA6:**
- FL HJR 275 (2016 Amendment 5) = N. Votes 113–0 and 39–0. It is a local option ("county or municipality may use") ([FL Senate](https://www.flsenate.gov/Session/Bill/2016/275)).
- It is the same instrument, a local-option senior homestead exemption. It changes how just value is set rather than creating a new exemption, so this is a close call.
- B2 match m25 (an assessment freeze) fails. m49 (first responders) fails on target.

**LA-CA9:**
- LA 2020 No. 6 (HB 525) = N. Votes 96–0 and 31–3 ([LA Legislature](https://legis.la.gov/legis/BillInfo.aspx?s=20RS&b=HB525&sbi=y)).

**VA-Q1 and MO-A3: obvious.**
- KS Value Them Both = R: party-line referral; Gov. Kelly (D) opposed ([Wikipedia](https://en.wikipedia.org/wiki/2022_Kansas_Value_Them_Both_Amendment)).
- MO Amendment 3 (2024) = L.

**VA-Q3: FL Amendment 4 (2018) = L.**
- Backed by Crist, Gillum and Graham (D); opposed by DeSantis, Putnam and Corcoran (R) ([Wikipedia](https://en.wikipedia.org/wiki/2018_Florida_Amendment_4)).
- It restores rights at the end of the full sentence, while Q3 restores them on release. I count it as the same mechanism (close call). Without it, only CA Prop 17 (L, passed in a Biden state) remains, and the class becomes aligned.

**No precedent confirmed by the sweep** (pages listed above): CO-P134/P135 (trans sports, minors' surgery), LA-CA7 (lead lines), LA-CA8 (foreign-adversary expropriation; FL Am. 11 2018, a repeal of the alien land law, is a different mechanism), LA-CA10 (rehabilitated blight; NE 2020 TIF and TX 2021 bonds are different).

## 4. Remaining judgment calls

1. **MO-A6 main part.** The 80% legislative-amendment rule (primary → aligned) vs. initiative thresholds and signature rules (→ cross-cutting). This also decides whether B2 match m33 passes.
2. **CO-A86 main part.** Mid-decade map limits (→ no precedent; m17 fails) vs. the commission process (→ cross-cutting via MI 2018; m17 passes).
3. **VA-Q3.** Is restoration on completion of sentence (FL 2018) the same as restoration on release? If not, aligned.
4. **CO-A85.** Does Prop GG (a ballot-title content rule) count? If not, no precedent, and m49 fails.
5. **LA-CA1.** Do general homestead-portability measures (FL Am. 5 2020, CA Prop 19) count? If yes, cross-cutting.
6. **LA-CA4.** ND Measure 1 counts through its governor component (its main part may be the legislative limits).
7. **LA-CA6.** FL 2016 Amendment 5 changes valuation for the senior exemption rather than adding an exemption.
8. **CO-P137 B2.** Prop JJ: same TABOR-retention device, different revenue source (currently marked fail).
9. **NV Q7 as a precedent for CO-A84.** It is a bundle whose main part is in-person photo ID. The class is the same either way (AZ 309 also gives aligned).
10. **Same-target principle.** Sheriff ≠ assessor, governor ≠ other officers, seniors ≠ first responders. Loosening it would revive m32 (MO-A8), MO 2020 Am. 1 (LA-CA4, no class change) and m49 (LA-CA6).
11. **Unconfirmed items:**
    - GG's legislative vote and party split (Colorado Sun page returned HTTP 429);
    - Prop 116 endorsement;
    - the TX Prop 5 vote;
    - the VA 2018 HJ 6 vote;
    - the party of the KS nay voters and the AZ House majority size (my memory).
    None of these flips a class unless GG proves non-partisan (it stays aligned either way).
12. **The B2 "none" rate.** 21 of 29 proposed in-state matches fail the narrow test, with no in-state replacement in any case. The author may want a fallback rule (e.g., no B2 baseline for those measures) before results exist.

## 5. Source spot-check by the main Claude session (Oct 16)

- **AZ Prop 313 (SCR 1021):** opened [azleg.gov](https://www.azleg.gov/legtext/56leg/2R/bills/SCR1021P.htm). It lists 16 senators and 30 representatives as sponsors, including Bolick, Kavanagh, Petersen and Toma, and the text matches (natural life for sex trafficking of a minor). The page gives no party labels; that every listed sponsor is Republican comes from Claude's knowledge, not from the page.
- **UT Amendment C (HJR 10):** opened [le.utah.gov](https://le.utah.gov/~2023/bills/static/HJR010.html). House 72–0 and Senate 26–0, sponsors Rep. Wilson and Sen. Adams. Confirmed.
- **CO Prop GG (SB22-222):** opened [leg.colorado.gov](https://leg.colorado.gov/bills/sb22-222). Prime sponsors Moreno, Pettersen, deGruy Kennedy and Weissman; Senate 20–15, House 40–22. This confirms the bill and the vote counts. The page gives no party labels: that the sponsors are Democrats comes from Claude's knowledge, and the vote counts are close to the 2022 party split. That Republicans "universally" opposed it remains unconfirmed.
- **VA 2018 Question 2 (HJ 6):** the LIS page did not render. A web-search summary (LegiScan) reports the House agreed 99–0 on Feb 8, 2018; no Senate count was found. Treated as neutral; the page was not opened.
