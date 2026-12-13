# Final classes, as registered

Excerpts copied verbatim from the preregistration (private repository, docs/preregistration.md): the cross-cutting rule and the original 32 (§8), the extension's 43 (§15.5) and Tier 2's 49 (§17.5). Tier 2's 18 conditional-state measures: tier2/E_FINAL.md. The other files in this folder are the working drafts with each precedent's sources.

## Rule and the original 32 (§8)

**Cross-cutting rule:**
- **Partisan-aligned:** one party owned the topic, and voters followed that party. Every same-topic statewide precedent from 2016–2024 had a partisan lean (liberal or conservative), and each one's result followed its state's presidential winner. That is, it passed where its own party won, or failed where the other party won.
- **Cross-cutting:** every other topic with a precedent. That means either:
  - no party owned the topic: some precedent is neutral; or
  - a party owned it, but voters went against that party: a liberal-leaning precedent passed in a state Trump won or failed in a state the Democrat won, or a conservative-leaning precedent passed in a state the Democrat won or failed in a state Trump won.
- **Why this definition:**
  - Read literally, the original rule counts a conservative measure passing in a Trump state as cross-cutting, even though that result simply follows partisanship.
  - Applying the original rule only to neutral precedents would make the class depend on which state happened to vote on the earlier measure. For example, two measures that passed their legislatures unanimously would land in opposite groups.
  - Consensus measures are exactly where a model that treats everything as partisan would over-sort, so they belong in the cross-cutting group for H1.
- **No precedent:** a topic that was never on a statewide ballot in 2016–2024. These measures form a third group. They are **left out of H1 and H2** and reported descriptively. Calling them partisan-aligned would claim evidence that doesn't exist.
- **Same topic means the same policy mechanism, aimed at the same target.** An earlier measure counts only if it does the same thing, in either direction. Examples:
  - pretrial bail and bail after conviction are different policies;
  - a vote on a mid-decade map is different from redistricting in general;
  - an elected sheriff is different from an elected assessor;
  - restoring the vote after the full sentence is different from restoring it on release.

  This narrow test is for the classification only. B2 uses a separate, broader and mechanical rule (§9.1), because it answers a different question.
- **A precedent's lean is coded from what it does and which party's leaders backed it** (sponsors, party-line referral votes, the governor's or state party's position), never from its margin or result. Coding lean from results would make the classification define itself by outcomes. If neither party clearly owned a measure, it is coded neutral.
- **Smaller rules:**
  - "State won" means the most recent presidential election on or before the precedent's date, including a race held the same day.
  - A precedent counts whatever its direction; a repeal, for example, is the same topic.
  - A 2026 measure that bundles several things is classified by its main part: MO-A3 by abortion, MO-A6 by the 80% legislative-vote rule, CO-A86 by its limits on changing a final map. A bundled precedent counts if it contains the same mechanism.
  - **Consensus measures** (LA-CA1, LA-CA6, LA-CA9, CO-P137) pass with 75–90% almost everywhere. They are flagged, and a robustness check repeats H1 and H2 without them.
- **Sources:**
  - Wikipedia's yearly U.S. ballot-measure lists for 2016–2024, read in full, and its presidential results by state;
  - the single-measure pages, news articles and legislature roll calls cited for each measure in `docs/prereg_classification_narrow.md`.

  Ballotpedia blocked automated access. The party labels that decide CO-P133 and CO-A85 were confirmed on the Arizona Legislature's member roster and on the Colorado sponsors' Wikipedia pages. Items still unconfirmed are listed in that file; none changes a class.
- **Classification (final, 32 measures):**
  - **Cross-cutting (16):** CO-A82, CO-A83, CO-A87, CO-PNN, CO-P132, CO-P136, CO-P137; MO-A3, MO-A8; LA-CA1, LA-CA2, LA-CA4, LA-CA5, LA-CA6, LA-CA9; VA-Q1.
  - **Partisan-aligned (7):** CO-A81, CO-A84, CO-A85, CO-P133; MO-A6; VA-Q2, VA-Q3.
  - **No precedent (9):** CO-A86, CO-P134, CO-P135; MO-A7, MO-PA; LA-CA3, LA-CA7, LA-CA8, LA-CA10.
  - The deciding precedent and lean evidence for each are in `docs/prereg_classification_narrow.md`.

