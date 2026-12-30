# Empirical Audit & Revision Disposition Checklist

Use this checklist before finalizing a first draft or answering a `Major Revision` / `Reject & Resubmit` referee report on a short empirical paper.

## 1. Construct Validity & Channel Separation
- [ ] **Net vs. gross components**: Does any composite variable cancel or mix opposite behaviors (e.g., `AR - AP` mixing customer relending with supplier credit and customer advances)? Always test gross components separately.
- [ ] **Stock vs. flow & balance-sheet closure**: When claiming new credit expansion (`LongDebt`), verify `TotalDebt` (did total borrowing rise, or was it pure bond/short-loan refinancing?), `ShortDebt`, `Bonds`, `CAPEX` (cash flow), `CIP`, `FixAssets`, `Cash`, and `TotalLiab`.
- [ ] **Treatment-pool contamination**: Can treated units appear inside the control group due to a second data source, unexecuted announcements, or pre-sample truncation? Document clean never-treated criteria and execution-stage splits explicitly; acknowledge left-truncation attenuation honestly.

## 2. Identification & Parallel-Trends Honesty
- [ ] **Omnibus pretest audit**: Check joint pre-trend *p*-values (`-3, -2` or Stata `estat pretrend`) across *every* estimator and *every* outcome.
  - Never write "across all four estimators under conditional parallel trends" if any estimator rejects globally (`p < 0.001`).
  - Keep pre-trend-consistent estimators in the main baseline table; place pretest-rejecting estimators in the Online Appendix with candid disclosure.
- [ ] **Multiple-hypothesis correction**: Apply Holm–Bonferroni (or Romano–Wolf) adjustments across the primary outcome family and report both unadjusted and adjusted precision accurately.
- [ ] **Denominator-growth bias**: Scaling by contemporaneous total assets (`TA_t`) can mechanically shrink unaffected ratios when loan proceeds expand `TA_t`. Re-estimate scaling by fixed pre-event `TA0` and report `ln(numerator)` / `AP/COGS` checks.
- [ ] **Linear pre-slope sensitivity**: Run firm-specific pre-slope detrending when pre-event leads show borderline slopes (e.g., `p ~ 0.06–0.10` on `AP+NP`). If a modest negative point estimate vanishes (`-0.013, p = 0.970`) under detrending while main effects survive (`1.505***`), report that limitation prominently in the abstract and conclusion.

## 3. Accounting Breaks & Subsample Attrition
- [ ] **Exact additivity across sub-periods**: Verify that sub-components in regime tables sum exactly to totals (`Part1 + Part2 = SubTotal`, `SubTotal + Part3 = Total`).
- [ ] **Fixed common-sample rule**: Structural accounting reforms (such as `CAS 14`) drop observations on legacy definitions. Run regime comparisons on the intersection sample where harmonized series exist across all windows, and verify attrition on the legacy series in an appendix panel.

## 4. Zero "Table Contradicts Paragraph" Errors
Inspect every qualitative sentence alongside its numerical table row before finalizing:
- [ ] **"Only Group A responds"**: False if Group B's coefficient is statistically significant (e.g., `0.307***` vs `0.762***`), even when smaller. Compare relative magnitudes instead.
- [ ] **"Differs across X vs. Y"**: False if the cross-group interaction or difference *p*-value exceeds 0.10 (e.g., `Private × PolicyBank` `p = 0.958`, or `ExecLoan = ApplyOnly` `p = 0.187`). State significance within group AND non-significance across groups accurately.
- [ ] **"Significant across all estimators after Holm"**: False if one estimator yields Holm `p = 0.084` or `0.098`. State "significant unadjusted across all three models, and in two models after Holm correction."
- [ ] **Informative nulls**: Explicitly cite clean null results (`GovGrants p = 0.878`, `Cash p = 0.840`, `CIP p = 0.154`, `TotalLiab p = 0.244`, `Guarantee` nulls, rigid `NP`)—they sharpen identification and preempt reviewer alternative-story objections.

## 5. Desk-Reject Word-Count & Scope Hygiene
- [ ] **Main prose budget**: Letters journals reject manuscripts whose pure text (`Sections 1–5`) visibly exceeds the word cap (~2,500 words). Keep prose at `2,150–2,450` words; push secondary diagnostics, cohort weights, sub-windows, full heterogeneity matrices, and single-source replications to the Online Appendix.
- [ ] **Table budget & compact one-page splits**: Fit wide multi-panel tables onto coherent pages without clipped margins by pairing `font_size ~ 6.3–7.2`, tight vertical padding (`cell_pad_v = 5–8`), and concise headers.
- [ ] **Microdata boundary caveat**: Explicitly acknowledge what annual corporate balance sheets cannot observe (e.g., off-balance-sheet bill discounts, intra-year payment delays, unlisted SME distress, or pre-sample borrowing).
