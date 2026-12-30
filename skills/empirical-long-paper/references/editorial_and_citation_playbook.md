# Editorial, Citation, and Anti-Defensive Playbook

Companion reference for [`empirical-long-paper`](../SKILL.md).

---

## 1. Stop-Auditing Decision Matrix

Use this matrix before starting another regression or revision round so rigor never turns into endless self-audit:

| Tier | Issue Type | Action | Where It Lives |
| :--- | :--- | :--- | :--- |
| **P0 — Must Fix** | Factual error in text/table note (e.g., citing a Core-37 mean as a Full-41 ratio), accounting-transition jump in outcome, unit/denominator mismatch, entity-level pseudoreplication, uncited/missing ref | Fix at source immediately and re-run affected tables/audits | Main text + source script |
| **P1 — Transparently Document** | Alternative exposure windows, raw negative tail observations clipped by winsorization, minor definition discrepancies (< 0.001 effect), full missingness inventory, extended-sample replications | Verify once, summarize in 1 sentence if needed, and archive cleanly | Online Appendix (A1–A4) |
| **P2 — Defer to R&R** | Adjacent governance/ownership heterogeneities, external macro variables (e.g., EPU, GDP growth), mechanism sub-tests requiring unavailable micro registry data | Mention scope boundary briefly in Conclusions; do not bloat main text | Notes / future R&R folder |

---

## 2. Anti-Curse-of-Knowledge Phrasing Table

Keep exact econometric terms inside model specification sections and equations; use plain economic actions everywhere else (abstract, intro, results narrative, conclusions).

| Overloaded / Jargon Phrasing | Plain Academic Replacement (EN) | Plain Academic Replacement (CN) |
| :--- | :--- | :--- |
| `horse race` / `three-way horse race` | `joint model` / `joint specification` | `联合模型` / `联合检验`（禁用 `赛马`） |
| `flattening of the forward predictive slope` | `a smaller predicted loss gap` / `weaker link between provisions and next-year charge-offs` | `拨备与未来核销之间的关系减弱` |
| `conditional slope recalibration` | `revising the weight assigned to provisions` | `拨备与净核销对应关系的调整` |
| `backward-looking 90+ day classification gap` | `overdue loan classification gap` | `逾期贷款分类缺口` |
| `empirical mapping parameter` | `provision coefficient` / `provision slope` | `拨备预测系数` / `拨备斜率` |
| `no statistically identifiable differential deterioration` | `no significant relative decline in the forecast gain` | `高暴露组的预测增益未相对低暴露组显著下降` |
| `raw_id` (`ib_pct_w1`, `f1_nco_w1`) | Clean symbol (`IB_{2016}`, `NCO_{i,t+1}`) or plain words | 规范符号或中文名称（严禁出现代码字段名） |

---

## 3. Targeted Citation Unpacking Rules (Ma & Wang, 2026 Style)

**Goal:** Eliminate generic catch-all sentences followed by 4–7 citations crammed into one parenthesis.

1. **Hard cap**: Never put more than **3 distinct papers** inside a single parenthetical group.
2. **Claim-to-paper alignment**: Group papers by *what each actually shows*, not by broad topic tag.
   - *Before (dump):*
     > Research on shadow banking has traced how regulation affects credit supply, volatility, investment, innovation, and bank risk-taking (Chen et al., 2018; Sun et al., 2024; Jiang, 2024; He et al., 2025; Yin et al., 2025; Huang et al., 2026; Ma & Wang, 2026).
   - *After (unpacked):*
     > At the credit-supply margin, studies examine how monetary and shadow-banking tightening reshape lending and credit supply volatility (Chen et al., 2018; Sun, Qian, & Yu, 2024; Huang, Chen, & Lu, 2026). At the corporate margin, Jiang (2024) documents effects on real investment, while He, Jin, and Wu (2025) and Yin, Wang, Cai, Zhang, and Dong (2025) examine corporate innovation. Within the banking system, Ma and Wang (2026) show how regulatory pressure redistributes risk-taking across interbank competition networks.
3. **Alternate narrative and parenthetical citations**: Introduce flagship or closely matched papers as grammatical subjects (*"He and Jin (2023) show..."*), keeping supporting papers in compact parentheses.
4. **Match regression direction carefully**: Do not conflate *timeliness regressions* (e.g., `LLP_t` regressed on `ΔNPL_{t+1}`) with *predictive regressions* (`NCO_{t+1}` regressed on `LLP_t`) when summarizing literature.
5. **Chinese-journal quota in English submissions**: Keep Chinese-language top-journal references selective (typically 3–5 directly essential papers, marked `(in Chinese)`), reserving extended domestic literature reviews for the Chinese dissertation version.
6. **Mechanism-bridge citations**: When adding a paper to support an unobserved link (e.g., firm-level conduit-to-loan migration), place **1 crisp sentence** citing that published finding, and still note transparently in Conclusions what your own aggregate data cannot directly observe.

---

## 4. Anti-Defensive Rewrite Patterns

Keep 100% factual honesty while removing volunteered rejection quotes:

| Defensive Draft | Clean, Objective Revision |
| :--- | :--- |
| *"The distinction matters because the estimated change at high exposure alone is imprecise."* | *"The triple interaction in column 2 formally tests this relative shift across exposure levels rather than claiming that an individual bank's charge-off rate fell by either amount."* |
| *"The short pre-reform period limits our ability to detect gradual changes, but..."* | *"Pre-reform estimates stay close to the 2016 baseline, and the break appears once the rule takes effect."* |
| *"These comparisons provide some evidence..., although the two-sided tests are less decisive than Table 3."* | *"These comparisons reinforce the regression inference in Table 3 against chance assignment within bank types."* |
| *"The direction is consistent, although precision depends in part on which banks we observe."* | *"Every leave-one-bank-out estimate remains negative, showing that no single bank drives the result."* |
| *"The direct measure is too imprecise to establish the result independently."* | *"The estimate remains negative at -0.277 (standard error 0.303; Online Appendix Table A6), with wider standard errors reflecting the smaller 277-observation subsample."* |
| *"The uncertainty around the estimate leaves room for changes in either direction."* | *(Delete; keep the neutral conclusion: "We therefore find no statistically detectable relative decline in the forecast gain at banks with greater interbank exposure.")* |

---

## 5. Segmented Table Notes Schema

Split dense block table notes into short, scannable labeled paragraphs (using `*Label.*` in EN and `*标签：*` in CN):

| Purpose | English Label | Chinese Label |
| :--- | :--- | :--- |
| Core variable/sample note | `*Notes.*` | `*注：*` |
| Missing observations / sample boundaries | `*Coverage.*` | `*样本覆盖：*` |
| Pre-reform balance design & extended means | `*Balance tests.*` | `*平衡性检验：*` |
| Controls, lower-order terms, competing coefs | `*Specification.*` | `*模型设定：*` |
| Secondary magnitude conversions (SD, mean %) | `*Economic magnitude.*` | `*经济显著性：*` |
| SE clustering, CR2, WCB replications & stars | `*Inference.*` | `*统计推断：*` |
| Group definitions, bootstrap reps, baseline MSE | `*Comparison.*` | `*分组比较：*` |
| Residualization & within-group *p*-values | `*Decomposition.*` | `*斜率分解：*` |

**Heading discipline:** Keep **only 1–2 question-mark headings** across the entire paper (reserved for the signature puzzle section, e.g., *`5.1. Do provisions and loan quality disclosures still improve forecasts?`*); use concise declarative headings elsewhere.
