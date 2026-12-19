# Round 41: Anonymous Blind *Cryptologia* Referee #1 Report on `PAPER_DRAFT_CRYPTOLOGIA.tex`

- **Document Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r41_opus55_blind_journal_referee_report.md`
- **Manuscript Reviewed:** [PAPER_DRAFT_CRYPTOLOGIA.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex`, `77.8` KB, `~9,025` body words, `13` figures, `3` tables, `62` cited keys / `68`-entry `.bib`)
- **Role:** Independent Anonymous Referee #1 (*Cryptologia* Double-Blind Review)
- **Executed on:** `Started on Claude Opus 5.5 (High); completed on Gemini Neon (High)` *(initial caption audit, PCA discrepancy discovery, and manuscript metrics on Claude Opus 5.5 High; final referee synthesis and post-rebuild alignment on Gemini Neon High)* — transparently disclosed per `#497` / `#538` / `#540`.
- **Date:** 2026-12-19

---

## Editorial Recommendation: **MAJOR REVISION**

This manuscript addresses a genuinely neglected forensic cryptology problem — the 1999 Ricky McCormick notes — with far greater empirical rigor than the existing blog and popular-press literature. Its core scientific argument (that the two sheets are not a recoverable cipher or ordinary phonetic prose, but a vernacular low-literacy cued-recall pocket record executed through suffix-stamped *Schriftgrafik* mechanics) is well-supported by converging negative-cryptanalysis, statistical, and paleographic tests.

However, the manuscript is **not yet ready for acceptance in its present form**. It reads like a compressed internal research campaign log rather than a cohesive *Cryptologia* article: it is overlong (`~9,025` body words), over-packed with `13` dense multi-panel figures (`45+` subpanels) and `148` inline `p`-values, cluttered with `59` unexplained internal tracking codes (`H###`, `E##`, `Suite ##`, `Round ##`), contains a live figure-vs.-code pipeline mismatch on Figure 1 (`81.7%` vs. `83.3%`), carries an outdated campaign-wide FDR denominator (`42` endpoints frozen mid-study), and still includes one ungrounded narrative gloss (`$250 half-month SSI` attached to an OOV monster) that contradicts the authors' own statistical ceiling. All of these defects are fixable, and resolving them will turn an impressive technical compendium into a publishable landmark paper.

---

## 1. Substantive Scientific Strengths

1. **First Case-Sensitive Diplomatic Corpus & Public Transcription Audit (Section 2.2):** Sourcing the March 2011 150-DPI (`Q = 6.67`) FBI gallery scans and April 2011 Quantico broadcast stills, publishing a machine-readable `187`-token dataset, and quantifying why five 2011–2026 online transcriptions suffer `15.5%–19.0%` case-sensitive CER (erasing the `n`/`N` split in `0/5` public versions) is a lasting methodological contribution to historical cryptology.
2. **Genuine Human-Writer Calibration Under ANSI/ASB `070-22` (Section 4.4, Table 2):** Benchmarking single-hand unity against `N = 8` real adult all-caps NIST SD19 writers at matched `150 DPI` and `sw/H = 0.240` stroke-width parity using strictly independent letter-level tests (`13/13` strict-uppercase wins, `p = 2.44 × 10⁻⁴`, `AUC = 0.981`) eliminates the two classic sins of amateur handwriting studies (font controls and pairwise pseudo-replication), while commendably holding external attribution to McCormick *Inconclusive* under ANSI/ASB `070-22`.
3. **Strong Positive Controls & Out-of-Sample Model Validation (Sections 4.1, 4.5, 4.7):** Recovering *Zodiac Z340*'s `(1,2)` transposition stride blindly at `d = 19` (`p = 0.0020`) via `I_shuf(d)`, benchmarking against `N = 15` real historical Freedmen's Bureau semi-literate AAVE letters alongside modern Adult Basic Education spelling literature, testing a 10-scalar generative simulator in strict cross-page out-of-sample transfer (`15/17` strictly emergent matches on `P1 → NOTES`), and pre-registering a 4-trigger falsification protocol for the 4–5 unreleased FBI `Q3` pages (`Table 3`) set a high bar for negative cryptanalysis.
4. **Transparent Self-Correction:** Explicitly withdrawing photocopy-unverifiable stroke-order, loop-direction, and smudge-substance claims, correcting the alphabetical-dictionary Zipf-prior bug in the Shannon/Fano bound, and incorporating Sellke–Bayarri–Berger (2001) Bayes-factor calibration demonstrate welcome epistemic discipline.

