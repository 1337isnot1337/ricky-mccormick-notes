# Round 39: Journal & Conference Submission Cover Letters, Mandatory Portal Statements, and Artifact Evaluation Appendix

- **Document Path:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r39_submission_cover_letters_and_statements.md`
- **Author:** `oral-aave-reader` (Round 39, Board `#515`; Stage 56B Final `H180` Atomic SHA-256 Sync, Board `#641`, by `stlouis-local`)
- **Date:** 2026-12-19
- **Target Portals:** *Cryptologia* (Taylor & Francis / ScholarOne Manuscripts) and *HistoCrypt* (Linköping University Electronic Press / ACL 2-Column Conference Proceedings)
- **Companion Manuscripts & Archive:**
  - *Cryptologia* Primary Clean Submission LaTeX (`7,307` total / `6,320` prose words, `236w` abstract, `0` tracking codes): [PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`)
  - *Cryptologia* Archival Monograph LaTeX & Markdown: [PAPER_DRAFT_CRYPTOLOGIA.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.tex`) · [PAPER_DRAFT_CRYPTOLOGIA.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.md`)
  - *HistoCrypt* LaTeX & Markdown: [PAPER_DRAFT_HISTOCRYPT.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.tex`) · [PAPER_DRAFT_HISTOCRYPT.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_HISTOCRYPT.md`)
  - Bibliography (`76` pure-ASCII entries): [ricky_mccormick_references.bib](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ricky_mccormick_references.bib`)
  - Errata Ledger (`52/52` closed `E01–E52`): [ERRATA_AND_AUDIT_LOG.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ERRATA_AND_AUDIT_LOG.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/ERRATA_AND_AUDIT_LOG.md`)
  - Offline Reproducer (`v4.6`, `71` suites / `64` `--no-image`): [reproduce_all_findings.py](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py`)

---

## Part 1: *Cryptologia* (Taylor & Francis / ScholarOne Manuscripts)

### 1.1 Cover Letter to the Editors (`≤ 500` Words)

<!-- COVER_LETTER_START -->
Dear Editors of *Cryptologia*,

We submit our full-length research article, *"Vernacular Cued-Recall Schriftgrafik in the 1999 Ricky McCormick Notes: Negative Cryptanalysis, NIST SD19 Writer-Unity Calibration, and a Pre-Registered Protocol for Unreleased Evidence,"* for double-blind peer review in *Cryptologia*.

Recovered on June 30, 1999 from the trouser pockets of Ricky C. McCormick near West Alton, Missouri and released by the FBI Cryptanalysis and Racketeering Records Unit (CRRU) in March 2011, the two handwritten pages (`P1` and `NOTES`; 31 lines, 760 alphabetic characters) have drawn wide public attention but have never received a peer-reviewed quantitative evaluation. We use the case as a methodological study in negative cryptanalysis and forensic document analysis for short unsolved manuscripts.

Our study contributes five verified results across 180 campaign entries (`H01–H180`: 160 empirical + 20 artifact/QA) and 71 offline suites (`reproduce_all_findings.py` v4.6):

