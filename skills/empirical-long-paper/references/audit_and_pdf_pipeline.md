# Automated Audit Gates & Bilingual PDF Pipeline

Companion reference for [`empirical-long-paper`](../SKILL.md).

---

## 1. Automated Pre-Release Audit Gates

Run a single Python check script over `EN MD`, `EN HTML`, `Online Appendix MD`, and `CN MD` after every milestone edit. Require **zero failures** before exporting final deliverables:

1. **Table decimal parity**: Extract every signed decimal (`[+-]?\d+\.\d+`) from pipe-table rows (excluding separator lines) and assert exact sequence equality across `EN MD`, `CN MD`, and the frozen baseline version (e.g., `467 == 467`).
2. **Parenthetical citation cap (`<= 3`)**: Match `[\(（][^()（）]*(?:19|20)\d{2}[^()（）]*[\)）]` and assert `match.count(";") + 1 <= 3`.
   - *HTML pitfall:* Always run `html.unescape()` before checking HTML so `&amp;` semicolons are not miscounted as citation separators.
3. **Bidirectional reference parity**:
   - Count references identically in `EN MD`, `CN MD` (exact text match), and `EN HTML` (`<p class="bib">`).
   - Verify every reference's first-author surname and publication year appear in both `EN` and `CN` body text (`UNCITED == []`).
