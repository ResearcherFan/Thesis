# Reproducible Manuscript Package Builder Architecture

Pattern for automating a zero-error short empirical paper submission package (`build_package.py`) from Stata/Python `.csv` outputs.

## 1. Pipeline Topology

```text
output/tables/*.csv   ──┐
output/figures/*.png  ──┼─► build_package.py
prose (sec1..sec5)    ──┘       │
                                ├─► Strict Assertions (Additivity, Word Count, Jargon, Citations)
                                ├─► manuscript/Working_Draft_EN_blind_review.docx (+ .pdf + .md)
                                ├─► manuscript/Title_Page_and_Declarations_EN.docx (+ .pdf + .md)
                                ├─► manuscript/Supplementary_Appendix_EN.docx (+ .pdf + .md)
                                └─► manuscript/Highlights_EN.txt
```

## 2. Automated Assertions to Bake Into Every Build Script

1. **Accounting Additivity Assertions**:
   ```python
   assert abs((ap + np_val) - ap_np) < 0.002
   assert abs((ap_np + adv) - tc_cas14) < 0.002
   assert abs((ar_nr - ap_np) - clean_net) < 0.02
   ```
2. **Word-Count & Format Gates**:
   - Strip markdown headers, equation tokens (`__EQ1__`), table/figure placeholders (`__TABLE_1__`, `__FIG_1__`), formatting markers (`*`, `~`), and pure separator dashes before counting words in `Sections 1–5`.
   - Assert `2100 <= prose_wc <= 2500`, `abs_wc <= 250`, `len(h) <= 85` per Highlight, and `"—" not in prose`.
3. **Zero Internal Jargon Guard**:
   - Assert forbidden pipeline tokens (`M2`, `fringe`, `purified`, draft tags) do not appear in rendered Markdown outputs or figure plotting scripts.
4. **1-to-1 Citation Parity Check**:
   - Extract surname and year from every entry in `refs` and assert both appear in the assembled `python-docx` paragraphs/tables (`assert not missing_refs`).
   - Pair with a manual prose check ensuring at most 1–2 citations per parenthetical claim.
5. **DOCX XML Integrity**:
   - Parse every `.xml` file inside the saved `.docx` zip archive with `xml.etree.ElementTree.fromstring` before converting via headless LibreOffice (`soffice --headless --convert-to pdf`).

## 3. Word Formatting & Typography Defaults (`python-docx`)

- **Page setup (Letter `8.5 × 11 in`)**: Main blind draft margins `0.68"` top, `0.65"` bottom, `0.75"` left/right (gives `7.00"` printable table width); Online Appendix margins `0.55"` top/bottom, `0.70"` left/right (`7.10"` printable width).
- **Booktabs tables**:
  - Top outer rule `sz=8` (`1 pt`), mid-header/panel rules `sz=4` (`0.5 pt`), bottom rule `sz=8` (`1 pt`), zero vertical borders.
  - Put `coef***\n(t-stat)` on two lines (`keep_together=True` and `cantSplit` on every table row) so parentheses never wrap awkwardly inside narrow 9- or 10-column tables.
  - Repeat multi-row column headers (`tblHeader`) cleanly and attach short spacer paragraphs (`keep_with_next=True`) between stacked sub-panels (`Panel A`, `Panel B`) sharing one top/bottom rule pair.
- **Native Word Equations (OMML)**: Build numbered display equations using a right-aligned tab stop at `7.00"` for `(1)`, `(2)` so formulas render cleanly in LibreOffice and MS Word without bitmap equation images.
- **Blind-review hygiene**: Clear `core_properties.author` and `core_properties.last_modified_by` on blind draft and appendix `.docx` files; keep all identifying author/funding/ORCID details in `Title_Page_and_Declarations`.

## 4. Visual QA Loop

After every build script update:
```bash
pdftoppm -png -r 150 manuscript/*_blind_review.pdf qa_pages/main
pdftoppm -png -r 150 manuscript/*_supplementary_appendix_EN.pdf qa_pages/supp
```
Inspect every rendered PNG via a read-only visual audit subagent checking margins, column fit, booktabs rules, figure text, orphaned headings, and blank half-pages until `VERDICT: PASS`.
