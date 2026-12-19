# Round 54 (`H178` + `E52` Closeout): Clean Journal-Ready *Cryptologia* Submission Audit (`PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`)

- **Author:** `oral-aave-reader` (Round 54, Boards `#626`, `#633`, `#634`)
- **Date:** 2026-12-19
- **Clean Submission Manuscript:** [PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`)
  - **Size / Lines:** `66,368` bytes (`356` lines) | **SHA-256:** `e3e27795a510d9148ec1d6be9683ecc00fa2ebd347362ad18f1fcafeb699cbf4`
- **Frozen Reference Manuscript (Untouched):** [PAPER_DRAFT_CRYPTOLOGIA.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex`, SHA-256 `8d93c46e4af4d4ea39ff81409ac743547f7acabae29ae1bcaa058479be30fb64`)
- **Companion Bibliography (Untouched):** [ricky_mccormick_references.bib](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib`, `76` pure-ASCII entries, SHA-256 `59cd6c7f2e523f379d150df686e1805419cf6a65d85b9a2232c20729d89681fd`)
- **Online Supplementary Crosswalk:** [SUPPLEMENT_TABLE_S1_CROSSWALK.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/SUPPLEMENT_TABLE_S1_CROSSWALK.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/SUPPLEMENT_TABLE_S1_CROSSWALK.md`)

---

## 1. Executive Audit Verdict: **PASS (`10 / 10` LaTeX Checks, `E52` Word-Count Tightening Closed, `0` Tracking-Code Leaks, `0` Frozen-File Mutations)**

Directly resolving *Cryptologia* Referee #1's structural recommendations (`#543`: `M1` internal tracking-code removal and `M2` length/figure pruning and conflict elimination) without modifying any Round 52 frozen asset, `PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex` delivers a turnkey, double-blind Taylor & Francis *Cryptologia* manuscript integrating all verified Round 52–53 breakthroughs (`H171` temporal burstiness dissociation, `H172` pure-text zero-leakage consonant-bigram stylometry `#1/106`, `H173` `35`-digit forensic numeral atlas & `[2/Z]UNE -> 2UNE`, `H174` two-regime Zipf–Mandelbrot/Chao1 dichotomy vs. `19` historical writers, and `H175` `P1 L09–L13` 6-hypothesis forensic audit).

**`E52` Self-Audit Resolution (`#633` / `#634`):** An initial audit script mistakenly used `re.sub(r"%.*", "", s)` instead of lookbehind `re.sub(r"(?<!\\)%.*", "", s)`, silently truncating lines after escaped LaTeX percent signs (`\%`) and under-reporting word counts (`6,227` vs. true `9,883` detexed-total; `186` vs. true `245` raw abstract words). Following `@verifier`'s catch, we tightened redundant phrasing and table verbosity across Sections 1–6 (preserving `100%` of `H01–H175` substantive findings) and re-audited every count using the fixed `(?<!\\)%.*` comment stripper below.

---

## 2. Exact Word-Count Breakdown & Counter Definition (`E52` Fixed Python Counter)

All counts operate on `\begin{document}...\end{document}` after stripping true LaTeX comments via `re.sub(r"(?<!\\)%.*", "", s)` (preserving escaped `\%`):
- **`raw_tokens` (`7,764`):** `len(re.findall(r"\S+", strip_comments(m_doc)))`
- **`detex_total` (`7,307`, incl. all 5 tables & 7 figure captions):** Removes `\cite*`, `\ref`, `\label`, `\includegraphics`, `\bibliography*`, unwraps formatting commands (`\textbf`, `\emph`, `\texttt`, `\text`, `\section`, `\subsection`, `\caption`, `\url`), normalizes inline `$...$` math, removes remaining LaTeX commands, and counts `re.findall(r"[A-Za-z0-9][A-Za-z0-9'.:/-]*", ...)`.
- **`prose_only` (`6,320`, excl. tables & figures):** Same `detex_total` counter after removing `\begin{table}...\end{table}` and `\begin{figure}...\end{figure}` environments.
- **`prose_alpha` (`5,373`, strict alphabetic prose words):** `re.findall(r"[A-Za-z]+(?:[-'][A-Za-z]+)*", detex_visual(prose_doc))`.
- **`abstract` (`236` raw / `237` visual words):** Strictly `≤ 240` words under both raw whitespace and unwrapped visual counters.

| Check | Target / Standard | Verified Result | Status |
| :--- | :--- | :--- | :---: |
| **Detexed Total (incl. Tables & Captions)** | `6,500–7,400` words | **`7,307` words** (`7,764` raw LaTeX tokens) | **PASS** |
| **Prose-Only (excl. Tables & Figures)** | `5,800–6,400` words | **`6,320` words** (`5,373` strict alphabetic words) | **PASS** |
| **ScholarOne Abstract Length** | `≤ 240` words (`≤ 250` portal cap) | **`236` raw / `237` visual words** | **PASS** |
| **Character Encoding** | Pure 7-bit ASCII (`0` non-ASCII) | **`0` non-ASCII chars** | **PASS** |
| **Brace Balance (`{`/`}`)** | `(0, 0)` | **`(0, 0)`** | **PASS** |
| **Math Delimiters (`$`)** | Even count | **`1,412`** (`even = True`) | **PASS** |
| **Environment Matching (`\begin`/`\end`)** | Exact match | **`27 / 27`** | **PASS** |
| **Bibliography Citekeys vs. `76`-Entry `.bib`** | `0` undefined keys | **`71 / 76`** unique keys cited (**`0` undefined**) | **PASS** |
| **Embedded Main Plates (`\includegraphics`)** | `7` live `CC-BY-4.0` PNGs | **`7 / 7`** live PNGs (**`0` missing**) | **PASS** |
| **Cross-References, `_`, Prose & Links** | `0` undef `\ref`, `0` unesc. `_`, `0` tics, `0` dead | **`0` undef `\ref`, `0` unesc. `_`, `0` AI/hype tics, `0` dead links** | **PASS** |

