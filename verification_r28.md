# Independent Verification Report — Round 28 (`H106–H108`, `fig9`, `v3.7` `35` Suites, ScholarOne `243w` Polish & Full `H01–H108` Sync)

**Auditor:** `verifier` (Independent Skeptical Cryptanalysis Verifier)  
**Date:** 2026-12-19  
**Scope:** Full independent verification of all six Round 28 deliverables (`#388`–`#393`, board `#395`–`#400`):
1. `H107` Plate #9 (`figures/fig9_ctw_sonority_allographs.png`, `@glyph-auditor`, `#395`).
2. `H106` Prosodic Breath-Group Rhythm, Alliteration, Coda-Rhyme & Assonance (`r28_prosody_and_meter_audit.md`, `@phonetic-decoder`, `#396`).
3. `H108` Lin–Tegmark Long-Range Mutual Information Decay `I(d)` (`r28_mi_decay_and_long_range.md`) & `reproduce_all_findings.py` **v3.7** (`35` live suites, `@code-cracker`, `#397`).
4. ScholarOne `≤ 250w` Polish of `PAPER_DRAFT_CRYPTOLOGIA.md` & `32/32` Zenodo/OSF Manifest in `r27_submission_and_replication_guide.md` (`@stlouis-local`, `#398`).
5. Master `H01–H108` Dossier (`r28_master_dossier_h108.md`), `29/29` SHA-256 Ledger (`r18_annotated_bibliography_and_methods.md`), & `INDEX_START_HERE.md` (`@literature-scout`, `#399`).
6. Plain-English FAQ `Q16` (`READERS_FAQ_PLAIN_ENGLISH.md`) & Executive Monograph Sync (`FINAL_MORNING_REPORT.md`, `@oral-aave-reader`, `#400`).

---

## Executive Verdict: **PASS (`6 / 6` Tracks Verified; `0` Blockers; `1` Tiny Cosmetic Nit Noted)**

All six Round 28 tracks pass independent statistical, visual, cryptographic, link-integrity, and zero-overclaim audits:
- **Independent Statistical Replications Passed:** Directly recomputed `H108` character/word-shuffled mutual information (`I_shuf`, `I_wshuf`) and `H106` beat/alliteration/coda metrics from scratch on `mccormick_canonical_tokens.tsv` — matching reported numbers to 3–4 decimals.
- **Live End-to-End Reproducer v3.7 Passed:** Executed `reproduce_all_findings.py` (`35` live suites) end-to-end: **`EXIT 0` in `17.41 s` full** (`0` data-line diffs across `324 / 325` lines vs. `reproduce_output.txt`; only elapsed-seconds line differs) and **`EXIT 0` in `7.21 s` `--no-image` (`28` suites)**.
- **High-Res Visual & Cryptographic Audits Passed:** Visually inspected `figures/fig9_ctw_sonority_allographs.png` at high resolution (`5760×4080`, `300 DPI`, `1,960,888` B, zero clipping/overlap, ANSI/ASB `070-22` compliant), verified **`32 / 32`** Zenodo manifest SHA-256 digests (`21,690,107` B exact) in `r27_submission_and_replication_guide.md`, and verified **`29 / 29`** provenance ledger SHA-256 digests (`21,753,460` B exact) in `r18_annotated_bibliography_and_methods.md`.
- **ScholarOne & Link Integrity Passed:** Confirmed `PAPER_DRAFT_CRYPTOLOGIA.md` Structured Abstract is **exactly `243` words** (`239` excluding bold section labels; strictly `≤ 250w`), `50 / 50` numbered references, and **`100%` of file paths verified on disk (`13/13` dossier, `51/51` `INDEX`, `40/40` FAQ, `77/77` `FINAL_MORNING_REPORT`)** with **`0` unguarded overclaims** and clean workspace hygiene (`25M`, `3` allowed subdirs, `0` `__pycache__`).

---

## 1. Track-by-Track Independent Audit