4. **Prose & Humanizer hygiene**:
   - Em-dashes (`—`) in prose (outside table rows and `References`): `0`.
   - Backticks (`` ` ``): `0`.
   - Internal slang (`horse[\s-]race|赛马`, raw variable IDs): `0`.
   - Staged contrasts / AI clichés (`不是.*而是`, `并非.*而是`, `不仅.*而且`, `值得注意的是`, `显而易见`, `不容忽视`, `综上所述`, `深刻揭示`, `有力印证`, `赋能`, `底层逻辑`, `凸显`, `delve`, `tapestry`, `testament`, `pivotal`, `underscores`, `nuanced`, `multifaceted`): `0`.
   - Question-mark headings: `1` (or `<= 2`, matching planned signature section).
5. **Structural integrity**:
   - Exact expected counts for tables (`1..7`), figures (`1..3`, verifying every linked `.png` exists on disk), numbered equations (`\tag{1}..\tag{3}`), standalone unnumbered display formulas, and hypotheses (`H1..H3`).
   - Verify inline math inside Markdown pipe tables uses `\mid`, never a bare `|` (which Pandoc treats as a column delimiter).
   - Verify HTML `<nav>` anchor `href="#..."` targets all still have matching `id="..."` attributes after heading edits.
6. **First-appearance symbol & acronym completeness**:
   - Scan every inline/display math token and 2+-letter acronym in order of first appearance outside `References`. Confirm every accounting-identity term, equation index/parameter, table abbreviation (`SE`, `FE`, `pp`, `OOS`, `Cls`, `Joint`, `PreCov`, `z`), and database/standard acronym is explicitly defined at or before first use.
7. **Section 6 qualitative discipline check**:
   - Assert zero regression decimals, standard errors, $t$-values, or $p$-values in Section 6 (`re.findall(r"-?\d+\.\d+", sec6_body) == []`) across both `EN` and `CN` drafts, ensuring conclusions remain crisp qualitative economic synthesis.

---

## 2. Chinese Companion Manuscript Rules

1. **Draft from the current English master**, never patch stale Chinese versions when English narrative structure changes.
2. **Zero translationese**: Use natural, concise Chinese finance-journal prose with active subjects and varied sentence length. Keep exact analytical concepts and every numerical detail identical.
3. **Keep English references verbatim** so cross-referencing with the English master and `Online Appendix` remains unambiguous.
4. **Uniform Chinese citation formatting**: Use Chinese enumeration commas (`、`) and `和` inside narrative prose (e.g., `He、Jin 和 Wu（2025）`), matching fullwidth Chinese parentheses `（...）` around inline citations while keeping APA English punctuation inside parenthetical author-year lists (e.g., `（Chen et al., 2018; Huang, Chen, & Lu, 2026）`).
5. **Chinese translation-smell cleanup & scope-separated acronyms**: Eliminate excess `的`, unnecessary `被` passives, `进行 + 动词`, `在……的同时`, `使得……成为可能`, and long English-style pre-modifying clauses. Check acronym definitions separately across three independent scopes (English Abstract, Chinese Abstract, and Body), ensuring first-use definition once per scope.

---

## 3. Pandoc + Headless Chrome Chinese PDF Pipeline

Prefer `pandoc --mathml --embed-resources` + Google Chrome `--headless=new --print-to-pdf --no-pdf-header-footer` for crisp, 100%-offline A4 Chinese PDFs with embedded vector figures and selectable CJK text.

### Known Rendering Traps & Verified Fixes

1. **Broken combining tilde accents in Chrome MathML (`\widetilde{LLP}` / `\widetilde{Loss}`)**:
   - *Symptom:* On macOS without `STIX Two Math`, Pandoc emits `<mover><mrow>...</mrow><mo accent="true">̃</mo></mover>`, which Chrome renders as a tiny shifted dot instead of a wide tilde.
   - *Fix:* Post-process Pandoc HTML before Chrome prints to PDF: replace each multi-letter tilde `<math>` node (matched strictly within a single `<math>...</math>` using `(?:(?!</math>).)*?` against its LaTeX `<annotation>`) with a CSS-positioned inline `<svg>` wide tilde wave over italic HTML text. Assert `0` leftover `<mover>` tags before calling Chrome.
2. **Detached table notes across page breaks**:
   - *Fix:* Group consecutive segmented note paragraphs (`*注：*`, `*样本覆盖：*`, `*平衡性检验：*`, etc.) inside `::: {.table-notes}` (`break-inside: avoid;`). For compact dual-panel tables (e.g., Table 6), wrap title + Panel A + Panel B + `.table-notes` inside `:::: {.keep-block}` (`break-inside: avoid;`) with slightly tightened cell padding (`2.0pt 3.2pt`).
3. **Awkward CJK/table wrapping**:
   - Add `white-space: nowrap;` on short rightmost headers (e.g., `调整后 R²`) and numeric columns.
   - Widen descriptive first columns (`44%–45%`) so closing parentheses `)` / `%)` do not orphan onto a second line.
   - Wrap tokens like `（%）`, `标准化`, `百分点`, and short parenthetical stats (`（p = 0.312）`) in `<span class="nb">...</span>` (`white-space: nowrap;`).
   - Fix Pandoc spacing quirks in `\text{...}` (e.g., `lower-order &amp;competing terms` → `lower-order &amp; competing terms`).
4. **Pagination & headers**:
   - Suppress page number on page 1 (`@page :first { @bottom-center { content: none; } }`) and place centered page numbers in the bottom margin on pages 2+.
   - Always pass `--no-pdf-header-footer` to Chrome so date/URL chrome strings never appear.
   - Format references with hanging indents (`padding-left: 2em; text-indent: -2em;`).

---

## 4. Subagent-Delegated Visual QA Protocol

Never load 15–20 rendered PDF page PNGs into a long main session (cache-busting TTFT cliff). Always:

1. Export PDF pages to scratch PNGs: `pdftoppm -png -r 140 output.pdf scratch/pdf_pages/page`.
2. Invoke a read-only `research` subagent to inspect all pages (or all modified + downstream pages on incremental updates) using `MediaResolution: "medium"` generally and `"high"` on dense equations/SVG accents/tables.
3. Require a **text-only** structured report checking: (a) MathML/SVG accents & raw LaTeX leaks, (b) table overflow/wrapping, (c) figure sharpness/captions, (d) orphaned headings/split table notes/blank gaps, (e) page numbering, and (f) references/hanging indents.
4. Fix any `NEEDS FIX` item, rebuild PDF + PNGs, and re-verify before delivery. Final release requires **`PASS`**.