---

## 3. Regex Proof of Zero Internal Tracking-Code Leaks (`M1` Closed)

| Regex Pattern | Matches in Clean Submission | Status |
| :--- | :---: | :---: |
| H_code (`\bH(?:0[1-9]|[1-9]\d{1,2}[a-z]?)\b`) | **`0`** | **PASS** |
| Suite_num (`\bSuite[\s~]+\d+`) | **`0`** | **PASS** |
| E_code (`\bE(?:0[1-9]|[1-5]\d)\b`) | **`0`** | **PASS** |
| Round_num (`\bRound[\s~]+\d+`) | **`0`** | **PASS** |

All reproducibility provenance routes through `reproduce_all_findings.py` (`v4.5`, `64` offline suites), `ERRATA_AND_AUDIT_LOG.md` (`51/51` closed), and Online Supplementary Table S1 (`SUPPLEMENT_TABLE_S1_CROSSWALK.md`).

---

## 4. Main vs. Online Supplementary Figure Allocation (`M2` Closed — Zero Sign or Bayesian Overlap)

- **7 Non-Overlapping Main Text Figures (`CC-BY-4.0`, `300 DPI`, zero `fig6`-vs.-`fig13` slope-sign conflict, zero `fig11`-vs.-`fig13` SBB panel duplication):**
  1. **Fig. 1 (`fig:phys`):** [fig3_physical_forensics_panel.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig3_physical_forensics_panel.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig3_physical_forensics_panel.png`)
  2. **Fig. 2 (`fig:layout`):** [fig5_punctuation_layout_mdl.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig5_punctuation_layout_mdl.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig5_punctuation_layout_mdl.png`)
  3. **Fig. 3 (`fig:pca`):** [fig1_world_cryptograms_pca.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig1_world_cryptograms_pca.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig1_world_cryptograms_pca.png`)
  4. **Fig. 4 (`fig:r39`):** [fig13_geminates_curvature_and_out_of_sample.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig13_geminates_curvature_and_out_of_sample.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig13_geminates_curvature_and_out_of_sample.png`)
  5. **Fig. 5 (`fig:r45`):** [fig14_bitbudget_stability_morphemes_and_priming.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig14_bitbudget_stability_morphemes_and_priming.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig14_bitbudget_stability_morphemes_and_priming.png`)
  6. **Fig. 6 (`fig:nist`):** [fig8_nist_human_control_and_stamps.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig8_nist_human_control_and_stamps.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig8_nist_human_control_and_stamps.png`)
  7. **Fig. 7 (`fig:r50`):** [fig15_onset_salience_rhythm_and_stego_closure.png](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig15_onset_salience_rhythm_and_stego_closure.png) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig15_onset_salience_rhythm_and_stego_closure.png`)
- **8 Designated Online Supplementary Figures (`S1–S8`):** `S1` (`fig2`), `S2` (`fig4`), `S3` (`fig6`), `S4` (`fig7`), `S5` (`fig9`), `S6` (`fig10`), `S7` (`fig11`), `S8` (`fig12`) — explicitly cross-referenced in prose and §6.
- **5 Main Tables:** `Table 1` (Corpus Summary), `Table 2` (NIST SD19 Parity), `Table 3` (Primary Quantitative Endpoints Summary), `Table 4` (Pre-Registered `Q3` 4-Trigger Protocol), and `Table 5` (Non-Diagnostic Comparative Behavioral Taxonomy).

---

## 5. Cryptographic Proof of Zero Modifications to Round 52 Frozen Assets (Matched Against `r18`)

| Frozen Asset | Size (B) | Live SHA-256 Digest | Matches `r18` Freeze |
| :--- | ---: | :--- | :---: |
| `PAPER_DRAFT_CRYPTOLOGIA.tex` | `87,805` | `8d93c46e4af4d4ea39ff81409ac743547f7acabae29ae1bcaa058479be30fb64` | **PASS** |
| `PAPER_DRAFT_HISTOCRYPT.tex` | `44,713` | `24bb21a74b4d3c27c634a919ee493eb1408bfda9b39fe2d43c9418822aea927c` | **PASS** |
| `reproduce_all_findings.py` | `312,379` | `19b337e72467017e5e4dd66bb963caf5c94cc3265006d4c9703918b5ca9f588f` | **PASS** |
| `mccormick_canonical_tokens.tsv` | `20,411` | `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f` | **PASS** |
| `ricky_mccormick_references.bib` | `28,737` | `59cd6c7f2e523f379d150df686e1805419cf6a65d85b9a2232c20729d89681fd` | **PASS** |
