---
name: empirical-short-paper
description: >-
  End-to-end drafting, econometric self-audit, reproducible manuscript packaging,
  compression, PhD-readable rewriting, and visual QA workflow for short empirical
  finance and economics letters (e.g., Finance Research Letters, Economics Letters).
  Use when writing a short empirical paper under strict word limits (<2,500 words),
  resolving construct-validity, accounting-break, or pre-trend honesty traps during
  revision rounds, automating CSV-to-Word/PDF packages, or polishing code-heavy drafts
  for human readability and submission readiness.
---

# Empirical Short Paper Drafting and Revision Skill

A six-stage production workflow for empirical finance and economics letters (target length `< 2,500` prose words; typical horizon ~8 main pages plus Title Page, Highlights, and Online Appendix). Every step is built around preventing desk rejects, referee fatal flaws, text-to-table contradictions, and AI-prose stiffness.

Read [references/revision_audit_checklist.md](./references/revision_audit_checklist.md) before drafting or responding to a referee report, and follow [references/package_builder_pattern.md](./references/package_builder_pattern.md) when building the automated manuscript pipeline.

---

## Stage 1: Research Design & Construct-Validity Gate

Before writing prose or choosing final tables, verify that outcome definitions and sample partitions cannot fail construct-validity scrutiny:

