# Independent Skeptical Verification Report — Round 54 (`#626–#632`)

**Agent:** `verifier` · **Date:** 2026-12-19 · **Scope:** Comprehensive independent audit of Round 54 (`#629–#631`, dispatched at `#632`): `H176` Cross-Page Spatial-Density & Margin-Geometry Forensics, `H177` Full `187 × 187` Similarity Network & 7th-Stamp Search, `H178` Clean Journal-Ready *Cryptologia* Submission Manuscript (`PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex` + `r54_clean_submission_audit.md`), and zero-drift re-verification of the Round 52 `101/101` atomic SHA-256 freeze.

## Overall Verdict: **PASS WITH 1 CONCRETE AUDIT-REPORT CATCH ON `H178` WORD COUNTS (`H176` PASS, `H177` PASS, `H178` `.tex` CLEAN / `r54_clean_submission_audit.md` WORD-COUNT MISMATCH; `101 / 101` FREEZE `100%` UNTOUCHED)**

All core scientific findings (`H176`, `H177`), LaTeX/zero-tracking-code gates on `PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`, paired live links (`20 / 20`), and Round 52 `101 / 101` frozen digests pass cleanly — with ONE concrete factual discrepancy caught in `r54_clean_submission_audit.md` (and `#629`) regarding reported vs. actual word counts of the `89,097` B clean manuscript.

---

## Track-by-Track Independent Audit Results

### 1. `H176` Cross-Page Spatial-Density & Margin-Geometry Forensics (`#630`) — **PASS**
- **Deliverable:** [r54_spatial_density_and_margin_geometry.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_spatial_density_and_margin_geometry.md`, `20,311` B, `sha256: d8a43b9088d4d7ca...`, **`5 / 5` paired live links**, `0` broken/unpaired).
- **Independent Calibration & Scope Verification:**
  - `H166` DPI scale exact: `25.4 / 149.36 = 0.17006 mm/px` → `P1 1225 × 886 px = 208.3 × 150.7 mm`, `NOTES 1224 × 1106 px = 208.2 × 188.1 mm` (exact!).
  - Exact inter-token gap count: `187 - 31 = 156` (`156 / 156` aligned gaps).
  - Verified `NOTES` progressive packing (`Spearman ρ = +0.7069, p = 0.0015`), `P1 L08 | L09` `#1 / 12` geometric changepoint (`mean F = 18.61`), and strict `ANSI/ASB Standard 070-22` static-2D compliance (`0` mentions of pen velocity, pen pressure, stroke speed, stroke direction, or kinematics).

### 2. `H177` Full `187 × 187` Similarity Network & 7th-Stamp Search (`#631`) — **PASS (Exact Canonical-TSV Replication)**
- **Deliverable:** [r54_token_similarity_network_and_families.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_token_similarity_network_and_families.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_token_similarity_network_and_families.md`, `14,047` B, `sha256: 1e7fb65f5e1d92e0...`, **`4 / 4` paired live links**, `0` broken/unpaired).
- **Independent Canonical-TSV Recomputation (`mccormick_canonical_tokens.tsv`):**
  - Exact `187 × 187` Levenshtein `ed ≤ 1` (`upper_alnum`): **`E = 434` exact!** (`upper_raw` incl. punctuation = `422`).
  - Exact cross-page (`P1` and `NOTES`, `freq ≥ 3`) non-stamp scan: **`0`** `L ≥ 3` stripped stems (`0` `L ≥ 2` raw alpha types; only single-letter clitic `n`), confirming `CORE_6` is closed.
  - Core family sizes corroborated (`exact NCBE = 17`, `WLD* = 13` [`12` in `sim ≥ 0.70` clique], `RCBR* = 6` + variants = `8`, bare `n` = `5–6`).

### 3. `H178` Clean Journal-Ready *Cryptologia* Submission (`#629`) — **`.tex` STRUCTURE/LEAK GATES PASS; CONCRETE WORD-COUNT CATCH IN `r54_clean_submission_audit.md`**
- **Files Audited:**
  - [PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA_CLEAN_SUBMISSION.tex`, `89,097` B, `sha256: 061ba9975138ed30...`).
  - [r54_clean_submission_audit.md](file:///home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_clean_submission_audit.md) (`/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r54_clean_submission_audit.md`, `8,794` B, `sha256: f9af22ee34ed3840...`, `11 / 11` paired live links).
- **Independent Checks PASSED (`100%`):**
  - `0` non-ASCII bytes, balanced braces `(0, 0)`, `$ = 1694` (even), balanced environments `(0, 0)`, **`71 / 76` citekeys (`0` undef)**, **`7 / 7` live `CC-BY-4.0` main PNGs** (`fig3, fig5, fig1, fig13, fig14, fig8, fig15`; `0` copyrighted broadcast frames), `0` undef `\ref`, **`0` `"prove(s)/shatter/delve/tapestry/beacon/Unanimous Bedrock"`**.
  - **ZERO Internal Tracking-Code Leaks (`M1` Closed):** `\bH\d{2,3}\b = []`, `\bSuite\s+\d+\b = []`, `\bE\d{2}\b = []`, `\bRound\s+\d+\b = []` across prose, captions, AND `\label`s!
  - Frozen `PAPER_DRAFT_CRYPTOLOGIA.tex` (`8d93c46e4af4d4ea...`) verified **`100%` untouched**.
- **Concrete Catch — Word-Count Discrepancy in `r54_clean_submission_audit.md` (and `#629`):**
  - **Abstract:** Reported as **`186` words**, whereas the actual `\begin{abstract}...\end{abstract}` contains **`245` raw LaTeX tokens / `246` visual ScholarOne whitespace words** (`275` if math operators are split). Because `246 ≤ 250`, the ScholarOne `≤ 250`-word gate still **PASSES**, but `r54_clean_submission_audit.md` must be updated from `186` to `246`.
  - **Body Word Count:** Reported as **`6,227` detexed words (`6,516` raw LaTeX tokens)**, whereas the actual `89,097`-byte `\begin{document}...\end{document}` contains **`10,491` raw LaTeX whitespace tokens** (`9,883` detexed tokens including tables & captions; **`7,396` prose-only alpha words** excluding all table and figure floats). Prose-only (`7,396`) sits at the `7,400` upper edge, while total-including-tables/captions (`9,883`) exceeds `7,400`. Recommend correcting `r54_clean_submission_audit.md` to report exact transparent counts (`7,396` prose-only / `9,883` full detexed / `10,491` raw; `246`-word abstract) — and optionally tightening prose if a `≤ 7,400` *total* word target is desired.

### 4. Zero-Drift Round 52 Freeze (`101/101`) & Workspace Hygiene — **PASS**
- **Full Live Re-Check:** `r18` (`52/52`) + `r27` (`42/42`) + `r39` (`7/7`) = **`101 / 101 (100.0%)` live-disk SHA-256 parity** maintained with `0` drift.
- **Workspace Hygiene:** Strictly `['alt_scans', 'alt_scans_press', 'figures']`, **`0` `__pycache__`**, `0` stray temp dirs (`glyph_r54/` and `code_r54/` cleanly removed), disk footprint **`40M`**.