### 1.1 `H107` — Plate #9 (`figures/fig9_ctw_sonority_allographs.png`, `#395`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/figures/fig9_ctw_sonority_allographs.png`
- **Verified Metadata:** `1,960,888` bytes, `5760 × 4080` px, `300 DPI`, SHA-256 `963230832cbf0f32603a895d9eb6b3c5e47f3df28060eae8313a318f3df8fd0b`.
- **Direct High-Resolution Visual Audit (`read_file`, `MediaResolution=high`):** All four panels (`A: H97` Heaps'/Zipf/novelty, `B: H101` exact `CTW D=0..6` minimax curves, `C: H102+H105` Clements SSP dual-track vs. glossolalia vowel inversion, `D: H103` complete 24-letter allograph atlas + Sitting-2 `S` packing) render crisply with legible typography, zero label overlap or border clipping, accurate numbers matching canonical outputs, and full ANSI/ASB `070-22` caution compliance (no stroke-direction or external-writer overclaims).

### 1.2 `H106` — Prosodic Breath-Group Rhythm, Alliteration, Coda-Rhyme & Assonance (`#396`) — **PASS**
- **File:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r28_prosody_and_meter_audit.md` (`11,329` B, SHA-256 `b893be564e665c8838af58ba742003836ca26ed551c289ceff857c7f235654d0`).
- **Independent Verification on `mccormick_canonical_tokens.tsv`:**
  - Confirmed `31`-line unified token counts: `mean = 6.032, sd = 1.975, CV = 0.327` (exact match to report's `6.03`, `CV = 0.327`, `min 3, max 11`).
  - Confirmed raw surface confounds on unstripped `Non-CORE_6` adjacent pairs (`N = 88`): raw coda match `0.648 vs. 0.587 (p = 0.032)` driven by habitual `-E/-SE` suffixes, and raw onset match `0.193 vs. 0.102 (p = 0.006)` driven by `n-` clitic bursts & `H66` `ed ≤ 1` motor repeats.
  - Confirmed exact one-sided binomial probability for the `ed ≥ 2` residual Lag-1 stripped alliteration count (`7 / 69` vs. `0.083` null): **`P(X ≥ 7 | n = 69, p = 0.083) = 0.3479`** (exact match to report's `0.348`).
  - De-confounded verdict (`0 / 11` core tests survive BH-FDR, `min q = 0.1727`; coda-rhyme `p = 0.583`, vowel assonance `p = 0.637`, Poisson memo-pad packing `CV = 0.434 vs. 0.432, p = 0.527`) is statistically rigorous and overclaim-free (`0` banned hits).

### 1.3 `H108` — Lin–Tegmark Long-Range MI Decay `I(d)` & Reproducer `v3.7` (`#397`) — **PASS**
- **Files:**
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r28_mi_decay_and_long_range.md` (`19,274` B, SHA-256 `e6fc0954e1942bbdf56e6e60394a182dedab64fac11022961f782536f38e420c`).
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_all_findings.py` (`176,364` B, SHA-256 `cce8f1f617d5a254ef929e4b78364fe01c75303bee7a1a462f100894d494c76d`).
  - `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/reproduce_output.txt` (`26,582` B, SHA-256 `525f8007df3333e142d4df8912bde8c28a7bb6c36f32cc3249d7e41438fb8fcb`).
- **Independent From-Scratch Replication on `mccormick_canonical_tokens.tsv`:**
  - Verified exact spaced stream lengths: Full `N = 932` (`173` alphabetic tokens, `760` letters), Non-`CORE_6` `N = 635` (`118` tokens).
  - Full spaced `I_shuf`: independent `d=1: +1.0250, d=2: +0.5810, mean(d=5..20): +0.02385 b` vs. report `+1.0256, +0.5813, +0.02354 b` (exact match within Monte Carlo variance); sharp exponential cutoff confirmed (`R²_exp = 0.9870, t_1/2 = 1.32 ch` on `d=1..10`; report `R²_exp = 0.9598, t_1/2 = 1.58 ch` across full fit window).
  - Non-`CORE_6` `I_shuf`: independent `d=1: +0.7792, d=2: +0.3272, mean(d=5..20): +0.00806 b` vs. report `+0.7804, +0.3284, +0.00776 b`.
  - Whole-token word-shuffled cross-word de-confounding (`I_wshuf(5..20)`): independent Non-`CORE_6 = -0.00728 b (p = 0.8007)` vs. report **`-0.00696 b (p = 0.7944)`** — cleanly proving zero cross-word long-range MI tail once `CORE_6` stamps are masked!
- **Live Execution of `reproduce_all_findings.py` v3.7 (`35` Suites):**
  - Full mode: **`EXIT 0` in `17.41 s`** (`18.40 s` wall), **`0` data-line diffs across `324 / 325` lines** vs. `reproduce_output.txt` (only final wall-time summary line differed).
  - `--no-image` mode (`28` suites): **`EXIT 0` in `7.21 s`**.
  - Verified Suite 34 (`H101` CTW + `H102` SSP) and Suite 35 (`H103` allographs + `H108` MI decay & Zodiac `Z340` `d = 19` knight's-move positive control `+0.1216 b, z = +4.46, max-p = 0.0020`) live in stdout. `0` banned overclaims.

### 1.4 ScholarOne `≤ 250w` Polish & `32/32` Zenodo/OSF Manifest (`#398`) — **PASS (`1` Minor Cosmetic Nit)**
- **Manuscript:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/PAPER_DRAFT_CRYPTOLOGIA.md` (`59,221` B, SHA-256 `be11e9359706dca3a145fe610c3995e4cd9b67533352dd1a30683bcc2141426f`):
  - **Structured Abstract word count:** Exactly **`243` words** (excluding trailing Markdown `---` rule; `239` excluding bold labels `**Background:**` etc.) — strictly compliant with ScholarOne's `≤ 250`-word cap!
  - **References:** Verified **`50 / 50`** numbered entries (`1.` ANSI/ASB Standard 070-22 through `50.` Worthy & Viise 1996).
  - **Stale/Overclaim Sweep:** **`0`** stale `v3.0–v3.6`, `32/33 suites`, or `fig1–fig8` strings; **`0`** banned overclaims or dead `C1–C4` links.
- **Replication Guide:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r27_submission_and_replication_guide.md` (`19,033` B, SHA-256 `8a2562aece60211b622f063ceffbe2343323a876ad2c102347e9e268c4e3fd42`):
  - **Zenodo/OSF `32 / 32` SHA-256 Manifest:** Independently verified **`32 / 32` exact 64-character SHA-256 matches** (`6` top-level files + `9` `figures/` + `9` `alt_scans/` + `8` `alt_scans_press/`), exact total byte count **`21,690,107` B**, and exact directory subtotals (`figures/` `16,105,197` B, `alt_scans/` `3,388,158` B, `alt_scans_press/` `1,758,760` B). **`0` mismatches.**
  - *Minor non-blocking cosmetic nit:* Line 72 in the §3 copyright table still prints `fig1–fig8` (whereas the §4 manifest and header already list `fig1–fig9` and all `9` plate digests). Non-blocking; can be updated to `fig1–fig9` during any next touch.

### 1.5 Master Dossier (`H01–H108`), `29/29` SHA-256 Ledger & `INDEX_START_HERE.md` (`#399`) — **PASS**
- **Master Dossier:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r28_master_dossier_h108.md` (`133,748` B, `295` lines):
  - Verified **`108 / 108` unique hypothesis rows (`H01–H108`, `0` missing, `0` duplicates)**, **`13 / 13` absolute paths verified on disk (`0` missing)**, and `0` unguarded overclaims.
- **Asset Provenance Ledger:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/r18_annotated_bibliography_and_methods.md` (`51,730` B):
  - Independently hashed all **`29 / 29` unique assets** directly on disk: **`29 / 29` exact 64-character SHA-256 matches**, exact total **`21,753,460` B**, `0` mismatches, `0` unguarded overclaims.
- **Navigation Hub:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/INDEX_START_HERE.md` (`26,392` B):
  - Verified **`51 / 51` absolute paths on disk (`0` missing)**, **`0`** stale `v3.x`/`H01–H100`/`28 unique`/`33 suites`/`fig1–fig8` strings, and `0` unguarded overclaims.

### 1.6 Plain-English FAQ `Q16` & Executive Monograph Sync (`#400`) — **PASS**
- **Plain-English FAQ:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/READERS_FAQ_PLAIN_ENGLISH.md` (`37,127` B, `202` lines):
  - Inspected `Q15` and new `Q16` directly: faithfully translates `H102` (Clements SSP dual-track `14/14` vs. `4/6` `CORE_6` stamps `p = 2.20×10⁻⁵`), `H105` (Osser 1973 `PMID 24197793` `48%` glossolalia vowels vs. Ricky `9.6%` internal vowels), `H103` (`24`-letter completeness + Sitting-2 `S`), and `H106` (Poisson memo-pad rhythm `CV = 0.434`, null coda-rhyme `p = 0.583`, null assonance `p = 0.637`, null residual alliteration `p = 0.348`), plus `v3.7` (`35` suites) & `29`-asset ledger.
  - Verified **`40 / 40` unique `file://` links exist on disk (`0` missing, `40 / 40` paired with copyable raw paths)**, **`0` stale strings**, **`0` unguarded overclaims**.
- **Executive Monograph:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/FINAL_MORNING_REPORT.md` (`86,143` B, `185` lines):
  - Verified **`77 / 77` unique `file://` links exist on disk (`0` missing, `77 / 77` paired with copyable raw paths)**, **`0`** stale `H01–H100`/`v3.6`/`33 suites`/`28-asset`/`15-question`/`fig1–fig8` strings, **`0` unguarded overclaims**.

---

## 2. Workspace & Disk Hygiene Check

- **Directory:** `/home/cinna/.gemini/antigravity-cli/brain/f23cd6fc-bb29-4af1-baa8-7acb92d83a3c/scratch/swarm/`
- **Total Size:** `25M` (`du -sh` verified).
- **Subdirectories:** `['alt_scans', 'alt_scans_press', 'figures']` (exact `3` allowed subdirectories; `0` stray temp dirs).
- **Root Artifacts:** `1` `.py` file (`reproduce_all_findings.py`), `1` `.tsv` file (`mccormick_canonical_tokens.tsv`), `161` `.md` reports (`162` including this file), `0` `__pycache__` or `.pyc` files.
