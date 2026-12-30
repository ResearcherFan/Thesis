---
name: empirical-long-paper
description: >-
  End-to-end drafting, econometric honesty auditing, journal benchmarking,
  anti-curse-of-knowledge rewriting, targeted citation unpacking, anti-defensive
  framing, versioned multi-format syncing (MD/HTML/CN/PDF), and visual PDF QA
  workflow for full-length empirical finance, banking, accounting, and economics
  journal papers (7,500–10,000 words; e.g., IRFA, JBF, PBFJ, JCF, EMR, and top
  Chinese journals). Use when writing or revising a full-length empirical paper,
  resolving competing regulatory/accounting confounders, trimming audit bloat,
  breaking up multi-paper parenthetical citation dumps, creating idiomatic
  Chinese companion manuscripts, exporting offline MathML/PDF readers, or running
  pre-submission QA. 适用场景：长论文写作、长论文修改、实证长文、去知识诅咒、引用拆解、双语PDF。
---

# Empirical Long Paper Drafting and Revision Skill

A six-stage workflow for full-length empirical finance, banking, accounting, and economics manuscripts (typically 7,500–9,500 prose words, 6–7 main tables, 2–3 figures, 35–45 references, plus an Online Appendix and optional bilingual companion PDF). Designed to turn technically rigorous but dense research drafts into clear, persuasive, referee-ready journal papers without sacrificing econometric honesty.

Consult the three companion playbooks as needed:
- [references/section_templates_and_gates.md](./references/section_templates_and_gates.md): section-by-section revision templates (Title, 4-sentence Abstract, 6-beat Intro, 4-module Theory/Design, progressive Results, §5 Further Discussion, qualitative §6 Conclusions) and live-data **Empirical Honesty Gates** for endogeneity/IV, mechanisms, and small-cluster heterogeneity.
- [references/editorial_and_citation_playbook.md](./references/editorial_and_citation_playbook.md): plain-language phrasing table, citation-unpacking rules, anti-defensive rewrite pairs, segmented table notes schema, and the stop-auditing matrix.
- [references/audit_and_pdf_pipeline.md](./references/audit_and_pdf_pipeline.md): automated parity/hygiene gates, Chinese companion translation rules, and Pandoc + headless Chrome PDF engineering (including SVG wide accents and subagent visual QA).

---

## Stage 1: Evidence-First Framing & Knowing When to Stop

1. **Anchor the paper in one practitioner decision & pass the So-What Gate**: Frame the title, abstract, introduction, and conclusion around one concrete question a reader actually faces (e.g., *"When two banks report different loan loss provisions, how far apart should an analyst's forecasts of their future losses be?"*), splitting cleanly into **at most two core margins**. Verify that the core theoretical friction still holds if you strip country names, policy acronyms, and accounting codes, and classify every finding in a **6-Tier Claim Ledger** ([editorial_and_citation_playbook.md](./references/editorial_and_citation_playbook.md)). Avoid stacking 4–7 named concepts in the abstract.
2. **Let evidence dictate the narrative**: Never defend an original hypothesis after a competing control absorbs it. When a pre-existing confounder accounts for one margin while leaving another intact, elevate that channel-separation test into the paper's identification backbone.
3. **Apply the Stop-Auditing Rule**: Separate **P0 fatal flaws** (wrong numbers, unit mismatches, accounting breaks, missing key controls) from **P1 appendix details** (alternative exposures, tail inventories, minor definition sensitivity) and **P2 R&R reserves** (secondary heterogeneities, broader macro mechanisms). Freeze regressions once the core claim is cleanly bounded, and move to writing. See the decision matrix in [editorial_and_citation_playbook.md](./references/editorial_and_citation_playbook.md).

## Stage 2: Source-Level Data Hygiene & Small-Sample Honesty