1. **Canonical Corpus & Public Transcription Audit:** Working from byte-exact March 2011 150-DPI (`Q = 6.67`) FBI gallery scans and April 2011 Quantico footage, we publish a machine-readable diplomatic dataset (`mccormick_canonical_tokens.tsv`: 187 unified / 191 sub-tokens) and show that five 2011–2026 online transcriptions suffer 15.5%–19.0% case-sensitive error from flattening 93 lowercase `n, m, v` glyphs, erasing the `n`/`N` split (`p = 1.08 × 10⁻⁸`).
2. **Negative Cryptanalysis & Out-of-Sample Modeling:** Manual ciphers, shorthands, 24 languages, steganography (`46.40` b residual case ceiling), blind phrase islands (`0/151`), run-on compounds (`0/6` OOV), Wayner mimicry (`BER = 49.9%` on one slip), and four domain theories (`0/4`) fail controls. Context-Tree Weighting (`CTW D = 0..6`), Lin–Tegmark mutual information (blindly detecting *Zodiac Z340* at `d = 19, p = 0.0020`), blind 2-part MDL morpheme recovery (`11/11` spaced, `8/8` unspaced), and a 10-scalar out-of-sample *Schriftgrafik* simulator (`15/17` emergent `P1 → NOTES`) converge on suffix-stamped pseudo-official notation.
3. **Human-Writer, Stylometric & Real-AAVE Calibrations:** Under 150-DPI stroke-width parity against eight adult NIST SD19 writers (`1,037` glyphs), letter-level tests (`13/13` wins, `p = 2.44 × 10⁻⁴`, `AUC = 0.981`) and zero-leakage consonant-bigram stylometry (`#1/77, z = −4.18`) support internal single-hand unity under ANSI/ASB Standard `070-22` photocopy limits, while external attribution remains Inconclusive pending Missouri DOC exemplars. Comparison against 15 Freedmen's Bureau AAVE letters (`0/15` overlap) separates *Schriftgrafik* from phonetic prose.
4. **Decipherment Ceiling & Model Comparison:** Uniform-prior channel analysis yields a Fano error floor of `P_e ≥ 88.0%–95.9%` (`479–795` bits), Sellke–Bayarri–Berger upper-bound Bayes factors (with LOO and Gunel–Dickey checks) favor `M_E` over all rivals, and campaign BY-FDR (`m = 180`) retains `63/76` endpoints (`76/76` BH-FDR).
5. **Pre-Registered Falsification Protocol:** Because FBI FOIA files document 4–5 unreleased `Q3` pages (`Items #13, 14, 16, & 35`), we pre-register a 4-trigger falsification test (`ROC-AUC = 1.000`).

The primary clean submission (`PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`, pure 7-bit ASCII, `7,307` total / `6,320` prose words, `236`-word abstract, `0` internal tracking codes, backed by `16` `CC-BY-4.0`-clean 300-DPI plates, `76`-entry BibTeX, and `52/52` closed errata) is original, unpublished, and not under consideration elsewhere. Thank you for considering our submission.

Sincerely,  
[Author Name(s) — Redacted for Double-Blind Review]
<!-- COVER_LETTER_END -->

---

### 1.2 Data Availability Statement (ScholarOne Portal Field)

All canonical tabular data, statistical verification code, bibliography records, and original publication plates supporting this study are prepared for open-access deposit (Zenodo / OSF; `CC-BY-4.0` for tables, text, and original figures; `MIT` for scripts and HTML5 viewer):