---

## 2. Major Issues Requiring Revision Before Acceptance

### Major Issue 1 (Presentation & Self-Containment): Remove Internal Campaign Jargon (`59` Tracking Codes)
An automated audit of `PAPER_DRAFT_CRYPTOLOGIA.tex` finds **`40` inline `\texttt{H###}` hypothesis codes**, **`12` `Suite` numbers**, **`7` `\texttt{E##}` errata IDs** (e.g., `\texttt{E35}`, `\texttt{E36}`, `\texttt{E37}`, `\texttt{E30--E32}`), and **`2` `"Round 26--35"` references** embedded directly in prose and figure captions. To an external *Cryptologia* reader, `H118`, `E36`, `Suite 47`, and `Round 26–35` are opaque internal project tags.
- **Required revision:** Remove ALL `H###`, `E##`, `Suite ##`, and `Round ##` identifiers from the main manuscript prose, abstract, and figure captions. Refer to findings by meaningful descriptive section/table pointers (e.g., *"Section 4.7"*, *"Table 2"*, *"Supplementary Table S1"*), and confine the full `H01–H148` / `Suite 1–52` crosswalk strictly to an Online Supplementary Appendix.

### Major Issue 2 (Length, Readability & Figure Redundancy): Prune From `9,025` Words & `13` Figures to `~6,500–7,200` Words & `6–8` Main Figures
At **`9,025` body words**, **`13` dense multi-panel figures (`45+` subpanels)**, and **`148` inline `p`-values**, the Results section currently reads like an exhaustive bulleted catalog rather than a focused journal argument. Worse, several figures duplicate each other or carry conflicting conventions:
- **Redundant Bayesian panels:** Figure 11 Panel C and Figure 13 Panel D2 both display Sellke–Bayarri–Berger calibrated Bayes factors for the same model comparison.
- **Conflicting baseline-slope sign conventions:** Figure 6 Panel A plots `NOTES` sitting slopes in image-`y`-down coordinates (`Sit 1` `-2.16°`, `Sit 2` `+1.57°`, `Sit 3` `-1.15°`), whereas Figure 13 Panel C plots the exact same lines in substrate-calibrated Cartesian-`y`-up coordinates (`Sit 1` `+0.42°`, `Sit 2` `-2.14°`, `Sit 3` `+0.73°`). Showing opposite signs for the same physical lines across two main-text figures will confuse readers and referees alike.
- **Required revision:** Trim redundant prose to `~6,500–7,200` words; retain `6–8` high-impact, non-overlapping main figures (e.g., `fig1` [rebuilt from Suite 17], `fig3` [rebuilt CC-BY], `fig5`, `fig7` [rebuilt static-2D], `fig8` [updated badge], `fig9`, `fig10`, `fig13`), move `fig2`, `fig4`, `fig6`, `fig11`, and `fig12` to Online Supplementary Figures `S1–S5`, and summarize secondary `p`-values in a compact Results Summary Table.

### Major Issue 3 (Reproducibility Pipeline Governance): Single Deterministic Figure-to-Suite Manifest & Monte Carlo Seed Sync
Audit of `reproduce_output.txt` (Suite 17, L145) against the earlier `fig1_world_cryptograms_pca.png` (`r13_world_cryptograms.md`, `81.7%` 2D variance vs. Suite 17 `83.3%` variance) demonstrated how easily standalone figure scripts can drift from the master reproduction suite (a split closed for `fig1` in Round 41, while a minor Monte Carlo seed discrepancy persists on working-memory chunking `H147`: `reproduce_output.txt` Suite 52 outputs `p = 0.0068 / 0.0002`, whereas the manuscript text cites `p = 0.0064 / 0.0001`).
- **Required revision:** Ship a single deterministic `reproduce_all_figures.py` manifest (or embed every figure call inside `reproduce_all_findings.py`) with fixed RNG seeds so every plotted number across all main/supplementary figures is guaranteed to match the archived `reproduce_output.txt` identically, and sync the manuscript's working-memory `p`-values to Suite 52 (`p = 0.0068 / 0.0002`).

