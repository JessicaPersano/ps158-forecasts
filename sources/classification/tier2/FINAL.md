# Tier 2 classification: final (author's decisions, Oct 20, 2026)

The author decided all 16 judgment calls in `REVIEW.md` §2. Every decision matched the draft's recommendation, so **the proposed classes in `REVIEW.md` §1 are final, unchanged.** Each measure's deciding precedent is in its row of §1 and in the drafts.

## Classes (49)

- **Cross-cutting (31):**
  - NM Bond Questions 1, 2, 3
  - AR Issues 1, 3, 4
  - NE Initiatives 440, 441; NE Proposed Amendment No. 1
  - SD Amendments I, J, K, L
  - AL Amendment 1
  - ID Proposition 1
  - IN Public Question 1
  - VT Proposal 4
  - MN Constitutional Amendment 1
  - KS Constitutional Amendment
  - UT Amendment B
  - WI Questions 2, 3
  - ND Constitutional Measure No. 1
  - WV Amendment 1
  - NH Question 1 (CACR 13)
  - RI Questions 1, 2, 3, 5 (descriptive only; see below)
  - HI Questions 1, 2 (descriptive only; see below)
- **Partisan-aligned (3):** AR Issue 2, VT Proposal 3, ND Initiated Constitutional Measure No. 2.
- **No precedent (15):**
  - NM Constitutional Amendments 1, 2, 3, 4
  - NE Initiative 442
  - AL Amendments 2, 3, 4
  - ID HJR 4, HJR 6
  - IN Public Question 2
  - UT Amendment A
  - WI Question 1
  - KY Constitutional Amendment 1
  - RI Question 4 (descriptive only)

**In the geography tests (42 measures; RI and HI excluded):** 25 cross-cutting, 3 aligned, 14 no precedent.

**Pooled with the original and Tier 1** (75 measures: 40 / 12 / 23): **117 measures in the geography tests, 65 cross-cutting, 15 aligned and 37 no precedent.**

**RI and HI are descriptive only.** Classes are used only in H1, H2, the H8 moderator and the consensus robustness check, which are all geography tests (checked in `pipeline/analysis/hypotheses.py` and `run_analysis.py`). The bias tests (H5/H6) do not use class. RI's and HI's classes are therefore recorded as descriptive, and calls 4 and 5 have no effect.

## The author's decisions on the 16 calls

1. **VT-P3: (a), aligned.** Under rule 2(a), the Illinois Republican Party's opposition is enough to code IL Am. 1 (2022) as L. That opposition is confirmed from an opened source (NBC Chicago). The Senate split no longer matters, so it was not hand-checked.
2. **Split-vote rule: (a).** A lean is partisan only if the other party's state party or governor opposed, or a majority of its legislators voted no in both chambers; otherwise N. This is the rule applied to FL Am. 5 in Tier 1, now written down explicitly.
3. **ND-ICM2: (a), CO Prop FF counts** (the bundled-precedent rule, as with CO HH and Clean Missouri), so **aligned**.
4. **HI-Q1: (a), cross-cutting (descriptive).** No hand-check, because the call has no effect.
5. **RI bonds: (a), N, so RI-Q3 is cross-cutting (descriptive).** No hand-check, because the call has no effect.
6. **AL-A1: (a)**, one mechanism in two directions, so **cross-cutting**.
7. **IN-PQ1: (a)**, consistent with TN-A1's pretrial-bail grouping, so **cross-cutting**. NM 2016's votes don't matter, so no hand-check.
8. **WI-Q2: (a)**, LA 2023 Am. 2 counts (same target, closely related mechanism), so **cross-cutting**.
9. **VT-P4: (a)**, PA 2021 Am. 3 counts (same mechanism; its listed characteristics are a subset of VT-P4's), so **cross-cutting**.
10. **SD-I: (a)** ("a repeal counts"), so **cross-cutting**.
11. **ID-HJR4: (a)**, strict, so **no precedent**.
12. **RI-Q4: (a)**, strict, so **no precedent** (descriptive).
13. **The other strict no-precedent readings: all accepted,** as for Tier 1 (decision 10).
14. **Citizenship-voting group** (AR-Issue1, SD-J, KS, WV-A1): flag **possible**. CO Am. 76 counts by its main part.
15. **Window: 2016–2024, as pre-registered.** The ND-1 B2 match drawing on the June 2026 measure is a separate rule: B2 draws on all past measures up to the freeze.
16. **Calls with no effect: accepted as a block,** including the consensus flags as proposed.

**Hand-checks:** none needed. With these decisions, none of the four unconfirmed facts in `REVIEW.md` §4 changes a class.

## Consensus flags

- **Firm:** none.
- **Likely (1):** IN Public Question 1.
- **Possible (17):** NM Amendment 2, NM Bonds 1–3, AR Issue 1, SD J, SD K, AL Amendments 1, 3, 4, IN Public Question 2, MN Amendment 1, KS Amendment, UT Amendment A, WV Amendment 1, NH Question 1, HI Question 1.

## To state in Amendment 4 (the author's note)

**Tier 2 has only 3 partisan-aligned measures among its 42 geography-test measures.** Its own H2 is therefore close to uninformative, and that is said in advance. H2's power comes from the pooled test: 15 aligned against 65 cross-cutting.