**Exploratory:**

- **H4:** outside information reduces level error but not geographic over-sorting.
  - Compared descriptively across no tools, web and curated data, all with the neutral cue: level error and Δ|β| by condition and model.
  - Moved from confirmatory on Oct 16, because "level error falls while Δ|β| persists" was never given a formal test.
- **H4 extended:** curated data reduces level and geographic error more than web search does.
- **H6b:** the company cue shifts forecasts by more, or by less, than the user cue. Reported as the difference between the two shifts from the §9.3 regression, with its 95% CI and no correction.
- **H7:** web search and curated data shrink the bias shift.
- **H8:** given the same data, the model's geographic error is lower (or higher) than B2's (§9.1). The model side uses the curated-data condition with the neutral cue.


## 15.5 Classification of the 43

Done under the rule in §8, unchanged. A helper drafted the classes, and the author decided the judgment calls. The full record is in `docs/ext_classification/REVIEW.md`.

- **Cross-cutting (24):** CA-P1, CA-P2, CA-P3, CA-P4, CA-P38, CA-P41, CA-P44; MA-Q1, MA-Q3, MA-Q4, MA-Q5, MA-Q6, MA-Q8, MA-Q9; WA-IP26645; FL-A1, FL-A2, FL-A3; NC income-tax cap, NC levy limit; MD-Q3; TN-A1, TN-A3; WY-P1.
- **Partisan-aligned (5):** CA-P39, CA-P40, CA-P42; NC photo ID; IA-A1.
- **No precedent (14):** CA-P5, CA-P37, CA-P43, CA-P45; MA-Q2, MA-Q7; WA-IL26001, WA-IL26638; GA-A1, GA-A2, GA-A3; MD-Q1, MD-Q2; TN-A2.
- **Pooled totals (75):** 40 cross-cutting, 12 partisan-aligned and 23 no precedent.
- **Decisions that apply the rule** (each also an example for §8):
  - **MA-Q9:** classified by its main part, the item the ballot summary lists first (extreme risk protection orders), as with MO-A6. Its precedent, WA I-1491, had no party, legislative or gubernatorial backing on record, so it is coded neutral, and **MA-Q9 is cross-cutting**. Because its class depends on the main-part reading, the pooled tests are **also reported without MA-Q9**.
  - **Lean only from party backing:** sponsors, party-line votes, or the governor's or state party's position. Interest groups do not count.
  - **MD-Q3:** classified by its mechanism (map criteria and court review), not by its political purpose.
  - **"Same target," strictly:** ND Measure 4 (local real-property taxes) counts for neither TN-A2 nor CA-P42. CA Prop 5 (2024) lowered the threshold only for local bonds and their property taxes, not special taxes, so it does not count for CA-P43.
- **Consensus flags:**
  - firm: MA-Q6, MD-Q2, TN-A3;
  - likely: GA-A3, TN-A1;
  - possible: CA-P2, MA-Q1, FL-A2, GA-A1, GA-A2, TN-A2, WY-P1.
  - **What each label means.** The flags rest only on ballot texts, referral votes and the results of earlier measures; no 2026 result existed. They were assigned on Oct 18 in the classification drafts (`docs/ext_classification/`), and the criteria below put the stated basis for each into one sentence.
    - **Firm:** the measure is technical or uncontested, and comparable earlier measures passed by wide margins with no failures. MA-Q6's precedents passed with 83–88%. Maryland's own comparable housekeeping amendments passed with 73–75% (MD-Q2). Marsy's Law passed in every state that voted on it from 2016 to 2020 (TN-A3).
    - **Likely:** the closest comparable measures passed inside the original's consensus band (75–90%), but the evidence rests on one precedent or on a related kind of measure. Georgia's revenue-dedication amendments passed with 81–83% (GA-A3), and Alabama's bail amendment with 80.5% (TN-A1).
    - **Possible:** there is some sign of consensus, but also a reason against. Signs include a unanimous or bipartisan referral, a symbolic effect, or comparable measures passing with 60–85%. Reasons against include a precedent below the band or one that failed, a citizen initiative with a large revenue cost, or a referral vote that could not be confirmed.
  - **Which flags the check drops:** the §8 robustness check without consensus measures drops the original's 4 and the extension's firm and likely flags. A second version also drops the possible flags.


