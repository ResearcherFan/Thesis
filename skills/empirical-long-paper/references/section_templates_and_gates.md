# Section-by-Section Revision Templates & Empirical Honesty Gates

Companion reference for [`empirical-long-paper`](../SKILL.md). Use this playbook when upgrading a verified empirical manuscript section by section (combining disciplined top-journal narrative structure with international journal standards and live data gating).

---

## 1. Core Principle: Diagnose Before Adopting Any Template

Top-journal Chinese and international templates provide strong structural rhythm, **never** a mandate to invent weak tests or force mismatched econometric procedures. Before inserting any section template (especially Endogeneity/IV, Mechanism Analysis, Subgroup Heterogeneity, or Cross-Entity Spillovers), run a read-only diagnostic on the actual final dataset and apply the **Empirical Honesty Gates** below.

---

## 2. Section-by-Section Blueprint

### 2.0. Title Upgrade Framework (4 Archetypes)

Evaluate existing titles against target-journal exemplars along four options before finalizing:

1. **Perspective / Mechanism Subtitle (Recommended for differentiating from crowded literatures)**: `<Core Shock> and <Core Outcome>: <Analytical Perspective>` (e.g., *An Asset-Versus-Liability Perspective*, matching *IRFA* exemplars). Immediately tells the desk editor what separates the paper from prior work.
2. **Quasi-Experimental Anchor**: `<Core Shock> and <Core Outcome>: Evidence from <Country/Policy>`. Signals identification clarity and aids editor/referee routing.
3. **Minimalist Country Anchor**: Keep a tight 12–15 word main title with `: Evidence from <Country>` when the main title already carries full distinctiveness.
4. **Dual-Margin Title**: Only spotlight two margins if *both* carry strong positive findings; never make a null/boundary secondary result look like the sole headline. Drop redundant entity words (e.g., `Bank` before `Loan Loss Provisions`) when adding a subtitle to stay concise (~13–17 words).

### 2.1. Four-Sentence Executive Abstract

1. **Importance**: One sentence establishing why the underlying market friction or disclosure matters economically.
2. **Perspective & Scope**: Analytical angle, policy shock/sample, time span, primary outcome, and key extensions.
3. **Findings**: Core result (with **one** concrete memorable economic magnitude) + channel/mechanism contrast + further-analysis finding.
4. **Relevance**: Practical takeaways for specific audiences (e.g., analysts, firms/banks, and regulators).

### 2.2. Six-Beat Introduction Arc

1. **Real-world importance & signaling role**: Why the sector/instrument matters, how policy experience works, and the signaling mechanism (citing foundational work).
2. **Mainstream literature & setting advantage**: Unpacked summary of prior lenses (`<= 3` cites per parenthesis) + why the chosen reform/setting isolates the question cleanly.
3. **Gap diagnosis (two crisp gaps)**: What existing studies cover, followed by *First... Second...* identifying two specific unaddressed margins. Proactively check recent literature (web search + local reference library) so no concurrent paper is missed and adjacent papers are explicitly delimited.
4. **Approach & headline preview**: *"Accordingly, this paper adopts [perspective]..."* + concise summary of headline numbers and key contrasts.
5. **Three marginal contributions**: Numbered *First... Second... Third...*, anchored to specific literature dialogues.
6. **Roadmap**: One tight paragraph matching exact final section titles.

### 2.3. Four-Module Mirrored Theory & Hypotheses (§2.2–2.4)

1. **Module 1 (Framing)**: Core asset/activity → institutional shift → operational links → empirical proxy.
2. **Module 2 (Core Carrier & Old-Regime Bottleneck)**: Define the carrier's dual economic functions → explain how the old regime constrained or shaped those functions through two complementary channels.
3. **Module 3 (Old-Regime Dual-Channel Anatomy)**:
   - *Channel 1 (Objective / Structural Capacity)*: How portfolio structure, constraints, or realization mechanics operated pre-reform.
   - *Channel 2 (Subjective / Incentive Horizon)*: How managerial incentives, supervision, or expectations operated pre-reform.
   - *Synthesis*: One concise paragraph integrating both channels into the pre-reform baseline.