1. **Fix errors at the source, never via winsorization**: Reconcile raw balance-sheet/income-statement discrepancies against footnotes and primary reports (e.g., IFRS 9 / accounting-transition opening-balance adjustments recorded in retained earnings). Keep raw `*_raw` columns, winsorize time-varying continuous variables uniformly (1%/99%), and test unadjusted (0%) and heavier (2.5%/97.5%) variants in the robustness table.
2. **Lock denominators, units, and common samples**: Keep all ratio variables on a uniform scale (e.g., `%` or pp). Hold the denominator fixed (`TA_{i,t}`) when summing multi-year cumulative outcomes, and compare horizons or nested models on an **exact fixed common sample** so composition shifts never masquerade as economic effects.
3. **Avoid pseudoreplication in balance tests**: Run pre-reform quartile balance tests (two-sided Welch *t*-tests and Pearson correlations) strictly on **entity-level pre-reform means**, never stacked entity-year rows. Acknowledge real baseline imbalances candidly and enter those variables as competing interactions in the main model.
4. **Calibrate inference to cluster count**: When cluster count is modest (e.g., `G ≈ 30–50`), report bank-clustered CR1 SEs alongside bias-reduced CR2 Satterthwaite *p*-values, Webb-weighted wild cluster bootstrap (WCB, 9,999 replications), within-type stratified permutations, and leave-one-bank-out (LOBO) checks.
5. **Keep repair logs out of main prose**: Never turn Section 3 into a data-cleaning diary. Put reconciliation rules, raw negative tails, minor definition discrepancies, and exact missingness inventories cleanly in **Online Appendix Section A1**.

## Stage 3: Target-Journal Benchmarking & Structural Discipline

1. **Benchmark against 1–2 recent target-journal exemplars** before finalizing structure: match typical section arc (6 sections), paragraph cadence, prose word budget (~7,500–9,500 words), main table/figure budget (**6–7 tables + 2–3 figures**), and reference count (~35–45).
2. **Partition Main Text vs. Online Appendix decisively**:
   - *Main Text*: core sample, baseline + competing-channel joint model, dynamic event study + multi-horizon persistence, one concise robustness summary table, and 1–2 economic extensions/alternative explanations.
   - *Online Appendix*: A1 reconciliation & missingness notes, A2 full entity-level balance tables, A3 alternative exposure-window sensitivities, A4 complete extended-sample replications mirroring main-text tables.
3. **Prune model bloat**: Avoid publishing four-way nested model grids (`M0/M1/M2/M3`) when a direct comparison (`basic` vs. `full-disclosure` plus conditional marginal gain) answers the reader's question more clearly.
4. **Match exemplar variable-definition table format**: Model Table 1 directly on the target journal exemplar's standard 3-column schema (`Variable | Definition | Construction / Formula`, flat logical order)—do not invent an extra `Category` column unless the target journal requires one.
5. **Apply section templates strictly through Empirical Honesty Gates**: When upgrading a manuscript section by section (Title, 4-sentence Abstract, 6-beat Intro, mirrored 4-module Theory, 4-module Design, progressive Results, §5 Further Discussion, qualitative §6 Conclusions), follow [section_templates_and_gates.md](./references/section_templates_and_gates.md). Run live panel diagnostics *before* adding optional endogeneity (Cinelli–Hazlett / 2SLS / staggered DID), mechanism, or subgroup heterogeneity sections: skip any test whose assumptions fail (e.g., simultaneous continuous DID needs no staggered estimator; small-cluster `G ≈ 35–45` median splits fail WCB/LOBO; confounded intermediate proxies collapse once concurrent controls enter), keep Section 6 strictly qualitative (`0` regression decimals/$t$-stats), and strip generic ungrounded policy slogans.

## Stage 4: Reader-First Prose (Anti-Curse-of-Knowledge)