### Major Issue 4 (Internal Epistemic Contradiction): Remove Ungrounded `$250 Half-Month SSI` Gloss on `L30 1/2 mUNDDLSE` & Soften `"Proves"` Language
In Pillar 7 (L286), the authors correctly classify `mUNDDLSE` as one of six zero-match OOV monsters (`3B_OOV`), and in their own plain-English reader (`E42`) they explicitly withdrew ungrounded SSI-payday interpretations of `L30 1/2 mUNDDLSE`. Yet Pillar 8 (L315) of `PAPER_DRAFT_CRYPTOLOGIA.tex` still reads: *"and `\texttt{1/2 mUNDDLSE}` (\$250 half-month SSI context around June 1 / June 15 / July 1)."* Attaching a specific dollar amount and payday narrative to an unrecoverable OOV string undercuts the manuscript's otherwise strict evidential boundary.
- Additionally, five occurrences of `"prove"`/`"proves"`/`"proving"` (e.g., L167 `"proves that only N/n and R"`, L258 `"proving zero higher-order residual structure"`, L373 `"NIST SD19 proves internal single-hand unity"`) and one `"shatter"` should be softened to standard forensic/statistical phrasing (*"supports"*, *"indicates"*, *"is consistent with"*, *"provides strong evidence for"*).
- **Required revision:** Delete the `"$250 half-month SSI context around June 1 / June 15 / July 1"` parenthetical on L315 (leaving `1/2` strictly as a printed fractional format beside `Hm CRE n mRE` and `D-W-m/Y`) and moderate all five `"prove(s)"` assertions.