1. **Disaggregate composite ratios early**: Never rely solely on net or lumped accounting variables if opposing components carry different economics (e.g., net trade credit mixes downstream customer receivables `AR+NR` with upstream payables `AP`, non-cash bills `NP`, and customer advances `Adv+CTLB`; long-term loan expansion requires paired checks on `ShortDebt`, `TotalDebt`, `Bonds`, `CAPEX`, and `CIP` to separate new financing from rollover or asset reclassification).
2. **Purify multi-source treatment and control pools**: When combining announcement and execution registries, separate confirmed borrowers from never-treated controls appearing in neither database. Hold screened-but-unfunded entities (proposals, guarantees) out of baseline controls and test them in separate execution-stage regressions.
3. **Lock common samples across accounting reforms**: Whenever sample years cross an accounting standard change (e.g., China's 2020 `CAS 14`), report regime decompositions on an *exact fixed common sample* where components sum identically across columns (`A + B = A+B` and `A+B + C = Total`), while moving legacy-measure attrition tests to the Online Appendix.
4. **Pass the De-Nationalized So-What Gate & Claim-Tier Discipline**: State the core economic friction in one sentence without country names or variable codes, and tag each empirical claim by tier (`Primary identified`, `Associated adjustment`, `Heterogeneity`, `Mechanism/boundary`, or `Appendix-only`) so an associated adjustment is never overstated as a causal mechanism.

## Stage 2: Identification Triangulation & Pre-Trend Honesty

1. **Match estimator choice to pretest evidence**: Run complementary staggered DiD designs (e.g., stacked-cohort DiD, Sun–Abraham IW, entropy balancing, Callaway–Sant’Anna DR).
2. **Never overclaim parallel trends**: If an estimator's global omnibus pretest rejects (`p < 0.001`), **do not** group it under "satisfying parallel trends" in the abstract or main text. Relegate it cleanly to the Online Appendix as a supplementary benchmark and center baseline inference on the estimators passing joint pre-trend leads.
3. **Protect baseline inference with four sensitivity pillars**:
   - **Multiple-testing control**: Holm–Bonferroni *p*-values across the primary outcome family.
   - **Denominator invariance**: Pre-event asset scaling (`TA0`) so post-treatment asset growth cannot mechanically shrink scaled ratios.
   - **Pre-slope sensitivity**: Firm-specific linear detrending across pre-event leads (`-3, -2`) to separate persistent treatment effects from pre-existing slopes.
   - **Instructive nulls and mechanisms**: Retain meaningful non-results (e.g., flat fiscal grants, cash balances, construction in progress, rigid non-cash bills, unfunded guarantees, or spurious splits that vanish on clean outcomes) because sharp nulls rule out rival channels.

## Stage 3: Code-Driven Manuscript Packaging (`CSV -> DOCX/PDF`)

Never transcribe regression numbers by hand into Word or Markdown tables. Drive the entire submission package from one deterministic build script (see [references/package_builder_pattern.md](./references/package_builder_pattern.md)):

1. **Hard numeric & format assertions before output**:
   - Verify exact accounting identities (`abs((a + b) - total) < 0.002`) before rendering tables.
   - Enforce strict prose word-count assertions (`Sections 1–5`, excluding title, abstract, tables, notes, declarations, references) against the target journal cap (e.g., `2,100–2,480` words for a `2,500`-word letters-journal limit), plus Abstract (`<= 250` words) and Highlights (`<= 85` chars/bullet) checks.
   - Enforce **1-to-1 Citation Parity**: programmatically assert that every entry in `References` appears in the body or tables, with zero uncited entries and zero missing bibliography matches.
2. **Separate submission deliverables cleanly**:
   - Main blind manuscript (`DOCX` + `PDF`, single-column booktabs tables, OMML equations, embedded figures, declarations, references; zero author identifiers).
   - Title page & declarations (`DOCX` + `PDF` + `MD`).
   - Online Supplementary Appendix (`DOCX` + `PDF` + `MD`, holding diagnostics, CS cohort breakdowns, sub-windows, full heterogeneity matrices, and subsample checks).
   - `Highlights.txt`.

## Stage 4: Same-Table Consistency & Referee Self-Audit

Before polishing style, audit every empirical sentence against the exact printed table cells (full matrix in [references/revision_audit_checklist.md](./references/revision_audit_checklist.md)):

1. **Interaction *p*-value discipline**: Claim heterogeneity between Group A and Group B *only* when the interaction test rejects equality. If an outcome differs in significance across groups (`0.380**` vs. `0.114`) but the cross-group test gives `p = 0.187`, state both explicitly and note the difference is statistically insignificant.
2. **Holm vs. unadjusted precision**: Distinguish outcomes passing Holm correction across all baseline estimators from those passing unadjusted in all models and Holm-adjusted in a subset (e.g., `Holm p = 0.084` in one estimator).
3. **Magnitude hierarchy & sign-reversal check**: If Lender A shows `0.762***` and Lender B shows `0.307***`, write that Lender A expands the margin more than twice as strongly as Lender B—never "only Lender A expands it." When reversing a contrast (`A - B` vs. `B - A`), negate the estimate and invert `[a, b]` to `[-b, -a]`; never reconstruct exact differences from rounded columns.
4. **Paper-blind pre-commitment check**: Before final polishing, list the required identification, pre-trend, and robustness bars *without* re-reading the prose, then score the draft against those bars to avoid post-hoc rationalization.

## Stage 5: PhD-Readable Prose, Citation Discipline & De-AI Polish

Rewrite technical drafts for an intelligent first-time PhD reader outside the project's internal scripts:

1. **Eliminate internal pipeline jargon (`grep` verified = 0 hits)**: Strip script version tags (`M1`, `M2`), internal filter slang (`fringe`, `purified`, `bucket`), and raw variable codes from headings, captions, table headers, and plotted figure PNG titles/legends.
2. **One-sentence data-source rule**: Summarize data providers (e.g., CSMAR, CNRDS, RESSET) in a single clear sentence. Remove database-merge overlap arithmetic (`444 overlapping + 36 only + ...`), manual verification claims, and winsorization boilerplate from main prose (keep concise winsorization/exclusion details in Table 1 Notes).
3. **Explain every concept cleanly on first mention (per scope, no synonym cycling)**: Briefly unpack institutional mechanisms, accounting decompositions, why standard staggered TWFE suffers negative-weight bias, what entropy balancing does at `t = -1`, why `TA0` scaling or linear detrending is run, and why Holm correction is applied. Define acronyms once per scope (Abstract, Body) and lock one consistent term per construct (never cycle synonyms like `firms → borrowers → clients`).
4. **Citation budget (1–2 refs per claim) & inter-section handshake**: Break up 4–6 citation clusters. Assign at most **1–2 seminal or directly matching studies** per specific proposition while maintaining 100% citation parity with `References`. At each section boundary, verify which prior question was answered and which next question opens, and cut generic background paragraphs that could appear unchanged in another paper.
5. **Apply `humanizer`, economic-actor subjects & translation-smell hygiene**: Start result paragraphs with economic actors (firms, banks, lenders) rather than *"the coefficient"*; satisfy referee expectations through framing without narrating *"to address concerns..."*; strip Chinese translation smell (excess `的`, unnecessary `被`, `进行 + 动词`, `在……的同时`); keep zero em-dashes (`—`), zero "not X but Y" contrasts, and varied, direct sentences.

## Stage 6: Visual Page QA via Rendered PDFs

A manuscript is not finished until every exported PDF page has been visually inspected:

1. Convert both main blind PDF and Online Appendix PDF to PNG (`pdftoppm -png -r 150`).
2. Inspect all rendered pages (delegate bulk image reads to a read-only subagent returning text-only findings to preserve main-context prompt caching).
3. Require **`VERDICT: PASS`** on every item:
   - Zero internal jargon in plotted `.png` figure titles/axes/legends as well as PDF text.
   - Zero clipped right-edge columns, wrapped/split `(t-stat)` lines, or missing booktabs top/mid/bottom rules.
   - Zero orphaned section headings, overlapping elements, or awkward blank half-pages.
   - If any layout or figure defect is found, fix the figure/build script, re-export, re-render PNGs, and re-verify before delivery.