1. **Thread one concrete running example end-to-end**: Re-use a single intuitive scenario (e.g., two banks 10 bp apart in provisions; a developer moving from trust financing to a direct bank loan; reading the 2020 report to forecast 2021 outcomes) across Abstract, Theory, Research Design, Results, Further Analysis, and Conclusions.
2. **Economic intuition before math**: Explain what a statistic measures in plain numbers *before* presenting regression equations, residual variance decompositions, or out-of-sample expanding-window mechanics.
3. **One takeaway per paragraph**: Structure empirical result paragraphs as **finding → key numbers → economic meaning**.
4. **One memorable economic translation in prose**: Highlight one easy-to-remember magnitude in the main text (e.g., `3.06 → 1.13 bp`, converging toward `0.97 bp`). Move secondary conversions (SD shares, mean shares, unrounded slopes) into **segmented Table Notes** (see template in [editorial_and_citation_playbook.md](./references/editorial_and_citation_playbook.md)).
5. **Natural transitions & restrained headings**: Replace mechanical signposts (*"To further verify..."*, *"为进一步检验..."*) with the next economic question the previous finding raises. Keep **at most 1–2 question-mark headings** (for the signature puzzle section); write all other headings in crisp declarative style.
6. **Define every symbol and acronym on first appearance (per scope, no synonym cycling)**: Immediately define every equation variable (including accounting identities such as `Allow^{end} = Allow^{beg} + LLP - NCO`, subscripts/indices, fixed-effect notations, and indicator functions), table-header abbreviation (`Joint`, `Cls`, `OOS`, `pp`, `SE`, `FE`), and database/regulatory acronym (`IFRS 9`, `CAS 22`, `CBRD`, `WMP`, `NPL`) once per scope (EN Abstract, CN Abstract, Body). Use **economic actors** (banks, borrowers, analysts) as subjects rather than *"the coefficient"*, lock one term per construct (no synonym cycling), check the **two-question inter-section handshake** (what prior question this section answers; what next question it opens), and cut generic paragraphs that could sit unchanged in any other paper.

## Stage 5: Targeted Citation Discipline, Anti-Defensive Tone & De-AI Polish

1. **Hard cap of 1–3 papers per parenthetical citation**: Break up every 4–7-paper citation dump into specific claim-to-paper attributions mixing narrative (*"Jiang (2024) documents..."*) and parenthetical citations. When borrowing a micro-level paper to bridge an unobserved transmission step (e.g., borrower migration from shadow channels to bank loans), state clearly what that study establishes while keeping your own aggregate-data boundary honest in Conclusions.
2. **Avoid scope drift from secondary literature summaries**: Keep the manuscript centered on its primary shock and identification design. Do not import tangential themes (e.g., broad IFRS 9 three-stage mechanics or macro GDP prediction) if they belong in a dissertation literature review or R&R reserve rather than the journal article.
3. **Anti-defensive, honest tone**: Never volunteer self-defeating rejection quotes (*"too imprecise to establish independently"*, *"leaves room for changes in either direction"*). State point estimates, SEs, sample sizes, and relative precision plainly and objectively. Pair with full **humanizer** hygiene: zero em-dashes (`—`) in prose, zero backticks, zero staged contrasts (*"not X but Y"* / *"不是……而是……"*), zero AI clichés, and zero internal slang (`horse race` / `赛马` → `joint model` / `联合模型`; never leak raw variable IDs).

## Stage 6: Versioned Sync, Programmatic Audit & Bilingual PDF Visual QA

1. **Freeze each milestone cleanly**: Never overwrite a frozen draft (`V5`, `V6`, `V6_1`, `V6_2`); copy forward and maintain parity across `Manuscript.md`, `Online_Appendix.md`, standalone `Manuscript.html` (offline reader with embedded figures, MathML, sticky nav), `Manuscript_CN.md`, and `Manuscript_CN.pdf`.
2. **Run automated pre-release audits** (detailed gates in [audit_and_pdf_pipeline.md](./references/audit_and_pdf_pipeline.md)):
   - Exact table decimal sequence parity across `EN MD`, `CN MD`, and frozen baseline (`100%` match).
   - `max_papers_per_parenthetical_citation <= 3` (unescaping `&amp;` in HTML before counting `;`).
   - Bidirectional reference parity: zero uncited bibliography entries and zero orphan in-text citations.
   - Zero em-dashes in prose, zero backticks, zero banned AI clichés/internal slang, exact question-heading count, and verified figure-file existence.
3. **Export publication-grade Chinese PDF & run subagent visual QA**:
   - Build via `pandoc --mathml --embed-resources` + headless Chrome `--print-to-pdf --no-pdf-header-footer`.
   - Replace broken Chrome MathML combining-tilde `<mover>` accents with font-independent inline SVG wide tildes; group consecutive segmented table notes in `.keep-block` so notes never orphan across pages; prevent awkward wraps on `（%）`, `标准化`, `百分点`, and short column headers.
   - Render all pages to PNG (`pdftoppm -png -r 140`) and delegate visual inspection to a read-only `research` subagent (text-only report, keeping bulk PNGs out of main context). Require **`PASS`** before release.