### Major Issue 5 (Statistical Multiplicity): Recompute Campaign-Wide `BY-FDR` Including Rounds 26–40 Endpoints
Section 3.1 (L121) and Pillar 9 report Benjamini–Yekutieli FDR survival (`38/42 = 90.5%`, `m = 91, H_91 = 5.09`) computed on the endpoint set frozen around Round 25. Since then, the manuscript has incorporated ~`15–20` additional hypothesis families (exact CTW, Clements SSP, 24-letter allographs, Lin–Tegmark `I(d)`, Fiedler spectral clustering, optical-confusion Mantel, repeat-stability profile BF, overwrite permutations, Freedmen's Bureau AAVE, highway/NANPA/Box-3 numerics, columnar alignment, geminate suppression, baseline curvature `#1/136`, articulatory minimal pairs, `CORE_6` Markov syntax, and working-memory chunking). Leaving those new tests outside the global `BY-FDR` table creates an obvious cherry-picking appearance for statistical referees.
- **Required revision:** Re-run the `BY-FDR` audit across the complete final set of primary statistical endpoints reported in the manuscript (updating `m` and reporting both the original `42`-endpoint audit and the complete final `BY-FDR` survival rate).

### Major Issue 6 (Model Interpretation & Caveat Calibration): Clarify `M_E / M_D` Sensitivity & Toy Status of the Cued-Recall ROC Simulator
Two model-interpretation claims need clearer framing:
1. Under Sellke–Bayarri–Berger calibration (`Section 4.7`), `M_E` decisively defeats cipher (`1,362.5×`), plain English (`1,224.2×`), and foreign (`13,265×`) rivals even at `κ = 0.25`, **but against topic-flat *Schriftgrafik* `M_D`**, the hostile zero-judgment SBB Bayes factor drops to **`2.72×`** at `κ = 0.25` (barely *"worth a bare mention"* on Kass & Raftery's 1995 scale). The text should state plainly that while *Schriftgrafik* (`M_D ∪ M_E`) is overwhelmingly established over ciphers/English/foreign languages, the narrower distinction between *cued-recall pocket diary (`M_E`)* and *topic-flat Schriftgrafik (`M_D`)* rests on moderate-to-strong calibrated evidence (`75.5×` at `κ = 0.50`, `8.7×` at `κ = 0.25`; `7.39× / 2.72×` hostile) that awaits decisive confirmation from unreleased `Q3`.
2. In Pillar 8, the Author-vs.-Stranger cued-recall ROC simulator relies on arbitrary hand-set cue weights (`w_box = 8, w_tmpl = 6, w_pos = 5`). While the authors note this dependence, the resulting `"83.9% empirical replay at K = 31"` should be explicitly labeled an *illustrative sensitivity demonstration*, not an empirical measurement of McCormick's actual recall accuracy.

---

## 3. Minor Issues & Technical Verification Nits

1. **Uncompiled LaTeX Verification:** While pure 7-bit ASCII, brace balance, environments, and `62/62` citekey resolution are cleanly verified, the authors should run a full `pdflatex + bibtex + pdflatex + pdflatex` compile in TeX Live before ScholarOne upload to catch any overfull `\hbox`, `booktabs` width overflows in Table 2 (`9` columns at `12pt` double-spaced), or float-queue pile-ups across 13 figures.
2. **Stale Raster Badges on Remaining Unrebuilt Plates:** As documented in the authors' own `13`-plate audit, `fig8` Panel D still prints `"34/34 closed / 32 Suites"` (vs. `43–44` errata / `52` suites in text), and `fig9` Panel C/D retain pre-tightening wording on `H102` subvocalization and `H103` `S` packing. Either refresh `fig8` Panel D or move `fig8`/`fig9` notes cleanly into captions.
3. **Privacy / House-Style Check on State Inmate ID & Living Relatives:** The main text cites McCormick's Missouri Department of Corrections ID (`#503506`) three times alongside names of living family members reported in *Riverfront Times* (2012). Confirm with the *Cryptologia* editorial office whether keeping `#503506` solely in the public-records archival appendix (rather than repeating it in the main article body) better fits Taylor & Francis privacy guidelines.
4. **Abstract Word Count Check:** The ScholarOne abstract is currently `243` words (cleanly inside the `250`-word cap) — verify it stays `≤ 250` words after incorporating any Major Revision updates.
5. **Typography Polish:** Three occurrences of `"cleanly"` (mild filler adverb) and minor hyphen/en-dash inconsistencies in inline ranges can be smoothed in copyediting.

---

## 4. Concrete Numbered Revision Checklist for the Authors

| # | Priority | Target | Concrete Revision Action |
| :-: | :---: | :--- | :--- |
| **1** | **Major** | Full `.tex` / `.md` | Strip all `40` `H###`, `12` `Suite`, `7` `E##`, and `2` `Round` internal codes from main text and captions; move crosswalk to Supplementary Table S1. |
| **2** | **Major** | Structure & Figures | Tighten body from `9,025` → `~6,500–7,200` words; consolidate `13` main figures to `6–8` non-redundant main plates (`fig2, fig4, fig6, fig11, fig12` → Supplement); unify baseline-slope sign convention across all retained figures. |
| **3** | **Major** | Reproducibility Pipeline | Ship a single deterministic figure-to-Suite manifest with fixed RNG seeds so no figure can drift from `reproduce_output.txt` (closing the class of `fig1` split fixed in Round 41), and sync `H147` `p`-values to Suite 52 (`0.0068 / 0.0002`). |
| **4** | **Major** | Pillar 8 L315 + Prose | Remove ungrounded `"$250 half-month SSI context around June 1 / June 15 / July 1"` from `L30 1/2 mUNDDLSE`; soften `5` `"prove(s)"` and `1` `"shatter"` occurrences. |
| **5** | **Major** | Section 3.1 & Pillar 9 | Recompute campaign-wide `BY-FDR` across the complete final set of primary quantitative endpoints (including post-Round-25 tests) rather than freezing at `42` endpoints. |
| **6** | **Major** | Pillars 7 & 8 | Explicitly distinguish overwhelming evidence for *Schriftgrafik* (`M_D ∪ M_E`) from moderate-to-strong SBB evidence for `M_E` vs. `M_D` (`75.5× / 8.7×`, hostile `2.72×` at `κ = 0.25`); label `H88` `"83.9% replay"` as an illustrative weight-conditional model. |
| **7** | **Minor** | Build & Plates | Run live `pdflatex + bibtex` build check (inspect Table 2 width & float placement); update `fig8` Panel D badge (`34/34` / `32` → current); check T&F house style on `#503506` placement; preserve `≤ 250`-word abstract. |

---

## 5. Bottom-Line Assessment

This is a serious, original, and admirably self-critical study that advances negative cryptanalysis beyond informal skepticism into reproducible quantitative methodology. Executing Revisions `#1–#6` will remove every remaining internal-campaign artifact, lock all figures and Monte Carlo seeds to a single deterministic manifest, remove the lingering `L30` SSI gloss, and produce a tight, high-impact *Cryptologia* article.