4. **Module 4 (New-Regime Strict Mirror Correction)**: Mirror Channel 1 and Channel 2 one-to-one under the new regime → define the focal parameter precisely (clarifying what it does *not* presuppose) → state crisp testable hypotheses (**H1–H3**).

### 2.4. Four-Module Research Design (§3.1–3.4)

1. **`3.1` Sample selection & data sources**: Exact time window, 3-step screening (scope/exclusions, missing core variables, uniform 1%/99% winsorization of time-varying continuous variables with unwinsorized entity-level exposures), final entity-year counts (core + extended), and primary/hand-verified data provenance.
2. **`3.2` Baseline model specification & dependent variables**:
   - Choose **Scenario A** (interaction/slope regulation model) or **Scenario B** (direct net-effect DID) to match the hypothesis.
   - Define every subscript, fixed effect, and clustering/small-cluster inference method (CR1, CR2, WCB) immediately after the equations.
   - State dependent-variable formulas cleanly (including accounting-identity rollforwards and transition-year opening-balance reconciliations).
3. **`3.3` Core explanatory variables**:
   - Choose **Scenario A** (staggered multi-period adoption) or **Scenario B** (uniform national shock with pre-reform continuous exposure `Treat_i × Post_t`, locked prior to draft/announcement dates to prevent anticipation bias).
4. **`3.4` Control variables & Table 1**: Split into (1) entity-level fundamentals and (2) macro/industry-cycle controls (or category-by-year FE absorbing collinear national macro variables), followed by a flat 3-column Table 1 (`Variable | Definition | Construction / Formula`).

### 2.5. Progressive Baseline Results Narrative (§4.1)

For interaction/moderation models (Scenario A), follow a 4-sentence cadence:
1. State table purpose and progressive column structure (baseline → competing controls → joint specification → alternative outcome).
2. Report the baseline association **honestly**: if the standardized main effect at mean exposure is imprecise while the pre-reform exposure interaction is strongly significant, state both accurately rather than falsely claiming the main effect is significant across columns.
3. Report the focal interaction across columns (including small-cluster CR2/WCB inference) and tie back to **H1**.
4. Give **one** memorable economic magnitude translation in prose (moving secondary SD/mean conversions to segmented table notes), followed by competing-channel contrasts (**H2**).

---

## 3. Four Empirical Honesty Gates (For §4.3–§5)

### Gate 1: Identification, Endogeneity & Robustness (§4.3–4.4)

Run real diagnostics before adopting any endogeneity test:

| Candidate Method | When to Include | When to Skip & Replace |
| :--- | :--- | :--- |
| **Cinelli & Hazlett (2020) Omitted-Variable Sensitivity** | Computed $RV_{q,0.05}$ and benchmark $k=1$–$3$ bounds genuinely remain significant (`|t| >= 1.96`). | Benchmark control at `k = 1` already drives `|t| < 1.96` or $RV_{q,0.05}$ is tiny (~1%). Skip rather than inviting attack. |
| **2SLS + Conley et al. (2012) LTZ** | A genuinely exogenous, strong external instrument exists with clear exclusion intuition and sufficient cluster count. | Small-cluster panels (`G ≈ 30–50`) with no credible external IV. Instead: lock exposures pre-announcement, control competing channels jointly, and run within-type stratified permutations + LOBO. |
| **Staggered-DID Estimators (CS-DID / Sun & Abraham / Goodman-Bacon)** | Treatment rolls out across entities in staggered cohorts. | Simultaneous national policy shock (continuous DID). Explicitly explain why staggered forbidden-comparison bias does not apply and cite Callaway, Goodman-Bacon, & Sant'Anna (2026) + pre-trend F-tests + post-transition stability. |
| **Structured 3-Part Robustness** | Always organize as **First** (sample window & coverage), **Second** (variable definitions, scaling & winsorization), **Third** (saturated controls & concurrent reforms). | Never mix unrelated checks into an ungrouped list. |

### Gate 2: Mechanism Analysis