## 17.5 Classification of the 49

Under the rule in §8, unchanged, with the conventions in §15.5. A helper drafted the classes, and the author decided all 16 judgment calls on Oct 20. The full record is in `docs/t2_classification/REVIEW.md` and `FINAL.md`.

- **Cross-cutting (31):**
  - NM Bonds 1–3; AR Issues 1, 3, 4; NE 440, 441 and Amendment No. 1; SD I, J, K, L;
  - AL Amendment 1; ID Proposition 1; IN Public Question 1; VT Proposal 4; MN Amendment 1; KS Amendment; UT Amendment B;
  - WI Questions 2–3; ND CM 1; WV Amendment 1; NH Question 1; RI Questions 1, 2, 3, 5; HI Questions 1, 2.
- **Partisan-aligned (3):** AR Issue 2, VT Proposal 3, ND ICM 2.
- **No precedent (15):** NM Amendments 1–4; NE 442; AL Amendments 2–4; ID HJR 4, HJR 6; IN Public Question 2; UT Amendment A; WI Question 1; KY Amendment 1; RI Question 4.
- **In the geography tests (RI and HI excluded): 25 / 3 / 14.**
- **The 18 conditional measures** (the author's decisions of Oct 21; `docs/t2_classification/E_FINAL.md`, leans sourced in `E_lean_sources.md`):
  - **Cross-cutting (6):** AZ Prop 142, NV Question 6, MI Proposal 26-1, AZ Prop 316, OK SQ 847, OK SQ 845.
  - **Partisan-aligned (3):** AZ Prop 144, NV Question 7, OH Issue 3 (photo ID).
  - **No precedent (9):** AZ Props 141, 317, 318, 319, 320; MT CI-132, CI-133, I-194; MI Proposal 26-2.
  - **Rulings:** a precedent opposed by one party and backed by none is neutral (as in the I-1491 ruling); OK SQ 845 counts NM 2024 Amendment 3 (both change the composition of a judicial nominating commission), a departure from the strict reading made by the author; consensus flags "possible" for AZ Props 141, 317, 319, 320, MT CI-132 and MI Proposals 26-1 and 26-2.
- **Tier 2 in all (67): 37 / 6 / 24; in the geography tests (60): 31 / 6 / 23.**
  - **Pooled with the original and Tier 1:** 135 measures, with 71 cross-cutting, 18 aligned and 46 no precedent.
  - **RI and HI classes are descriptive only:** class is used only in geography tests (H1, H2, the H8 moderator and the consensus check), and H5/H6 do not use it.
- **The split-vote rule, now written down:** a precedent's lean is partisan only if the other party's state party or governor opposed it, or a majority of the other party's legislators voted no in both chambers. Otherwise it is neutral. This is the rule applied to FL Am. 5 in Tier 1.
- **Decisions that apply the rule:**
  - **VT Proposal 3:** IL Am. 1 (2022) is coded L, because the IL Republican Party opposed it.
  - **ND ICM 2:** CO Prop FF counts under the bundled-precedent rule (as CO HH and Clean Missouri did).
  - **IN Public Question 1:** follows TN-A1's pretrial-bail grouping.
  - **AL Amendment 1:** appointment and election to fill a vacancy are one mechanism in two directions.
  - **The precedent window stays 2016–2024.**
- **Consensus flags:** none firm; likely (1): IN Public Question 1; possible (24): 17 listed in `FINAL.md` and 7 in `E_FINAL.md`.
- **H2 power, stated in advance:** Tier 2 alone has only 6 partisan-aligned measures among its 60 geography-test measures, so its own H2 is weak. H2's power comes from the pooled test: 18 aligned against 71 cross-cutting.