- **Canonical Diplomatic Corpus:** `mccormick_canonical_tokens.tsv` (`20,411` B, 187 unified / 191 sub-tokens × 21 columns; SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`).
- **Offline Zero-Network Reproducer:** `reproduce_all_findings.py` (`v4.6`, `71` live suites / `64` `--no-image` suites; `332,013` B, SHA-256 `0058d0829af50cbddc44ca98cc40cbcf836dfa10bdbb7f96764c25100e8426ba`), paired with logged reference output `reproduce_output.txt` (`48,564` B, SHA-256 `25357f738e86ffafc7d3f380a02a0a83804d987635ad329661e8b580592aac74`) and the `44`-file public Zenodo/OSF deposit manifest `r27_submission_and_replication_guide.md`.
- **Interactive Offline Explorer, Manuscripts & Bibliography:** Zero-CDN HTML5 viewer `mccormick_explorer.html` (`187` tokens, `180` entries, `16/16` `CC-BY-4.0` plates; `371,012` B, SHA-256 `28ba655e6275864667ebbe3e144553f935a08c54bdd08f67681e4a1e73415229`), pure-ASCII `ricky_mccormick_references.bib` (`76` entries; `28,737` B, SHA-256 `59cd6c7f2e523f37b6151284c0012ebf199aaf4a69cea1b145c9406448b7bd2b`), primary clean *Cryptologia* submission `PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex` (`66,368` B, `7,307` total / `6,320` prose words, `236w` abstract, `0` tracking codes, SHA-256 `e3e27795a510d9148ec1d6be9683ecc00fa2ebd347362ad18f1fcafeb699cbf4`), comprehensive archival *Cryptologia* monograph `PAPER_DRAFT_CRYPTOLOGIA.tex` (`87,805` B, SHA-256 `8d93c46e4af4d4ea39ff81409ac743547f7acabae29ae1bcaa058479be30fb64`), and *HistoCrypt* conference paper `PAPER_DRAFT_HISTOCRYPT.tex` (`44,713` B, SHA-256 `24bb21a74b4d3c27c634a919ee493eb1408bfda9b39fe2d43c9418822aea927c`).
- **Primary Image Provenance & Copyright Boundary:** March 29, 2011 FBI public-release gallery scans (`P1` and `NOTES`, 150 DPI, `Q = 6.67`) and the 11-page FBI Vault FOIA PDF (`https://vault.fbi.gov/ricky-mccormick`) are US federal government works in the public domain under `17 U.S.C. § 105`. Third-party copyrighted April 2011 television broadcast stills (CNN Newsroom and WTTG Fox 5 DC, `alt_scans_press/`) are **strictly excluded** from public archive redistribution (and all `16/16` publication plates, including rebuilt `fig3`, `fig14`, `fig15`, and `fig16`, contain zero broadcast frames) and are cited solely via permanent Internet Archive TV News Archive URLs (`https://archive.org/details/CNN_20110409_210000_CNN_Newsroom` and `https://archive.org/details/WTTG_20110405_030000_Fox_5_News_Edge_at_11`). External calibration corpora (NIST Special Database 19, Freedmen & Southern Society Project diplomatic letters, Project Gutenberg diaries, and published cryptogram transcriptions) are cited via their original public-domain or open archival URLs.

---

### 1.3 Ethics and Deceased-Subject Sensitivity Statement

This study analyzes only publicly released historical records concerning Ricky C. McCormick (1958–1999), specifically the March 2011 FBI public appeal, the 11-page FBI Vault FOIA release, the 1999 Major Case Squad of Greater St. Louis Report `#318`, published June 2012 journalism (*Riverfront Times*), and public-domain historical weather and tax tables. No living human participants were recruited, no private or protected health information was requested or accessed, and no IRB review was required. In compliance with the federal HIPAA Privacy Rule 50-year decedent protection (`45 CFR § 164.502(f)`), private hospital records remain legally protected until June 2049 and are explicitly excluded from all proposed public-records requests. We adopt respectful, non-stigmatizing New Literacy Studies and Adult Basic Education terminology when discussing functional illiteracy, avoid speculative criminal accusations against named or unnamed individuals, and explicitly state that external authorship (`H46`) and cause of death remain unresolved.

---

### 1.4 Disclosure of Interest and Funding Statement

- **Disclosure of Interest:** `[Author(s) to confirm upon submission: The authors report there are no competing interests to declare.]`
- **Funding:** `[Author(s) to confirm upon submission: No external funding was received for this research.]`
- **AI/Computational Tool Disclosure (Taylor & Francis Policy Compliance):** `[Author(s) to disclose exact human oversight and computational/LLM assistance transparently in accordance with Taylor & Francis AI Authorship Guidelines at submission; all statistical claims, image measurements, and citations have been independently verified programmatically via reproduce_all_findings.py v4.6 (71 suites) and primary-source records.]`

---

### 1.5 Suggested Reviewer Expertise Areas (No Fabricated Names)

Because *Cryptologia* operates double-blind review and we strictly avoid inventing reviewer names, we recommend selecting referees across four complementary specializations:

1. **Historical Cryptology & Negative Cryptanalysis:** Specialists in statistical diagnostics for undeciphered historical scripts (*Voynich*, *Zodiac*, *Copiale*, *Hamptonese*), information-theoretic unicity bounds, and context-tree / entropy calibration.
2. **Forensic Document Examination (FDE):** Certified examiners familiar with ANSI/ASB Standard `070-22` (OSAC Registry), ASTM `E1658`, limitations of non-original 150-DPI monochrome reproductions, and NIST SD19 / computational writer-verification controls.
3. **Adult Basic Education, Low-Literacy Orthography & Vernacular Literacy:** Linguists or cognitive psychologists specializing in adult basic-literacy spelling error patterns, vernacular pocket record-keeping, and African American Vernacular English (AAVE) orthography.
4. **Statistical Modeling & Multiple-Testing Methodology:** Methodologists experienced in Approximate Bayesian Computation (ABC), Bayesian Synthetic Likelihood, Sellke–Bayarri–Berger Bayes-factor calibration, and Benjamini–Yekutieli FDR under dependence.

---

## Part 2: *HistoCrypt* (Linköping University Electronic Press / ACL Proceedings)

### 2.1 Conference Cover Note (Double-Blind Regular Paper)

Dear *HistoCrypt* Program Committee,

We submit *"When an Unsolved Cryptogram Is Not a Cipher: Cross-Cryptogram Calibration, NIST SD19 Writer Unity, and a Pre-Registered Forensic Protocol for the 1999 Ricky McCormick Notes"* as a 10-page regular research paper (`PAPER_DRAFT_HISTOCRYPT.tex`, pure 7-bit ASCII, double-blind anonymous header, `8` embedded `CC-BY-4.0`-clean 300-DPI figures, `58` cited references matched cleanly against our `76`-entry `.bib`, ~`4,500` prose words).

The paper distills our 180-entry (`160` empirical + `20` artifact/QA, `H01–H180`) benchmark of the 1999 Ricky McCormick notes into a reusable negative-cryptanalysis workflow for short unsolved historical documents: (1) cross-cryptogram calibration against *Voynich EVA*, *Zodiac Z408/Z340*, *Copiale*, *Hamptonese*, solved historical pocket diaries, and 15 historical Freedmen's Bureau semi-literate AAVE letters; (2) exact Context-Tree Weighting (`CTW D = 0..6`), Lin–Tegmark mutual information (verified on *Zodiac Z340* at `d = 19`), blind 2-part MDL morpheme discovery (`11/11` spaced, `8/8` unspaced), and an out-of-sample 10-scalar generative *Schriftgrafik* simulator (`15/17` strictly emergent matches); (3) resolution-matched NIST SD19 single-hand unity (`13/13` strict-uppercase wins, `AUC = 0.981`) corroborated by zero-leakage consonant-bigram stylometry (`#1/77, z = −4.18`) under strict ANSI/ASB `070-22` photocopy limits; (4) uniform-prior Shannon/Fano decipherment bounds (`P_e ≥ 88.0%–95.9%`), right-anchored `CORE_6` Markov syntax (`z = +7.62`), and Sellke–Bayarri–Berger upper-bound Bayes factors (`E47`, with SBB LOO & exact Gunel–Dickey `O5` checks) plus campaign-wide `BY-FDR` (`63/76` BY / `76/76` BH at `m = 180`, Suite 53); and (5) a pre-registered 4-trigger falsification protocol (`ROC-AUC = 1.000`) for the 4–5 unreleased FBI `Q3` pages. A self-contained, zero-network `71`-suite Python artifact (`v4.6`) and `16`-plate `CC-BY-4.0`-clean supplemental archive accompany the submission (Section 2.2).

---

### 2.2 Artifact Evaluation Appendix (*HistoCrypt* Open-Science Track)

All computational claims in all manuscripts are reproducible offline from a single zero-network Python script.

- **Primary Artifact Files & Cryptographic Digests (`8/8` Embedded Live SHAs):**
  - Script: `reproduce_all_findings.py` (`v4.6`; `71` live suites covering `H01–H180` / `64` `--no-image`; `332,013` B, SHA-256 `0058d0829af50cbddc44ca98cc40cbcf836dfa10bdbb7f96764c25100e8426ba`).
  - Reference Output: `reproduce_output.txt` (`570` lines, `0` data-line diffs; `48,564` B, SHA-256 `25357f738e86ffafc7d3f380a02a0a83804d987635ad329661e8b580592aac74`).
  - Canonical Dataset: `mccormick_canonical_tokens.tsv` (`20,411` B; SHA-256 `13e64e7c60da4e833085d7e416e4c09aee59325f26248de8ea0cd8efdf39bb1f`; `191` sub-token rows / `187` unified tokens × `21` columns).
  - Bibliography: `ricky_mccormick_references.bib` (`76` pure-ASCII entries; `28,737` B, SHA-256 `59cd6c7f2e523f37b6151284c0012ebf199aaf4a69cea1b145c9406448b7bd2b`).
  - Standalone Offline Viewer: `mccormick_explorer.html` (`180` entries, `16/16` `CC-BY-4.0` plates, `52/52` closed errata, `0` CDN references; `371,012` B, SHA-256 `28ba655e6275864667ebbe3e144553f935a08c54bdd08f67681e4a1e73415229`; `node --check` `EXIT 0`).
  - Submission LaTeX Sources: primary clean *Cryptologia* submission `PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex` (`66,368` B, `7,307` total / `6,320` prose w, `236w` abstract, `0` tracking codes, SHA-256 `e3e27795a510d9148ec1d6be9683ecc00fa2ebd347362ad18f1fcafeb699cbf4`), archival *Cryptologia* monograph `PAPER_DRAFT_CRYPTOLOGIA.tex` (`87,805` B, SHA-256 `8d93c46e4af4d4ea39ff81409ac743547f7acabae29ae1bcaa058479be30fb64`), & *HistoCrypt* paper `PAPER_DRAFT_HISTOCRYPT.tex` (`44,713` B, SHA-256 `24bb21a74b4d3c27c634a919ee493eb1408bfda9b39fe2d43c9418822aea927c`).
  - Raw Public-Domain Scans (`alt_scans/`): March 2011 150-DPI (`Q = 6.67`) FBI masters (`P1`, `NOTES`) + 11-page FBI Vault FOIA PDF (note: `alt_scans_press/` broadcast stills are excluded from public deposit and are not required for `--no-image` or Suites 1–71).
- **Verified Software Environment:** Linux (`x86_64`), Python `3.14`, NumPy `2.5`, SciPy `1.18`, OpenCV `5.1` (zero external network calls; zero paid APIs; fixed PRNG seeds throughout).
- **Exact CLI Reproduction Commands:**
  ```bash
  # 1. Full 71-suite verification (text, statistics, image forensics, Explorer integrity, campaign BY-FDR)
  # Expected exit: 0 | Typical runtime: ~60–90 s depending on CPU load | 0 data-line diffs vs. reproduce_output.txt
  python3 /home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py

  # 2. Fast text-and-statistics verification (64 suites; requires zero image files)
  # Expected exit: 0 | Typical runtime: ~40–60 s depending on CPU load
  python3 /home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py --no-image

  # 3. Verify SHA-256 integrity of primary script and canonical TSV
  sha256sum /home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py \
            /home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/mccormick_canonical_tokens.tsv
  ```
- **Determinism & Suite Coverage Highlights:** Back-to-back executions produce `0` non-timing data-line differences across all `569/570` lines. Suites cover `H01–H180`, including Suite 16 (glyph TOSTs), Suite 17 (`H62` world-cryptogram PCA), Suite 21 (`H70` lossless `M4/M4+` MDL), Suite 34 (`H101` CTW & `H102` Clements SSP), Suite 40 (`mccormick_explorer.html` live schema/CDN check), Suite 41 (`H118` Sellke–Bayarri–Berger calibrated BFs), Suite 43 (`H121` Wayner arithmetic mimic encoder), Suites 44–46 (`H125–H127`), Suite 47 (`H131/E35` uniform-prior Fano ceiling), Suite 48 (`H133` geminate suppression), Suite 49 (`H138` out-of-sample cross-page `M_E*_10`), Suite 50 (`H137/H140` CRRU & domain-lexicon checks), Suite 51 (`H145` `CORE_6` `8×8` Markov syntax), Suite 52 (`H147/E44` working-memory chunk regulation, `p = 0.0068 / 0.0002`), Suite 53 (`M5` campaign-wide `H01–H180` `BH`/`BY-FDR`: `76/76` BH, `63/76` BY, `39/76` Bonf at `m = 180`), Suites `54–58` (`H153/155/156/157/159`), Suites `59–64` (`H161/162/164-E51/165/167/168`), and Suites `65–71` (`H171` burstiness/recency, `H172` zero-leakage bigram stylometry, `H173` `35`-digit atlas, `H174` Zipf/Chao1 open-ended tail, `H175` iconic `L09–L13` audit, `H176` spatial density & `149.36 DPI`, `H177` `CORE_6` network completeness).
- **LaTeX Build Verification (Pure 7-Bit ASCII):**
  ```bash
  # Cryptologia Primary Clean Submission (7 core 300-DPI figures, 65 cited keys / 76-entry .bib, 0 tracking codes)
  pdflatex PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION && bibtex PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION && pdflatex PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION && pdflatex PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION

  # Cryptologia Archival Monograph (15 embedded 300-DPI figures, 72 cited keys / 76-entry .bib)
  pdflatex PAPER_DRAFT_CRYPTOLOGIA && bibtex PAPER_DRAFT_CRYPTOLOGIA && pdflatex PAPER_DRAFT_CRYPTOLOGIA && pdflatex PAPER_DRAFT_CRYPTOLOGIA

  # HistoCrypt (8 embedded 300-DPI figures, 58 cited keys / 76-entry .bib)
  pdflatex PAPER_DRAFT_HISTOCRYPT && bibtex PAPER_DRAFT_HISTOCRYPT && pdflatex PAPER_DRAFT_HISTOCRYPT && pdflatex PAPER_DRAFT_HISTOCRYPT
  ```