1. **Check for structural inversion**: If the template's front-end predictive test (`Outcome_{t+1} ~ Carrier_t × Policy_t`) is *already* your main regression, and its carrier-level test (`Carrier_t ~ Z_i × Post_t`) is *already* your first stage, do **not** create a redundant mechanism section.
2. **Run a live panel scan on all available aggregate intermediate proxies** (`M_{i,t} ~ Z_i × Post_t + baseline controls + FE`):
   - **False-mechanism trap**: If an intermediate proxy looks significant at 5% in isolation, re-test it controlling for concurrent regulatory exposures (`GapPressure × Post`, etc.). Drop it immediately if the effect collapses to zero.
   - **Data-granularity boundary**: When aggregate financial statements show null level shifts because the true mechanism operates at the contract/loan level (e.g., workout duration, collateral liquidation, borrower migration), rely on an **international-journal discrimination architecture**: (i) balance-sheet channel separation, (ii) multi-horizon cumulative non-reversal, (iii) statistical slope decomposition, and (iv) exclusion of competing reporting channels.

### Gate 3: Subgroup / Heterogeneity Analysis

Never blindly split a small-cluster panel (`G < 60`) into a pair of median subgroups (`G ≈ 18` per group) under triple interactions and high-dimensional FE:
1. Run a **4-part stress test** on every candidate dimension:
   - Pooled 4-way interaction Webb WCB *p*-value;
   - Leave-one-entity-out (LOBO) worst-case *p*-value across all entities;
   - Sign and significance consistency on the secondary outcome variable and extended sample;
   - Theoretical sign coherence (verify the split is not accidentally proxying entity tier or bank-type composition).
2. **Decision rule**: Promote a pair of dimensions to a main-text table *only* if both pass all four tests. If only one dimension shows coherent signal but fails LOBO due to `G ≈ 18`, keep it out of main tables (either omit entirely or include briefly as an exploratory Online Appendix table).

### Gate 4: Further Discussion / Economic Consequences (§5)

1. **Same-entity vs. cross-entity adaptation**: If the paper lacks entity–counterparty micro linkages (e.g., bank–firm loan announcements) or prior literature already covers corporate credit/investment spillovers, **omit** cross-entity weighted mapping (`Eq. 7`) and focus §5 on **same-entity downstream consequences along the information/reporting chain** (e.g., out-of-sample forecast accuracy for external users + adjacent reporting dimensions).
2. **Four-step §5 narrative arc**:
   - *Opening bridge*: Connect upstream supply (e.g., bank reporting) to downstream demand (e.g., analysts/creditors) and delimit against existing real-spillover studies.
   - *Design & intuition*: Plain-language example before statistics.
   - *Balanced reporting of significant vs. boundary/null margins*: Report strongly significant dimensions alongside objective boundary/null results (explicitly noting standard errors and zero-spanning confidence intervals).
   - *Institutional division-of-labor synthesis*: Close §5 with a 4–5 sentence paragraph uniting §§4–5 into a clear division of labor and explaining the reinforcing link between supervision and market discipline.

---

## 4. Qualitative Conclusions & Targeted Policy Implications (§6)

1. **Hard zero-statistics rule**: Put **zero** regression coefficients, standard errors, $t$-values, or $p$-values in Section 6 (verify via automated gate `SEC6_DECIMALS == []`). Convert every empirical result into crisp qualitative economic statements.
2. **Module 1 (Research Conclusions)**:
   - Opening macro-framing sentence + perspective/scope sentence;
   - **Four** numbered qualitative conclusions (*First… Fourth…*) mapping strictly to proven findings (baseline & persistence, channel separation, concurrent-reform division of labor, downstream consequences). Never claim unestimated heterogeneities or cross-firm spillovers.
3. **Module 2 (Three Empirically Grounded Policy & Practice Recommendations)**:
   - Tie every recommendation directly to a specific table/finding in the paper (e.g., disclosure granularity & horizon resolution; differentiated transition monitoring & dynamic model recalibration; coordination across overlapping regulatory and accounting rules).
   - **Strip generic boilerplate**: Never copy ungrounded digital-transformation slogans (e.g., AI, big data, tax/judicial data sharing) into an empirical accounting/banking paper unless directly tested.
4. **Non-Defensive Scope & Future Research Closer**: End with 3–4 direct, non-apologetic sentences stating what aggregate public accounts identify versus what micro registry records, unlisted peers, or capital-market pricing tests can address next.
